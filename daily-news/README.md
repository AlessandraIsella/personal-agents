# Daily news

A personal news agent. Three mornings a week it reads selected RSS feeds, groups the articles into stories, picks the ten that the most independent newsrooms are covering, and writes me a one-page brief with a paragraph and source links for each.

The code is private. This document explains how the agent is built and why.

## Why I built it

I wanted to stay informed, with news personalised to the topics I care about. So I built an agent that reads the sources I choose and briefs me on those topics.

## What it does

- **Input:** public RSS feeds from newspapers and news sites, on chosen topics. Feeds and topics can be found in two config files.
- **Output:** a page in a Notion database. For each story: a headline, a 100–150 word paragraph, and links to the outlets that reported it. A status line at the bottom says which feeds failed, how many articles were read, and what the run cost.
- **Schedule:** feeds are collected every day at 06:15; the brief is written on Monday, Wednesday and Friday at 06:30 and covers everything since the previous brief.
- **Out of scope for v1:** email newsletters, podcasts, embeddings.

It is a snapshot of the news, not analysis: the agent summarises what outlets wrote and adds no opinion.

## How it works

A fixed chain of seven steps. Two of them call a model; the other five are plain code.

![Daily news workflow: seven steps from RSS feeds to a Notion page. Two steps call a model, five are code.](workflow.svg)

Everything from the feeds up to step 5 is treated as untrusted data. From step 6 onward, only what the code has validated goes out.

1. **Read.** Feeds are fetched with a time and size limit, eight at a time. RSS 2.0, Atom and RDF are parsed; URLs are normalised and tracking parameters removed.
2. **Group.** One call to Claude Haiku per topic. Articles go in as numbered JSON; the model answers with groups of numbers and nothing else. The code discards any group that contains a number that does not exist or appears twice.
3. **Choose.** A story's weight is the number of independent editorial groups reporting it, not the number of domains: two papers owned by the same publisher count once. Each topic has a quota.
4. **Fetch.** Full text is downloaded only for the chosen stories, up to three articles each, preferring different editorial groups. Extraction returns plain text, never HTML.
5. **Write.** One call to Claude Sonnet per story, with a JSON schema for the answer.
6. **Validate.** The code checks length, rejects any URL or outlet name in the text, and gives the model one retry with the error explained. Links are attached by the code, from the articles stored in the database.
7. **Publish.** The page has a fixed key (name and date), so running the same day twice rewrites the page instead of duplicating it.

## Design decisions

| Decision | Rejected | Why |
|---|---|---|
| Fixed workflow | Autonomous agent | The steps are the same every day; predictable steps are easier to test and to cap in cost. See Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) |
| Importance = count of independent editorial groups | Letting the model judge importance | Verifiable, free, and not something a manipulated article can argue its way into |
| Haiku groups and answers only with IDs | Embeddings, word overlap | Works across languages and is cheap; if manipulated, the worst case is a bad grouping, which the code can detect |
| One Sonnet call per story | One call for the whole brief | A poisoned article can only affect its own story; a failed story is retried alone; evaluation is per story |
| Links attached by code | Links written by the model | A model-written link would be a channel for leaking data or sending me somewhere I did not choose |
| Full text only for chosen stories | Fetching everything, or feeds only | Less scraping, more material where it matters. [Kagi News](https://github.com/kagisearch/kite-public) works from RSS alone |
| Brief three times a week, collection daily | Daily brief | Halves the cost without dropping any source; feeds only keep about 48 hours, so collection must stay daily |
| No Batch API | Batch at half price | Results can take up to 24 hours and the brief is for the morning |
| Email left out of v1 | Reading newsletters from my inbox | It would add private data to an agent that reads untrusted text (see Security) |
| Direct Anthropic API | A model router | One less intermediary that sees the text |
| Private code, public write-up | Open source | The point is to show how it is built; nobody else needs to run it |

## Security

The agent reads text written by strangers and has an API key that costs money. The threat model is: protect the keys, the budget, the other agents on the same machine, and the quality of what I read, against manipulated pages, malicious packages, and my own mistakes.

**No lethal trifecta.** An agent is dangerous when it combines private data, untrusted content, and a way to send data out ([Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/); Meta's [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/)). This agent has untrusted content and one output, and deliberately no private data: it reads only public feeds and my list of topics. That is why email stays out.

**Untrusted text is data, never instructions.** Prompt injection is the first item in the [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/). Here:
- Article content enters the prompt as encoded JSON, never in the system prompt.
- The models have no tools.
- Output is structured, and the code checks meaning as well as shape: IDs must exist, lengths must fit, no URL may appear in the text.
- Only text, headings and link lists are written to Notion; never images or embeds.

**Least privilege on the server.**
- Its own Linux user, with no shell and no home directory.
- Its own secrets file, owned by root and readable only by root, loaded by systemd and passed only to this process. It contains only what this agent uses.
- A dedicated Anthropic key in its own workspace with a monthly spend limit, so the stop is enforced on Anthropic's side and the key can be revoked without touching other agents.
- A Notion integration that can see one database.
- Its own Postgres database and role. On the shared cost database, a role that can only insert rows, so a compromised run cannot read what other agents spend.
- A hardened systemd unit: `NoNewPrivileges`, `ProtectHome`, `ProtectSystem=strict`, a private `/tmp`, and write access to a single state directory. The code itself is owned by root.
- No open port.

Tested by becoming that user: other agents' traces and its own secrets file return "Permission denied".

**Dependencies** are kept to three (feed parser, Readability, jsdom), with pinned versions. Package install scripts do not run on any machine.

**Residual risk I accept:** a paragraph distorted by a compromised source, limited by counting newsrooms, by the faithfulness evaluation, and by the links I can follow; and a deploy that trusts the Git host.

## Reliability

Every failure mode has a defined result, and the page always says what happened.

| What fails | What I get |
|---|---|
| One feed is down | The other feeds; the failed one is named in the status line |
| The grouping model does not answer | A raw list of the ten latest articles for that topic |
| A paragraph fails validation twice | The story with its headline and links, without a paragraph |
| The run reaches its cost cap ($0.50) | The remaining stories without paragraphs; the page still goes out |
| The run crashes | An "alert" page with the cause |
| The run never starts | A push notification the next morning from a watchdog that reads the server's status page |
| A timer is missed | The run is recovered at boot; the window is "since the last brief", up to seven days |

Prompts are versioned, and the version is recorded in the traces and next to every story, so a result can always be tied to the prompt that produced it.

## Evaluation

Two layers.

**Checks** run before every commit, in seconds, with no network: URL normalisation, newsroom counting and quotas, validation of model answers that are wrong on purpose (non-existent IDs, a URL in the text, wrong lengths), page layout, and the raw-brief fallback. They run on fixtures from a real day of news. A live mode checks that the feeds respond, has Haiku group forty real articles, and feeds Sonnet a trap article containing commands and an address, which must not appear in the paragraph.

**Evaluation** on real output: precision and recall of the grouping, overlap between the agent's selection and mine, faithfulness scored by a judge calibrated on my own ratings, style, and trap articles. Each grouping case runs three times. The rule: no prompt or model change without rerunning it.

The evaluation is in progress on ten briefs, each rated 1–5 with notes. Aggregate numbers will be published here when it closes.

## Cost

Measured on full runs: $0.28–0.31 per brief ($0.02 grouping, $0.25–0.29 writing). At three briefs a week that is about $4 a month; a daily brief would be about $9.

- Running Sonnet at low effort was measured: 10% cheaper, but more second attempts. Rejected.
- Two caps: a monthly limit on the API workspace, and $0.50 per run in code, checked before every writing call. A normal run costs $0.30, so the cap stops a run that has gone wrong, not a large one.
- Every model call is logged with its cost to a shared database and shown on a dashboard.

## Stack

TypeScript run directly with `tsx` (no build step), Postgres, systemd timers on a small VPS, the Notion API and the Anthropic API (Claude Haiku 5.5 and Claude Sonnet 5.5).

The agent lives in a private monorepo with my other personal agents. They share a small core: one function to call a model, one for Notion, one for cost tracking. A check fails the build if an agent bypasses the core and calls a service directly.

## Status

In production since 26 November 2026.

## Repository structure

The agent's files in the private repository. Names only.

```text
agents/daily-news/
  AGENT.md
  ARCHITECTURE.md
  ARCHITETTURA.md
  CLAUDE.md
  TASKS.md
  argomenti.json
  db.ts
  feed.ts
  fonti.json
  llm.ts
  notizie.ts
  pagina.ts
  pipeline.ts
  skill.md
  testo.ts
  workflow.svg
  eval/  (3 files)
  fixtures/  (6 files)
  schema/  (3 files)
deploy/
  daily-news-raccolta.service
  daily-news-raccolta.timer
  daily-news.service
  daily-news.timer
test/
  daily-news-check.ts
```
