# News: file structure

Every tracked file in the private source repository, 1,028 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized; 56 operational files are not listed.

```
├── .github/
│   └── workflows/
│       └── ci.yml
├── drizzle/
│   ├── meta/
│   │   ├── 0000_snapshot.json
│   │   ├── 0001_snapshot.json
│   │   ├── 0002_snapshot.json
│   │   ├── 0003_snapshot.json
│   │   ├── 0004_snapshot.json
│   │   ├── 0005_snapshot.json
│   │   ├── 0006_snapshot.json
│   │   ├── 0007_snapshot.json
│   │   ├── 0008_snapshot.json
│   │   ├── 0009_snapshot.json
│   │   ├── 0010_snapshot.json
│   │   ├── 0011_snapshot.json
│   │   └── … and 27 more files
│   ├── 0000_enable_pgvector.sql
│   ├── 0001_schema.sql
│   ├── 0002_items_chain_fk.sql
│   ├── 0003_chains_promo.sql
│   ├── 0004_login_lockout.sql
│   ├── 0005_items_publisher.sql
│   ├── 0006_indexes.sql
│   ├── 0007_stories_synthesis.sql
│   ├── 0008_items_publisher_domain.sql
│   ├── 0009_synthesis_boosts.sql
│   ├── 0010_items_image_url.sql
│   ├── 0011_rewrite_pending.sql
│   └── … and 24 more files
├── ops/ (3 files)
├── profile/
│   └── profile.md
├── public/
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── badge-96.png
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   ├── icon-maskable-192.png
│   │   ├── icon-maskable-512.png
│   │   ├── icon.svg
│   │   └── mark.svg
│   ├── splash/
│   │   ├── splash-1125x2436-dark.png
│   │   ├── splash-1125x2436-light.png
│   │   ├── splash-1170x2532-dark.png
│   │   ├── splash-1170x2532-light.png
│   │   ├── splash-1179x2556-dark.png
│   │   ├── splash-1179x2556-light.png
│   │   ├── splash-1206x2622-dark.png
│   │   ├── splash-1206x2622-light.png
│   │   ├── splash-1260x2736-dark.png
│   │   ├── splash-1260x2736-light.png
│   │   ├── splash-1284x2778-dark.png
│   │   ├── splash-1284x2778-light.png
│   │   └── … and 6 more files
│   ├── file.svg
│   ├── globe.svg
│   ├── sw.js
│   └── window.svg
├── reports/
│   ├── AI news aggregation approaches.md
│   └── News newsletter curation methods.md
├── research_notes/
│   ├── AI news aggregation approaches/
│   │   ├── commercial_products.md
│   │   ├── personal_builds_and_sports.md
│   │   ├── pipeline_dedupe_cluster_rank.md
│   │   ├── social_discourse_x.md
│   │   └── synthesis_vs_links.md
│   ├── News newsletter curation methods/
│   │   ├── finance_markets.md
│   │   ├── politics_general_discourse.md
│   │   ├── sports_and_personal_ai_digests.md
│   │   └── tech_ai_vc.md
│   └── Sports source expansion/
│       ├── nba_clippers.md
│       ├── nfl_and_data.md
│       ├── source-additions.md
│       └── usc_college.md
├── scripts/
│   ├── backfill-promo.ts
│   ├── day-after.ts
│   ├── eval-breaking.ts
│   ├── eval-plan.ts
│   ├── eval-synthesis.ts
│   ├── eval-why-score.ts
│   ├── eval-why.ts
│   ├── make-icons.ts
│   ├── make-splash.ts
│   ├── relabel-chains.ts
│   ├── resolve-voices.ts
│   ├── sanitize-eml.ts
│   └── … and 4 more files
├── src/
│   ├── alerts/
│   │   ├── breaking-prompt.ts
│   │   ├── breaking.ts
│   │   └── rules.ts
│   ├── ambient/
│   │   ├── cache.ts
│   │   ├── calendar.ts
│   │   ├── route-auth.ts
│   │   ├── snapshot.ts
│   │   └── token.ts
│   ├── app/
│   │   ├── (app)/
│   │   │   ├── @panel/ (4 files)
│   │   │   ├── design/ (3 files)
│   │   │   ├── entity/ (2 files)
│   │   │   ├── more/ (11 files)
│   │   │   ├── rumors/ (4 files)
│   │   │   ├── rundown/ (1 file)
│   │   │   ├── stats/ (2 files)
│   │   │   ├── story/ (1 file)
│   │   │   ├── topics/ (4 files)
│   │   │   ├── usage/ (2 files)
│   │   │   ├── error.tsx
│   │   │   ├── layout.tsx
│   │   │   ├── not-found.tsx
│   │   │   └── page.tsx
│   │   ├── _system/
│   │   │   ├── NotFoundScreen.tsx
│   │   │   └── SystemScreen.tsx
│   │   ├── api/
│   │   │   ├── ambient/ (3 files)
│   │   │   ├── catchup/ (1 file)
│   │   │   ├── events/ (1 file)
│   │   │   ├── feed/ (1 file)
│   │   │   ├── follows/ (1 file)
│   │   │   ├── games/ (1 file)
│   │   │   ├── icon/ (1 file)
│   │   │   ├── ingest/ (1 file)
│   │   │   ├── jobs/ (16 files)
│   │   │   ├── login/ (1 file)
│   │   │   ├── logout/ (1 file)
│   │   │   ├── odds/ (2 files)
│   │   │   ├── push/ (3 files)
│   │   │   ├── settings/ (1 file)
│   │   │   ├── stories/ (3 files)
│   │   │   └── synthesis/ (1 file)
│   │   ├── login/
│   │   │   ├── LoginCard.tsx
│   │   │   └── page.tsx
│   │   ├── n/
│   │   │   └── [id]/ (1 file)
│   │   ├── favicon.ico
│   │   ├── global-error.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── manifest.ts
│   │   └── not-found.tsx
│   ├── clips/
│   │   ├── match.ts
│   │   ├── run.ts
│   │   └── youtube.ts
│   ├── components/
│   │   ├── design/
│   │   │   └── DesktopOnly.tsx
│   │   ├── kit/
│   │   │   ├── chrome/ (10 files)
│   │   │   ├── story/ (28 files)
│   │   │   ├── AlertSettings.tsx
│   │   │   ├── BetsEditor.tsx
│   │   │   ├── BoostFooter.tsx
│   │   │   ├── CaughtUpLine.tsx
│   │   │   ├── CompactItem.tsx
│   │   │   ├── CoverageRow.tsx
│   │   │   ├── DesktopOnly.tsx
│   │   │   ├── EmptyState.tsx
│   │   │   ├── GameNightAnchor.tsx
│   │   │   ├── GameNightCard.tsx
│   │   │   ├── GameNightLive.tsx
│   │   │   ├── HoverPreview.tsx
│   │   │   └── … and 30 more files
│   │   ├── rundown/
│   │   │   ├── RundownChip.tsx
│   │   │   ├── RundownViewer.tsx
│   │   │   ├── model.ts
│   │   │   └── rundown.css
│   │   ├── screens/
│   │   │   ├── Ambient.tsx
│   │   │   ├── CopyButton.tsx
│   │   │   ├── Corrections.tsx
│   │   │   ├── Entity.tsx
│   │   │   ├── Rumors.tsx
│   │   │   ├── Sources.tsx
│   │   │   ├── Stats.tsx
│   │   │   └── Usage.tsx
│   │   ├── story/
│   │   │   ├── EscapeToLeave.tsx
│   │   │   ├── MarkSeen.tsx
│   │   │   ├── PanelLinks.tsx
│   │   │   ├── StoryOpening.tsx
│   │   │   ├── StoryOverlay.tsx
│   │   │   ├── StoryTrees.tsx
│   │   │   ├── loadStory.ts
│   │   │   ├── morph.ts
│   │   │   ├── panel.ts
│   │   │   └── panelState.ts
│   │   ├── today/
│   │   │   ├── AppBadge.tsx
│   │   │   ├── LiveNewCount.tsx
│   │   │   ├── RestOfNews.tsx
│   │   │   ├── RestRow.tsx
│   │   │   ├── SinceYouLooked.tsx
│   │   │   ├── TodayGlance.tsx
│   │   │   └── TodayScroll.tsx
│   │   ├── topics/
│   │   │   ├── TopicCard.tsx
│   │   │   ├── TopicHome.tsx
│   │   │   ├── TopicLeadStory.tsx
│   │   │   ├── TopicSection.tsx
│   │   │   ├── TopicSectionBar.tsx
│   │   │   ├── TopicStateLine.tsx
│   │   │   ├── TopicTailRow.tsx
│   │   │   └── TopicsView.tsx
│   │   └── usage/
│   │       └── UsageTables.tsx
│   ├── config/
│   │   ├── clip-channels.ts
│   │   ├── learning.ts
│   │   ├── player-aliases.ts
│   │   ├── reporters.ts
│   │   └── voices.ts
│   ├── drive/
│   │   ├── feed.ts
│   │   ├── limits.ts
│   │   ├── pick.ts
│   │   ├── plan.ts
│   │   ├── run.ts
│   │   └── script.ts
│   ├── entities/
│   │   ├── names.ts
│   │   ├── refresh.ts
│   │   └── verify.ts
│   ├── fast/
│   │   ├── diff.ts
│   │   ├── events.ts
│   │   ├── handle.ts
│   │   ├── kv-rest.ts
│   │   ├── outlet.ts
│   │   ├── poll.ts
│   │   ├── run-fast-poll.ts
│   │   └── stamp.ts
│   ├── jobs/
│   │   ├── call-stage.ts
│   │   ├── clips.ts
│   │   ├── deadman.ts
│   │   ├── drive.ts
│   │   ├── editor.ts
│   │   ├── images.ts
│   │   ├── ingest.ts
│   │   ├── nightly.ts
│   │   ├── result.ts
│   │   ├── stories.ts
│   │   ├── syndication.ts
│   │   ├── tick.ts
│   │   └── voices.ts
│   ├── lib/
│   │   ├── auth/
│   │   │   ├── bearer.ts
│   │   │   ├── epoch.ts
│   │   │   ├── lockout.ts
│   │   │   ├── login.ts
│   │   │   ├── paths.ts
│   │   │   ├── session.ts
│   │   │   └── signed-in.ts
│   │   ├── claude/
│   │   │   ├── call.ts
│   │   │   ├── plan.ts
│   │   │   ├── pricing.ts
│   │   │   └── sanitize.ts
│   │   ├── db/
│   │   │   ├── client.ts
│   │   │   ├── lease.ts
│   │   │   ├── schema-app.ts
│   │   │   ├── schema-syndication.ts
│   │   │   └── schema.ts
│   │   ├── design/
│   │   │   ├── adapt.ts
│   │   │   ├── queries.ts
│   │   │   └── samples.ts
│   │   ├── embed/
│   │   │   └── workers-ai.ts
│   │   ├── events/
│   │   │   ├── client.ts
│   │   │   ├── store.ts
│   │   │   └── types.ts
│   │   ├── images/
│   │   │   ├── candidates.ts
│   │   │   ├── color.ts
│   │   │   ├── fetch.ts
│   │   │   ├── gnews.ts
│   │   │   ├── job.ts
│   │   │   ├── og.ts
│   │   │   ├── resolve.ts
│   │   │   ├── search.ts
│   │   │   ├── stock.ts
│   │   │   ├── subject.ts
│   │   │   └── wiki.ts
│   │   ├── move/
│   │   │   ├── hosts.ts
│   │   │   ├── old-host.ts
│   │   │   └── replacement-sw.ts
│   │   ├── net/
│   │   │   ├── favicon.ts
│   │   │   └── guard.ts
│   │   ├── push/
│   │   │   ├── config.ts
│   │   │   └── send.ts
│   │   ├── read/
│   │   │   ├── big-cache.ts
│   │   │   ├── catchup.ts
│   │   │   ├── corrections.ts
│   │   │   ├── entities.ts
│   │   │   ├── facts.ts
│   │   │   ├── follows.ts
│   │   │   ├── health.ts
│   │   │   ├── images.ts
│   │   │   ├── numbers.ts
│   │   │   ├── odds.ts
│   │   │   ├── rumors.ts
│   │   │   ├── stories.ts
│   │   │   ├── teaser.ts
│   │   │   └── view.ts
│   │   ├── stats/
│   │   │   └── queries.ts
│   │   ├── ui/
│   │   │   ├── appearance.ts
│   │   │   ├── badges.ts
│   │   │   ├── contrast.ts
│   │   │   ├── coverage.ts
│   │   │   ├── device.ts
│   │   │   ├── format.ts
│   │   │   ├── mark.ts
│   │   │   ├── shell.ts
│   │   │   ├── splash.ts
│   │   │   ├── tiers.ts
│   │   │   └── tokens.ts
│   │   ├── budget.ts
│   │   ├── coverage.ts
│   │   ├── cut.ts
│   │   ├── env.ts
│   │   ├── meters.ts
│   │   ├── notify.ts
│   │   ├── profile.ts
│   │   ├── queries.ts
│   │   ├── quiet.ts
│   │   ├── settings.ts
│   │   └── system-checks.ts
│   ├── newsletters/
│   │   ├── config.ts
│   │   ├── headers.ts
│   │   ├── ingest.ts
│   │   ├── links.ts
│   │   ├── parse.ts
│   │   ├── sanitize.ts
│   │   ├── sources.ts
│   │   └── verify.ts
│   ├── odds/
│   │   ├── fetch.ts
│   │   ├── match.ts
│   │   ├── refresh.ts
│   │   └── venues.ts
│   ├── ops/
│   │   └── day-after.ts
│   ├── pipeline/
│   │   ├── chains.ts
│   │   ├── cluster.ts
│   │   ├── ingest.ts
│   │   ├── minhash.ts
│   │   ├── normalize.ts
│   │   ├── promo.ts
│   │   ├── rank.ts
│   │   ├── topic-rules.ts
│   │   └── triage.ts
│   ├── reader/
│   │   ├── context.ts
│   │   └── track.ts
│   ├── rumors/
│   │   ├── callers.ts
│   │   ├── record.ts
│   │   └── track.ts
│   ├── sources/
│   │   ├── article-text.ts
│   │   ├── blocklist.ts
│   │   ├── espn.ts
│   │   ├── filters.ts
│   │   ├── health.ts
│   │   ├── http.ts
│   │   ├── markets.ts
│   │   ├── outlet-text.ts
│   │   ├── outlets.ts
│   │   ├── plan5-health.ts
│   │   ├── publisher-resolve.ts
│   │   ├── registry.ts
│   │   └── … and 4 more files
│   ├── sports/
│   │   ├── catchup.ts
│   │   ├── espn-data.ts
│   │   ├── game-night.ts
│   │   ├── games.ts
│   │   ├── live-game.ts
│   │   ├── notable.ts
│   │   └── teams.ts
│   ├── stories/
│   │   ├── ask.ts
│   │   ├── attention.ts
│   │   ├── batch.ts
│   │   ├── boost.ts
│   │   ├── checks.ts
│   │   ├── claims.ts
│   │   ├── dispatch.ts
│   │   ├── edit.ts
│   │   ├── guard.ts
│   │   ├── headline-pick.ts
│   │   ├── headline.ts
│   │   ├── meta.ts
│   │   └── … and 16 more files
│   ├── syndication/
│   │   ├── http.ts
│   │   ├── insurancejournal.ts
│   │   ├── items.ts
│   │   ├── job.ts
│   │   ├── livemint.ts
│   │   ├── match.ts
│   │   ├── morningstar.ts
│   │   ├── msn.ts
│   │   ├── sources.ts
│   │   ├── store.ts
│   │   └── yahoo.ts
│   ├── today/
│   │   ├── exploring.ts
│   │   ├── extras.ts
│   │   └── view.ts
│   ├── topics/
│   │   ├── read.ts
│   │   └── view.ts
│   ├── types/
│   │   └── cloudflare-workers.d.ts
│   ├── voices/
│   │   ├── bluesky-post.ts
│   │   ├── bluesky.ts
│   │   ├── bsky-feeds.ts
│   │   ├── bsky-outlets.ts
│   │   ├── entity-words.ts
│   │   ├── health.ts
│   │   ├── insider-age.ts
│   │   ├── insider.ts
│   │   ├── kv.ts
│   │   ├── mirrors.ts
│   │   ├── people.ts
│   │   ├── relevance.ts
│   │   └── … and 11 more files
│   └── proxy.ts
├── tests/
│   ├── alerts/
│   │   ├── breaking.test.ts
│   │   └── rules.test.ts
│   ├── ambient/
│   │   ├── calendar.test.ts
│   │   ├── snapshot.test.ts
│   │   └── token.test.ts
│   ├── app/
│   │   ├── ambient-routes.test.ts
│   │   ├── catchup-route.test.ts
│   │   ├── client-boundary.test.ts
│   │   ├── events.test.ts
│   │   ├── feed-big.test.ts
│   │   ├── follows-route.test.ts
│   │   ├── games-live-route.test.ts
│   │   ├── icon-route.test.ts
│   │   ├── icons.test.ts
│   │   ├── jobs-clips.test.ts
│   │   ├── jobs-editor.test.ts
│   │   ├── jobs-error-lines.test.ts
│   │   └── … and 25 more files
│   ├── clips/
│   │   ├── match.test.ts
│   │   ├── run.test.ts
│   │   └── youtube.test.ts
│   ├── components/
│   │   ├── aa-sheet.test.tsx
│   │   ├── actions-behaviour.test.tsx
│   │   ├── alert-settings.test.tsx
│   │   ├── ambient-screen.test.tsx
│   │   ├── app-badge.test.tsx
│   │   ├── bets-editor.test.tsx
│   │   ├── chrome-behaviour.test.tsx
│   │   ├── chrome.test.tsx
│   │   ├── clips.test.tsx
│   │   ├── corrections.test.tsx
│   │   ├── desktop-only.test.tsx
│   │   ├── empty-states.test.tsx
│   │   └── … and 40 more files
│   ├── config/
│   │   ├── reporters.test.ts
│   │   └── voices.test.ts
│   ├── drive/
│   │   ├── feed.test.ts
│   │   ├── plan.test.ts
│   │   ├── run.test.ts
│   │   ├── script.test.ts
│   │   └── worker.test.ts
│   ├── entities/
│   │   ├── names.test.ts
│   │   ├── refresh.test.ts
│   │   └── verify.test.ts
│   ├── fast/
│   │   ├── diff.test.ts
│   │   ├── handle.test.ts
│   │   ├── kv-rest.test.ts
│   │   ├── outlet-post.test.ts
│   │   ├── poll.test.ts
│   │   ├── run-fast-poll.test.ts
│   │   ├── worker-bundle.test.ts
│   │   └── worker.test.ts
│   ├── fixtures/ (40 files)
│   ├── helpers/
│   │   └── db.ts
│   ├── jobs/
│   │   ├── call-stage.test.ts
│   │   ├── deadman.test.ts
│   │   ├── quiet-hours.test.ts
│   │   ├── quiet-night-jobs.test.ts
│   │   ├── result.test.ts
│   │   └── tick.test.ts
│   ├── lib/
│   │   ├── auth/
│   │   │   ├── epoch.test.ts
│   │   │   ├── login.test.ts
│   │   │   ├── proxy.test.ts
│   │   │   ├── session.test.ts
│   │   │   └── signed-in.test.ts
│   │   ├── claude/
│   │   │   ├── call-plan.test.ts
│   │   │   ├── call.test.ts
│   │   │   ├── direct-callers.test.ts
│   │   │   ├── plan-http.test.ts
│   │   │   ├── pricing.test.ts
│   │   │   └── sanitize.test.ts
│   │   ├── db/
│   │   │   ├── c2-schema.test.ts
│   │   │   ├── client.test.ts
│   │   │   ├── plan4-schema.test.ts
│   │   │   ├── schema.test.ts
│   │   │   ├── stories-schema.test.ts
│   │   │   └── voices-schema.test.ts
│   │   ├── design/
│   │   │   ├── adapt.test.ts
│   │   │   └── queries.test.ts
│   │   ├── embed/
│   │   │   └── workers-ai.test.ts
│   │   ├── events/
│   │   │   ├── store.test.ts
│   │   │   └── types.test.ts
│   │   ├── images/
│   │   │   ├── batch-f.test.ts
│   │   │   ├── color.test.ts
│   │   │   ├── fetch.test.ts
│   │   │   ├── fixtures.ts
│   │   │   ├── gnews.test.ts
│   │   │   ├── job.test.ts
│   │   │   ├── og.test.ts
│   │   │   ├── resolve.test.ts
│   │   │   ├── search.test.ts
│   │   │   ├── stock.test.ts
│   │   │   ├── subject.test.ts
│   │   │   ├── tiers.test.ts
│   │   │   ├── wiki-leads.test.ts
│   │   │   └── wiki.test.ts
│   │   ├── net/
│   │   │   ├── favicon.test.ts
│   │   │   └── guard.test.ts
│   │   ├── push/
│   │   │   ├── config.test.ts
│   │   │   └── send.test.ts
│   │   ├── read/
│   │   │   ├── catchup.test.ts
│   │   │   ├── corrections.test.ts
│   │   │   ├── entities.test.ts
│   │   │   ├── facts.test.ts
│   │   │   ├── follows.test.ts
│   │   │   ├── health.test.ts
│   │   │   ├── images.test.ts
│   │   │   ├── numbers.test.ts
│   │   │   ├── odds.test.ts
│   │   │   ├── stories-d.test.ts
│   │   │   ├── stories.test.ts
│   │   │   ├── topics.test.ts
│   │   │   └── view.test.ts
│   │   ├── stats/
│   │   │   └── queries.test.ts
│   │   ├── ui/
│   │   │   ├── appearance.test.ts
│   │   │   ├── badges.test.ts
│   │   │   ├── contrast.test.ts
│   │   │   ├── device.test.ts
│   │   │   ├── format.test.ts
│   │   │   ├── shell.test.ts
│   │   │   ├── tiers.test.ts
│   │   │   ├── tokens-e.test.ts
│   │   │   └── tokens.test.ts
│   │   ├── budget-daily.test.ts
│   │   ├── budget.test.ts
│   │   ├── coverage.test.ts
│   │   ├── cut.test.ts
│   │   ├── env.test.ts
│   │   ├── meters.test.ts
│   │   ├── notify.test.ts
│   │   ├── queries.test.ts
│   │   ├── settings.test.ts
│   │   ├── system-checks.test.ts
│   │   └── usage-meters.test.tsx
│   ├── newsletters/
│   │   ├── helpers.ts
│   │   ├── ingest.test.ts
│   │   ├── links.test.ts
│   │   ├── parse.test.ts
│   │   ├── sanitize.test.ts
│   │   ├── verify.test.ts
│   │   └── worker.test.ts
│   ├── odds/
│   │   ├── boundary.test.ts
│   │   ├── fixtures.ts
│   │   ├── match.test.ts
│   │   ├── refresh.test.ts
│   │   └── venues.test.ts
│   ├── ops/
│   │   └── day-after.test.ts
│   ├── pipeline/
│   │   ├── chains.test.ts
│   │   ├── cluster.test.ts
│   │   ├── cross-source.test.ts
│   │   ├── fixtures.ts
│   │   ├── ingest-quiet.test.ts
│   │   ├── ingest.test.ts
│   │   ├── minhash.test.ts
│   │   ├── normalize.test.ts
│   │   ├── rank.test.ts
│   │   ├── topic-rules.test.ts
│   │   └── triage.test.ts
│   ├── reader/
│   │   ├── context.test.ts
│   │   └── track.test.ts
│   ├── rumors/
│   │   ├── callers.test.ts
│   │   ├── read.test.ts
│   │   ├── record.test.ts
│   │   └── track.test.ts
│   ├── scripts/
│   │   ├── eval-plan.test.ts
│   │   └── eval-why-score.test.ts
│   ├── sources/
│   │   ├── article-text.test.ts
│   │   ├── blocklist.test.ts
│   │   ├── espn.test.ts
│   │   ├── filters.test.ts
│   │   ├── health.test.ts
│   │   ├── http.test.ts
│   │   ├── markets.test.ts
│   │   ├── outlet-names.test.ts
│   │   ├── outlet-text.test.ts
│   │   ├── outlets.test.ts
│   │   ├── publisher-resolve.test.ts
│   │   ├── registry.test.ts
│   │   ├── relay-feeds.test.ts
│   │   └── rss.test.ts
│   ├── sports/
│   │   ├── catchup.test.ts
│   │   ├── espn-data.test.ts
│   │   ├── game-night.test.ts
│   │   ├── games.test.ts
│   │   ├── notable.test.ts
│   │   └── teams.test.ts
│   ├── stories/
│   │   ├── ask.test.ts
│   │   ├── batch.test.ts
│   │   ├── boost.test.ts
│   │   ├── checks.test.ts
│   │   ├── claims.test.ts
│   │   ├── dispatch.test.ts
│   │   ├── edit.test.ts
│   │   ├── guard.test.ts
│   │   ├── headline-pick.test.ts
│   │   ├── headline.test.ts
│   │   ├── names.test.ts
│   │   ├── night-editor.test.ts
│   │   └── … and 16 more files
│   ├── stubs/
│   │   └── cloudflare-workers.ts
│   ├── syndication/
│   │   ├── helpers.ts
│   │   ├── http.test.ts
│   │   ├── insurancejournal.test.ts
│   │   ├── job.test.ts
│   │   ├── livemint.test.ts
│   │   ├── match.test.ts
│   │   ├── morningstar.test.ts
│   │   ├── msn.test.ts
│   │   └── yahoo.test.ts
│   ├── today/
│   │   ├── exploring.test.ts
│   │   ├── extras.test.ts
│   │   ├── topic-leads.test.ts
│   │   └── view.test.tsx
│   ├── topics/
│   │   └── view.test.ts
│   └── voices/
│       ├── bluesky.test.ts
│       ├── bsky-feeds.test.ts
│       ├── entity-words.test.ts
│       ├── insider.test.ts
│       ├── kv.test.ts
│       ├── mirrors.test.ts
│       ├── no-facts.test.ts
│       ├── people.test.ts
│       ├── relevance.test.ts
│       ├── search.test.ts
│       ├── stance.test.ts
│       ├── store-batch.test.ts
│       └── … and 7 more files
├── workers/
│   ├── drive/
│   │   ├── src/
│   │   │   └── index.ts
│   │   ├── .gitignore
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── wrangler.toml
│   ├── fast-lane/
│   │   ├── src/
│   │   │   └── index.ts
│   │   ├── .gitignore
│   │   ├── README.md
│   │   ├── insiders.json
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── wrangler.toml
│   └── newsletter-in/
│       ├── src/
│       │   └── index.ts
│       ├── .gitignore
│       ├── README.md
│       ├── package-lock.json
│       ├── package.json
│       ├── tsconfig.json
│       └── wrangler.toml
├── .env.example
├── .gitignore
├── README.md
├── drizzle.config.ts
├── eslint.config.mjs
├── next.config.ts
├── package-lock.json
├── package.json
├── tsconfig.json
├── vercel.json
└── vitest.config.ts
```
