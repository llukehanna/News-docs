# News

> **Source is private.** This repository documents News: what it does, how it is built and its file structure ([STRUCTURE.md](STRUCTURE.md)). The code itself is not published. The app is private to one reader, so there is no public demo · Write-up at [lukehanna.com](https://lukehanna.com/work/news).

A personal news app for one reader. It pulls about ninety feeds, groups the coverage into stories, ranks them against a reader profile, writes each story as a short summary in which every sentence cites its sources, and pushes alerts for the few that can't wait. It covers tech, finance, politics, general news and the NBA.

![The Today page in dark mode: a grid of story cards labelled by topic, status and source count, with a hover overview open over one story showing its summary, key figures and why it matters](.github/screenshot.webp)

## What it does

- **Today.** Stories ranked for one reader, each card saying how settled its story is and how many sources it draws on. Hovering a card opens an overview with the summary, key figures and a "Why it matters" line. The page has a "caught up" end rather than an endless feed.
- **Stories.** Opening a card shows the story beside Today: a cited summary, key facts with their source and time, the coverage behind it, and a timeline as it develops.
- **Alerts.** Web push for the stories that clear a breaking bar. Alerts that land overnight are held and released in the morning.
- **Around the stories.** Cards on the people and teams in a story, highlight clips, prediction-market odds, a rumor board of insider reports, topic pages, and a Usage page that shows what the app spends.

| Today | Story | Usage |
| --- | --- | --- |
| ![Today](.github/screenshot.webp) | ![A story opened beside Today, each summary sentence followed by the outlets it came from](.github/story.webp) | ![The Usage page: month-to-date spend, pace to month-end, today against the daily limit, and each job's cost](.github/usage.webp) |

Screenshots from 12 December 2026. The headlines and photos belong to their outlets.

## How a story is made

One pass of the pipeline runs every 30 minutes:

1. **Ingest.** About ninety feeds: RSS, news-search queries and sections, five ESPN news APIs, insider posts from Bluesky, syndicated copies of outlet stories, and newsletters received by email.
2. **Triage and cluster.** A small model triages each item. Embeddings and a model check decide which story it belongs to. Reprints of one wire story are grouped into a chain, so twenty reprints count once.
3. **Rank.** Independent coverage, with diminishing returns, × relevance to the reader profile × freshness (decaying over 18 hours), plus a bonus for coverage in the last 6 hours. A clickbait source counts half.
4. **Write.** A small model extracts claims, each with the source quote it rests on. A larger model writes the summary from those claims only, and every sentence must cite the ones it uses. Each sentence then passes deterministic checks (numbers, quotes, banned words) before a verifier judges it against only the quotes it cites. A failing sentence gets one repair attempt; one still unsupported is dropped. A story left with fewer than two sentences falls back to a plain list of its top claims.
5. **Photo.** A ladder of six sources, best first: the feed's own image, the article's share image, a smaller feed image, the Wikipedia lead image of a subject a model names from the story, a web search capped at 20 a day, and last a curated photo for the topic. A better photo is never replaced by a worse one.
6. **Alert.** Only the stories that clear the breaking bar.

The reader profile is a Markdown file, written from an interview and adjusted over time. Once a night an editor's pass audits the stories Today shows, splitting stories that were clustered together by mistake and correcting topics.

## Spend

Every model call records its tokens and what it would cost at list price. A budget guard holds the month to $100. Six modes (normal, then no podcasts, no voices, edits only, reserve and exhausted) step down as the money left per remaining day falls, so optional work such as podcasts, photo searches and entity cards stops first and the core writing last. A daily budget of about $3.30 paces each day on its own: past 70% of it, stories outside the top 40 wait for the next day; past 90%, photos, voices and podcasts stop; at 100%, only alerts, triage and the first write-up of a top-20 story still run.

From 00:00 to 06:00 Pacific no model is used at all: ticks only fetch and store, and the first ticks after 06:00 work through the night's backlog.

Over its first full day the app spent $3.24 on models, including 114 summaries from the larger model, and the free Postgres plan used about 1.5 compute-hours.

## Architecture

| Piece | What it does |
| --- | --- |
| **Next.js app on Vercel** (Hobby) | Pages, API routes and every background job as a route under `/api/jobs/*`. Each job has its own 300 s limit and a lease row, so overlapping runs exit early. |
| **Postgres on Neon** (free plan, pgvector) | All state, through Drizzle. The compute sleeps after 5 idle minutes and the plan allows 100 compute-hours a month, so the jobs are batched into one tick that wakes it as rarely as possible. |
| **Scheduler Worker** (shared, separate repository) | Holds the schedules and calls each job route, because Vercel Hobby crons run once a day and Cloudflare's free plan allows 5 cron triggers per account. |
| **Fast-lane Worker** (`workers/fast-lane`) | Polls ESPN news, transactions and the scoreboard every 2 minutes without touching the database, plus the Bluesky insiders' feeds, and forwards only new events. Also fires the morning release of alerts held overnight. |
| **Email Worker** (`workers/newsletter-in`) | Receives subscribed newsletters, checks the sender's authentication, splits each issue into story sections and posts them to the app. Raw messages are never stored. |
| **Drive Worker** (`workers/drive`) | Speaks a morning audio briefing, written and checked by the app, with Workers AI text-to-speech and serves it as a private podcast feed. |
| **Cloudflare Workers AI** | Embeddings for clustering. |
| **Vercel Cron** | One daily dead-man check, so a stopped scheduler is still noticed. |

### Jobs

| Job | Schedule (UTC) | What it does |
| --- | --- | --- |
| Tick | every 30 minutes | Wakes the database once and calls the stage routes in parallel: ingest, syndication and voices first; stories and images once ingest answers; a clustering catch-up when ingest leaves a backlog. The 11:00 slot runs only the nightly repair and retention. |
| Fast lane | every 2 minutes | ESPN and Bluesky polling in the Worker (above). |
| Quiet-hours release | once a day | Releases the alerts held overnight; the Worker fires it, with a scheduler backstop. |
| Dead-man check | once a day | When ingest, stories or the tick has not finished in 2 hours, sends one "Updates stalled" notice per job per day. |
| Fast-lane fallback | every 3 minutes, only while the Worker is down | Runs the same poll from the app, sharing the Worker's cursors. |

The stories stage fans out one request per story, so each write-up gets its own function and time limit. X polling is off; insiders come from Bluesky and scoop-relay feeds.

## Stack

- **Next.js 16**, **React 19**, **TypeScript** and **Tailwind CSS 4**
- **Drizzle** on **Postgres** (Neon) with **pgvector**
- **Cloudflare Workers**, **Workers AI** (embeddings, text-to-speech), **KV** and **R2**
- LLM calls through the **Anthropic API**, each logged with its cost
- **Web push** for alerts; **Readability** for article text; **sharp** for images
- **Vitest** with **PGlite** (in-memory Postgres with pgvector)

## Testing

- Unit, route and component tests run with Vitest against PGlite in memory, so no database or secrets are needed. Schema migrations are applied to that in-memory database, the same ones that run in production.
- Pull requests run the typecheck, lint and the tests affected by the change. The full suite runs on demand.
- The last recorded full run passed 3,421 tests across 286 files (12 December 2026). The main branch now tracks 311 test files and 38 schema migrations.
- Evaluation scripts run the production code on exported production stories in an in-memory database and grade the results with a judge model against a rubric: summaries and headlines, the breaking-alert gate against a calibration set, and the "Why it matters" line. That line is gated on what the reader sees: at least 90% of shown lines must pass, with no fabricated line, tuned on one split of stories and confirmed on a held-out one.

An audit of ten stories in production, 67 sentences, found no fabricated fact. The same audit found most summaries weak on completeness: they say less than the coverage supports.

## Status

Live for one reader, behind a sign-in, and in active development. The first version was built and shipped over 11 and 12 December 2026.

- **Live:** the core pipeline, the nightly editor's pass, cards on the people and teams in a story, highlight clips, prediction-market odds and the rumor board.
- **Next:** summaries that say as much as the coverage supports, and a rebuilt "Why it matters" line gated on its evaluation set.

See the [write-up](https://lukehanna.com/work/news) for the design decisions and results.
