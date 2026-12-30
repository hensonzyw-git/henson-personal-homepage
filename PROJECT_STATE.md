# Project State — Personal Homepage

Last updated: 2026-12-30

## OpenAlong 0.5.6 live — 2026-12-30

Site commit `f471164` shipped the [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) entries for [OpenAlong 0.5.6](https://openalong.com/downloads/release.json). The update covers Console naming, interactive OAuth confirmation, Codex Mac sign-in and existing installations. Both production pages match the preview at 390 and 1300 pixels, including all 21 versions, 82 notes and existing links. The build and 176 checks passed. Leave 0.5.6 unlinked until a matching public source revision is verified. No articles changed.

## OpenAlong 0.5.5 live — 2026-12-30

The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) project pages match the approved preview at `aa52613`. The signed hosted release confirms 0.5.5, sequence 19, on December 30 UTC. Both pages have 20 versions and 78 notes. Keep the new version unlinked until a matching public source revision is verified.

Henson gave standing approval for AI project version updates on the personal site. After a verified release, run the build, tests and bilingual previews, then deploy and verify directly. Ask for approval when publishing articles. See [D12 and D18](docs/DECISIONS.md).

## OpenAlong 0.5.4 live — 2026-12-30

Henson approved the [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) site release after the final preview. Site commit `f69722a` includes both 0.5.3 and 0.5.4. The hosted release manifest confirms 0.5.4, sequence 18 and December 30 UTC. Keep both rows unlinked until a matching public source revision is verified.

The live pages match the preview byte for byte. Both contain 19 versions and 75 notes. All nine URL checks returned 200. The static content comparison found no difference. See the [handoff](docs/HANDOFF.md) for details.

## OpenAlong 0.5.1 published — 2026-12-28

The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) pages at site commit `b31a292` describe selective grants, revocation and upgrades. Both link to the [verified 0.5.1 source](https://github.com/hensonzyw-git/OpenAlong/commit/5a65f246ba634e41cfb0000a21e6999665e82aa6). The live pages match the preview. See the [release record](docs/releases/2026-12-28-openalong-051.md).

## OpenAlong 0.5.0 published — 2026-12-28

The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) project pages are live at site commit `c956507`. They distinguish the December 26 UTC release from subsequent hosted updates and link to the verified public source. Both pages match the final preview, including all 14 previous rows. See the [release record](docs/releases/2026-12-28-openalong-ai.md). The local knowledge base mirror was skipped because its configured directory was absent.

## OpenAlong release history published — 2026-12-25

The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) AI Practice pages now cover 14 versions through 0.3.12, with 51 notes per language. Only these two HTML files changed. Both live pages match the approved preview. See the [release record](docs/releases/2026-12-25-openalong-ai.md#version-0312) and the [requirement to sync each future release](docs/DECISIONS.md#d18--openalong-release-history).

## 2026 AI year in review published — 2026-12-24

The V7 [Chinese article](https://zhuyawei.com/blog/2026-ai-year-in-review/) and [English translation](https://zhuyawei.com/en/blog/2026-ai-year-in-review/) are live. Both match the approved preview from `b4627bc`. The [release record](docs/releases/2026-12-24-ai-year-in-review.md) covers the backup and verification.

## OpenAlong published — 2026-12-14

[Chinese](https://zhuyawei.com/blog/openalong/) and [English](https://zhuyawei.com/en/blog/openalong/) are live. The revised opening quotes Henson’s September post about switching agents. Both live pages match the revised preview from `6bfe8a6`. The [release record](docs/releases/2026-12-14-openalong.md) covers the content commit, backup, verification and knowledge base sync.

## Current Status

This repo is Henson's personal homepage built with Astro. It is separate from the public GitHub profile repository `hensonzyw-git/hensonzyw-git`.

The site is bilingual with Chinese as default and English mirror routes. It positions Henson as an open-platform PM with AI practice, writing, and side-project evidence.

## Wardrobe Admin Deployed — 2026-11-02

Wardrobe PR #31 merged at `0c4c7a4`; Homepage PR #2 at `3483f89`. Both code artifacts are deployed for Henson's online acceptance at `https://zhuyawei.com/wardrobe-admin/`, sharing existing analytics Basic Auth. No DNS record or public Astro deployment. Linux synthetic Nginx and bounded preview worker passed; production unauthenticated admin routes return 401, actual www-data→Unix→API reads passed, UID isolation and service health passed. Schema 0010, agent disabled, 100 public files and shared service PIDs unchanged. No real clothing writes or real-photo tests. Grant expires 2026-11-03 23:51:08 Asia/Shanghai under current 24h policy; no auto-renewal. [Release evidence](docs/releases/2026-11-02-wardrobe-admin.md). Earlier Mac/implementation sections below are historical; human login/write/mobile acceptance remains pending.

## Original-image fallback fixed — 2026-11-02

At Henson's explicit repair request, fixed F1 by reattaching the image before loading the original. Two new UI regressions fail before and pass after; UI total 3/3, build 51 pages, AC 150/150. Real browser verified preview-error→original success and original-error→retry success through the existing synthetic local stack. No business API changes or Git/release actions. Remaining Linux/mobile/systemd/production gaps persist; prior NOT PASSED section below is the initial acceptance snapshot. See [repair verification](docs/verification/wardrobe-admin-image-fallback-fix-2026-11-02.md).

## Mac Wardrobe Admin Acceptance — 2026-11-02

Tested the pinned Homepage `1add56c` + Wardrobe `f29ca9d` using synthetic SQLite/images through real local Nginx, Unix proxy, TCP API and browser. Operator 187, proxy 27 (no skips), UI 1, AC 150 and 15 real HTTP assertions passed; build 51 pages. Overall acceptance remains **NOT PASSED**: preview failure detaches the image and “view original” updates a detached element. Mac preview generation is Linux-only by design; 390px, systemd/cross-UID and production TLS remain unverified. No business-code changes, commit/push or deployment. See [current report](docs/verification/wardrobe-admin-mac-2026-11-02.md). The candidate section below is historical evidence from the earlier environment.

## Local Wardrobe Admin Candidate — 2026-11-02

Approved v0.2 implemented only in the worktree: private UI, fixed Unix adapter, signed CSRF, dedicated Nginx/systemd/install artifacts; no Astro routes or public navigation. No commit, push, deployment, production credential access or database migration. Build: 51 pages; AC: 150/150; admin unittest: 26 passed / 1 skipped; analytics: 11 Python + 1 Node passed. Nginx absent and sockets denied: real Nginx/TCP/UID/systemd/browser verification remains **NO_EVIDENCE**. See [verification](docs/verification/wardrobe-admin-2026-11-02.md), [runbook](ops/wardrobe-admin/README.md), and D17.

## Latest Release — Cloud Workflow and Open Platforms (2026-10-30)

Henson confirmed the local preview and explicitly authorized publication. Paired `cloud-dev-workflow-agent-platform` article sources and route checks are committed and pushed as `99abd3be6358180ff5df0f73d456d77db59a3480`. Chinese wording matches the approved Downloads revision, with only two Markdown paragraph boundaries adjusted; English retains `draftTranslation: true`. Local build: 49 pages; 141/141 checks; zh/en reviewed at 1280px and 390px. ECS deployment completed: all 97 remote static files match the candidate build by SHA256, 12 public URLs return HTTP 200 and match local bytes, and four unauthenticated analytics page/data/JS/CSS URLs return 401. Nginx validation/reload passed; analytics route manifest matches the build. Verified pre-release backup: `/var/backups/zhuyawei-pre-cloud-workflow-20261030-99abd3be6358.tar.gz`. The local generated KB mirror was refreshed to 19 published Chinese files and the new body matches source; no KB commit/push. Article URLs: `https://zhuyawei.com/blog/cloud-dev-workflow-agent-platform/` and the `/en/blog/` counterpart. Release complete; see `docs/releases/2026-10-30-cloud-dev-workflow-agent-platform.md`. Unrelated pre-existing context/social edits remain local.

## About Copy Cleanup — Deployed (2026-10-11)

At Henson's request, removed the team-of-four statement from the 2017–2022 ByteDance description and the entire international merchant AI Agent / 0-to-1 statement from the current POIZON description. POIZON now reads only “负责开放平台。” / “Own the open platform.” Both translations updated in `src/data/resume.ts`. Restored missing locally installed dependencies with `npm install`; no manifest or lockfile change. Build: 47 pages; acceptance: 136/136. Both About pages checked at 1280px and 390px, with the removed text absent and no horizontal overflow. Henson explicitly authorized commit, push and deployment. Source commit `42e7794` is pushed to `main` and deployed to ECS. Both About pages return HTTP 200, match the built SHA256 and contain the requested copy. All seven checked public URLs match the build; four private analytics URLs return 401 without authentication. Nginx validation/reload passed; Nginx and the analytics timer are active. Pre-release backup: `/var/backups/zhuyawei-pre-about-cleanup-20261011-42e7794.tar.gz` (validated, 3,329,783 bytes).


## Reading Time — Automatic Per Language (2026-10-10)

Henson explicitly authorized unifying all reading estimates, committing, pushing and deploying. All 28 published blog translations now use a shared Markdown-aware build-time estimator, with 400 Han characters/minute + 200 other words/minute, rounded up (minimum one). Removed all manually maintained `readMins` fields. Each translation is counted independently. Muse now displays 18 minutes in Chinese and 21 in English. Article prose and publication/revision dates are unchanged; see D16.

Local validation: 5 estimator tests, 136/136 site acceptance checks and a 47-page build passed. Chinese/English Muse previews at 1280px and 390px show the expected estimates with no overflow or page errors. Deployed and pushed as `f2eaa62`. All 28 live article pages return 200, display their independently computed estimate and match the local build SHA256. Four private analytics routes still return 401 without authentication; Nginx validation/reload passed. Backup: `/var/backups/zhuyawei-pre-reading-time-20261010-f2eaa62.tar.gz` (validated, 3,329,063 bytes).

## Latest Release — Meta Muse Workflows (2026-10-10)

- Henson explicitly approved commit, push, merge and ECS deployment after the final local review. Article commit `0d47158` was pushed on `codex/meta-muse-workflow-blog`, merged as `abf108b`, and pushed to `origin/main`.
- Published `meta-muse-personal-workflow-cloud-deploy` in zh/en. The Chinese body matches the approved Downloads revision; English retains `draftTranslation: true`. The article covers custom connectors and credentials, travel follow-up, reuse of Henson's development workflow design, cloud development, and OSS/Cloud Assistant deployment and rollback.
- Integrated the 13 newer upstream commits before release, preserving September 23 publications and private analytics. Build: 47 static pages; site acceptance: 108/108; existing analytics regression tests: 15 passed using bundled OpenSSL 3.
- Local and live browser checks passed in zh/en at 1280px and 390px: titles, 17 section headings, three code blocks, valid TOC anchors, round-trip language switching, no page overflow or observed browser errors. Production trailing-slash normalization is handled in the browser verifier.
- `npm run deploy:ecs` completed, including the analytics route manifest update and Nginx validation/reload. Twelve public URLs returned HTTP 200 and matched built bytes by SHA256: home/index pages, both article languages, preceding open-source article, Personal Agent project, RSS, llms.txt and tracker. Four unauthenticated analytics page/data/asset URLs returned 401. Nginx and the analytics timer are active; both new article routes are in the manifest.
- Pre-release site files and analytics route manifest are backed up at `/var/backups/zhuyawei-pre-meta-muse-20261010-0d47158.tar.gz` (archive contents validated, 3,296,672 bytes). Restore into a separate directory and rsync the archived site back with `--delete`; also restore the archived analytics route manifest before restarting aggregation.
- The configured post-commit hook refreshed the local published knowledge-base mirror (18 files); the mirrored Chinese article body matches site source. This release is complete, with no pending authorization. Future revisions follow D12.

## Live Release — Private Analytics (2026-09-23)

Henson explicitly authorized deployment after manually configuring an independent account and password. First-party frontend events and the private dashboard are live at `https://zhuyawei.com/analytics/`; the full prefix, including JSON and assets, requires Basic Auth. The local credential file stores only a salted hash; the agent did not read or print it. Nginx writes accepted events to a restricted log and a minute timer produces aggregate JSON; no app backend, database or third-party tracker was added. Build, 101 AC checks, 12 analytics tests, bilingual/mobile Chromium previews and isolated real-Nginx auth/rate-limit tests passed. Production pages and tracker match local build hashes, the ingestion smoke request returned 200, unauthed dashboard/assets/data returned 401, the timer is enabled/active, aggregation fresh, Nginx valid and logrotate debug green. The smoke request used a monitoring User-Agent excluded by the aggregator. Henson confirmed successful browser login with the manually set account and password. The installer was corrected to update both the enabled Nginx configuration copy and the available file after the first run returned 404. See `docs/analytics.md` and D14. The original D14 release was committed and pushed as b542b10.

## Historical Server Traffic — Live D15 (2026-09-23)

The private dashboard now has a separate, one-time aggregate from pre-tracker Nginx access logs. The 87 retained files cover 2026-06-29 through the 2026-09-23 18:47 Asia/Shanghai cutoff, before browser tracking. Cleaning accepts only GET/200 to currently published routes and filters assets/probes, known bots and non-public IPs; output contains no raw IP, UA or URL parameters. Historical page requests and IP-based visitor estimates are not added to browser-event counts. Fifteen analytics tests and 101 site AC checks passed; desktop/mobile private-dashboard layout was checked with local sample data. Live `history.json` is under the existing Basic Auth prefix (unauthenticated 401), readable by Nginx, and its timestamp coverage is before the cutoff. The installer verification was corrected to use the Nginx file-reading identity. See D15 and `docs/analytics.md`.

After Henson reported that the board seemed unchanged, his open authenticated Chrome tab showed the history below the frontend sections. A top-of-page link now displays the historical request count and jumps to the separate history section; the top time-range controls and metrics still describe frontend events only.

## Previous Article — 2026-09-23

`personal-agent-open-source` is published in Chinese and English with Henson's explicit authorization. Content commit `4e8c290` is pushed. The article preserves the author’s motivations, Muse integration experience, hands-on learning, and Memory-first priority, using “自动化开发流程” instead of internal abbreviations. Build and 98 checks passed; both languages checked at 390px and 1280px. ECS deployment and Nginx validation/reload succeeded. Live article pages, RSS feeds and llms.txt match the build. No pending release authorization for this version.

## Source Of Truth

- Repo instructions: `AGENTS.md`
- Overview and run commands: `README.md`
- Design artifacts: `docs/design/`
- Long-term decisions: `docs/DECISIONS.md`
- Milestone log: `docs/PROJECT_LOG.md`
- Next-agent handoff: `docs/HANDOFF.md`

## Latest Release — Personal Agent

Added bilingual `personal-agent` AI project cards and detail pages, linking the public MIT repository. The copy distinguishes historical runtime evidence from public checks, keeps DAL end-to-end acceptance pending, and puts Memory first on the roadmap. Local build and 95/95 AC checks passed; zh/en index and detail pages checked at 390px and 1280px with no horizontal overflow or broken images. Henson authorized publication on 2026-09-23. Content commit `6230d1b` is pushed; ECS deployment passed build, 95 checks and Nginx validation/reload. Both language indexes and detail pages return 200 and match the build byte-for-byte. The published KB mirror is regenerated from source.

## Current Product Shape

- 首页 / About: positioning hook, proof points, latest updates, and navigation hub.
- Writing: long-form AI/product/judgment writing.
- AI Practice / Side Projects: tools, prompts, automation, and the site itself.
- About me: resume-like background, education, and skills.
- Contact: email, LinkedIn, GitHub.
- Newest publication: `meta-muse-personal-workflow-cloud-deploy` (zh + en, 2026-10-10), deployed after final review and explicit authorization. Preceding articles: `personal-agent-open-source` (2026-09-23) and `astra-computer-use-everything-use` (2026-09-08).
- Earlier publication: `personal-agent-as-my-os` (zh + en, 2026-09-02) — a personal argument that the durable layer should be a user-owned Personal Agent, while coding, browser, and research agents remain replaceable capability providers. It grows out of the unfinished Coding Graph Loop work and makes three boundaries explicit: vendor strategy is Henson's inference rather than a disclosed fact; “supplier” does not mean agents are interchangeable commodities; and capability growth must stay governed, auditable, and reversible. The article explicitly matches `harness-governance-scar-tissue` and `agent-memory-knowledge-base` as related reading. Preceding published content: `harness-governance-scar-tissue` (zh + en, 2026-08-21; revised 2026-08-22), `agent-eval-methodology` (zh + en, 2026-08-16), `personal-agent-phase-one` (zh + en, 2026-08-07), and `all-in-personal-agent` (zh + en, 2026-08-03), alongside `prompt-context-loop-engineering`, `agent-as-service-caller-open-platform`, `mcp-vs-cli-agent-encapsulation`, and `traditional-to-ai-open-platform`.
- The current deployed revision of `personal-agent-as-my-os` visibly separates the ChatGPT response from Henson's prose, keeps the response in one continuous left-bordered block, and adds the conclusion that AI makes it possible to turn ideas into real things.
- GEO / AI discoverability: blog detail pages emit JSON-LD with `BlogPosting`, `Person`, and `BreadcrumbList`, plus truthful publish/modified metadata and related-reading paths. `/llms.txt` is generated from the bilingual blog and AI-practice indexes. Content-detail sitemap entries carry frontmatter-derived `lastmod` values.

## Latest Release — 2026-09-08

- `astra-computer-use-everything-use` is live in zh/en. The approved edits replace DAL with “我的自动开发 loop” and remove the ten-year career introduction. Related reading matches the two open-platform articles cited in the body.
- Shared prose tables retain native sizing within a build-time scroll wrapper (D13), correcting the narrow-layout blank area. Desktop, 820px and 390px browser checks passed.
- Article commit `80b4485` merged via `bb0ad52` and pushed to `origin/main`. Henson explicitly authorized commit/push/merge, ECS deployment and KB persistence after review.
- Knowledge-base sync regenerated 15 published files; the original architecture wiki page now links to the publication, with index and operation-log updates committed as `d782503`.

## Current Boundaries

- Do not publish private work-project material unless explicitly requested.
- Keep career project material private by default; README notes the public site currently does not expose a career project page.
- Avoid adding placeholder-heavy content to public navigation.
- Preserve bilingual content pairing when adding pages or content collections.
- Historical traffic stats still use ECS/Nginx access logs via `npm run stats:traffic`. D14 first-party behavior tracking is live; historical and new-event numbers remain separate.

## Validation State

October 10 Meta Muse release: 47 pages; 108/108 site checks; 15 analytics regressions. Twelve public URLs match local build SHA256; four private analytics URLs require authentication (401). Local/live bilingual desktop/mobile browser checks passed.

September 23 Personal Agent release: 95/95 checks passed; `/ai/`, `/en/ai/`, `/ai/personal-agent/` and `/en/ai/personal-agent/` match the local build byte-for-byte. Homepage and llms.txt also return 200.

September 8 deployment passed: 41 static pages, 92/92 acceptance checks, Nginx validation/reload, and HTTP 200 for home, article indexes, both article languages, RSS and llms.txt. Both live article HTML files, both RSS feeds and llms.txt matched local build output byte-for-byte. The generated KB article body matches the Chinese source. No pending release authorization remains for this revision.

## 2026-10-30 · Open Wardrobe AI entry

- Added `src/content/ai/open-wardrobe.{zh,en}.md` (featured) + `public/ai/open-wardrobe/cover.svg`.
- Points at open-source repo `personal-online-wardrobe-open-source`.
- Pending: PR → merge → `npm run deploy:ecs` (authorized by Henson 2026-10-30).
