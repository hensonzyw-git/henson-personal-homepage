# Project Log — Personal Homepage

## 2026-12-30 — Published OpenAlong 0.5.6

Site commit `f471164` shipped the [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) entries for [OpenAlong 0.5.6](https://openalong.com/downloads/release.json). The update covers Console naming, interactive OAuth confirmation, Codex Mac sign-in and existing installations. Both production pages match the preview at 390 and 1300 pixels, including all 21 versions, 82 notes and existing links. The build and 176 checks passed. Leave 0.5.6 unlinked until a matching public source revision is verified. No articles changed.

## 2026-12-30 — Published OpenAlong 0.5.5 and clarified the publication rule

Henson approved the bilingual preview before deployment. Site commit `aa52613` passed 176 checks. The first deployment check stopped on the Chinese project page after seven successful requests. A separate read confirmed both live pages match the previews byte for byte. All nine URL checks returned 200 on recheck, the plain text index used UTF-8, and the static content comparison was clean. The optional knowledge base mirror skipped its missing local directory.

Henson clarified that AI project version updates can go live directly after checks and previews. Article publication still requires approval. Updated D12, D18 and both agent instruction files.

## 2026-12-30 — Previewed OpenAlong 0.5.5 locally

Prepared the Chinese and English project pages from site commit `3ee93a5`. The 19 earlier release rows remain byte for byte identical. Astro built 57 pages. All 176 checks passed. Chrome displayed 20 rows and 78 notes in both languages without overflow at 320, 390, 600, 601, 768, 860 and 1280 pixels. Only the two project pages changed in the static output. The proposed UTC date awaits the official release. Site deployment is pending separate approval.

## 2026-12-30 — Published OpenAlong 0.5.3 and 0.5.4 in both languages

Henson approved the final preview before deployment. Site commit `f69722a` passed all 176 build checks again. The two production pages match the preview and the static content comparison is clean. Nine endpoints returned 200 and the plain text index uses UTF-8. The optional knowledge base mirror skipped its missing local directory. The site reflects the hosted release. Public source history has its own release schedule.

## 2026-12-30 — Verified the final OpenAlong 0.5.4 site preview

Checked the signed hosted release, sequence 18, UTC date and three isolated Codex install and reuse results. Updated both language pages with recovery instructions and the limits of the trial. All 18 earlier history rows remain unchanged from the 0.5.3 preview. The final build passed 176 checks. Chrome showed all 19 rows and 75 notes without overflow in both languages at seven widths from 320 to 1280 pixels. Approval for site deployment is pending.

## 2026-12-30 — Previewed the proposed OpenAlong 0.5.4 changes

Started a separate local preview from site commit `b56285e`. Both pages preserve the 18 previous rows from the 0.5.3 draft byte for byte. The three proposed notes cover resuming the original setup check, allowing 30 seconds per local MCP listing and preserving the registered version. Astro built 57 pages and passed 176 checks. Both layouts showed 19 rows and 75 notes without horizontal overflow in Chrome at 320, 390, 600, 601, 768, 860 and 1280 pixels. This check covered the site preview only.

## 2026-12-30 — Previewed OpenAlong 0.5.3

Prepared a local preview from `b56285e` for the bilingual AI Practice pages. Verified release 0.5.3, sequence 17 and December 30 UTC. The progress section records three downloads, two completed installations and one failed MCP check in temporary Codex profiles. Four notes cover Codex Mac setup, the six permission choices, installer time limits in Codex Mac, Antigravity and Grok Build, and review of upgrades and hook trust. Both pages retain the previous 17 release rows unchanged. The local build produced 57 pages and passed all 176 checks. Chrome showed 18 releases and 72 notes per language without horizontal overflow at 320, 390, 600, 601, 768, 860 and 1280 pixels. No public deployment or live verification took place.

## 2026-12-28 — Published OpenAlong 0.5.1

After Henson approved the preview, we verified the public source, added both links, checked both layouts again and deployed site commit `b31a292`. Only two pages changed. Both match their [release preview](releases/2026-12-28-openalong-051.md) byte for byte.

## 2026-12-28 — Published the OpenAlong 0.5.0 project pages

After Henson approved the bilingual update, the linked preview passed the final checks. Pushed the original preview and the revised content through `c956507`. Verified the backup before deployment and compared all 107 static files and the 56-route manifest afterward. Both live project pages match the final preview. The local mirror hook skipped the unavailable knowledge base directory. See the [release record](releases/2026-12-28-openalong-ai.md).

## 2026-12-28 — Revised the OpenAlong preview

Updated both AI Practice pages from the 0.5.0 preview. The pages point to GitHub for the independently published source and distinguish the current setup instructions from the December 26 package update, explain what the two clients can share, and retain the cross-device limitation. Checked the hosted manifest, setup page, public source version and both existing live project pages. Local build produced 57 pages. All 176 acceptance checks passed. Following feedback on the first preview, the 0.5.0 row now distinguishes five original changes from five subsequent hosted updates. Chrome rendered 15 releases and 61 notes in each language at 320, 390, 600, 601, 860 and 1280 px without horizontal overflow. Both plain and linked version labels fit at every width. The first layout test used a temporary link. The [public commit](https://github.com/hensonzyw-git/OpenAlong/commit/667ac6a4d88aed9a7a6971f0af77d006ad558fee) now declares 0.5.0 and is linked from the new row in both languages. Henson approved the push and site deployment after final verification. This approval covers the reviewed OpenAlong project update and a verified public source link. The linked preview passed all 176 checks at the same six widths. Removing the new source link leaves both pages byte-for-byte identical to the reviewed preview and preserves all 14 previous rows.

## 2026-12-26 — Previewed the OpenAlong 0.5.0 site update

The bilingual pages reflect the signed December 26 UTC release and describe the owner-only trial. Local build from site baseline `9d4cc6f` produced 57 pages and passed 176 of 176 checks. Both languages showed 15 versions and 54 notes without horizontal overflow in Chrome at 320, 390, 600, 601, 860 and 1280 px. At that point, the site preview still required separate approval.

## 2026-12-25 — Synced OpenAlong 0.3.12

Added the new version and three notes in each language. They explain how Codex checks project permissions and receipts on each connection and why this update requires manual installation and another hook review. Henson authorized deployment after preview and made the sync part of every future OpenAlong release. Both live pages match the approved build. See [D18](DECISIONS.md#d18--openalong-release-history) and [deployment checks](releases/2026-12-25-openalong-ai.md#version-0312).

## 2026-12-25 — Published the OpenAlong release history

Henson requested a version-by-version history and asked to include the earliest releases from GitHub. Replaced the initial diary with a bilingual table of changes and UTC dates. Checked the 12 hosted releases against the [official manifest](https://openalong.com/downloads/release.json) and all 13 commits in the public repository through [0.3.11](https://github.com/hensonzyw-git/OpenAlong/commit/f8ea911e98abd708cc9ed78f44cb0215fc114796). The [first public source release](https://github.com/hensonzyw-git/OpenAlong/commit/23bb3ce374684885f8d07255d803a403077f6da1) adds 0.1.0. The 0.2.0 work shipped with 0.3.0. The hosted service released 0.3.7 separately, while its source shipped with 0.3.8. Two commits covered 0.3.6.

Henson found that the short summaries left out important changes. At his request, each language now shows all 48 notes directly in 13 table rows, including access, migration, recovery and verification limits. On phones each row shows the version and date above its notes. The return link clears the sticky navigation.

The build added two pages and one cover. No pages were removed. All 176 checks passed. Verified both home feeds, AI cards, article links and language switching at 320, 390, 860 and 1280 px. Checked all release rows and the return link at those widths and at 600 and 601 px across the mobile layout change. Henson approved the long table after preview. Deployed both pages and verified the public HTML, all static files and the analytics manifest. See the [release record](releases/2026-12-25-openalong-ai.md).

## 2026-12-24 — Published the bilingual AI year in review

Henson approved V7 after local preview. The build generated 55 pages, passed all 162 acceptance checks and was inspected at 1280 px and 390 px. Both live pages match the approved preview. See the [release record](releases/2026-12-24-ai-year-in-review.md).

## 2026-12-14 — Revised the OpenAlong opening

Published the new opening in both languages from `6bfe8a6`. The September quote now appears once, and the Grok and Codex anecdote has been removed. Only the two article pages changed in the build. The [release record](releases/2026-12-14-openalong.md) includes both versions.

## 2026-12-14 — Published the OpenAlong article

Released the approved bilingual article and updated the feed checks to follow the newest posts. All 157 checks passed and the 102 deployed files matched the build. Verified public URLs, analytics routes and private access controls. The knowledge base mirror and three source links are in `eb9db69`. [Release record](releases/2026-12-14-openalong.md).

## 2026-11-02 — Wardrobe admin deployed for online acceptance

Feature PRs Wardrobe #31 / Homepage #2 merged, deployed exact `0c4c7a4` / `3483f89` after protected backup and Linux synthetic checks. Existing apex URL path and analytics auth, no DNS or shared-password change, no public static redeploy. Production checks confirmed unauthenticated 401/security headers, trusted Unix/TCP reads, cross-UID denial, active units, schema unchanged and existing public/shared-service integrity. No real clothing writes or photo/provider tests; human acceptance pending. [Release record](releases/2026-11-02-wardrobe-admin.md).

## 2026-11-02 — Repair original-image fallback

Henson authorized repair after local acceptance. Restored the image node before changing to the original URL; original failure continues to show an error and permit another manual retry. Added two failing-before/passing-after UI regressions (3/3 total). Build 51 pages and AC 150/150 pass; actual browser verified both recovery paths using only synthetic files. [Verification](verification/wardrobe-admin-image-fallback-fix-2026-11-02.md). No commit/push, production operations or backend code changes.

## 2026-11-02 — Mac wardrobe admin acceptance

Pinned Homepage `1add56c` / Wardrobe `f29ca9d`; exercised browser→Nginx→Unix proxy→TCP API→synthetic SQLite. Verified paging/filter/order, edit/delete/restore receipts, missing-image restore denial, conflict preservation, auth/CSRF and idempotency. Operator 187, proxy 27, UI 1, AC 150, real HTTP 15 passed; build 51 pages. Found original-image fallback defect after preview failure; overall acceptance NOT PASSED. Mac Python/hash/preview differences and remaining production/mobile gaps are recorded in [report](verification/wardrobe-admin-mac-2026-11-02.md). Only verification/context documents and synthetic screenshots added; no source changes or release actions.

## 2026-10-30 — Published: cloud workflow and open-platform reflection

- Henson confirmed the local preview and authorized publication. Article/test commit `99abd3be6358180ff5df0f73d456d77db59a3480` pushed to main; no changes to production app/layout/deployment code.
- Build: 49 pages; 141/141 acceptance checks. Chinese approved wording preserved; English remains a draft translation. Local zh/en desktop/mobile preview passed.
- ECS backup `/var/backups/zhuyawei-pre-cloud-workflow-20261030-99abd3be6358.tar.gz` validated; deployment completed with Nginx validation/reload. All 97 static files match the pre-release candidate by SHA256; 12 public URLs return 200 and match local bytes; four private analytics URLs remain 401. Analytics manifest matches the build.
- Refreshed local generated KB published corpus (19 files), verified the new Chinese body against source; no KB commit/push. Details: `docs/releases/2026-10-30-cloud-dev-workflow-agent-platform.md`. Existing unrelated context/social changes excluded from release commits.

## 2026-10-30 — Local article preview: cloud workflow and next direction

- Added approved Chinese article plus English draft translation under `cloud-dev-workflow-agent-platform`; corrected only Markdown emphasis paragraph boundaries in the approved Chinese body.
- Restored locked dependencies with `npm ci`; added the article routes/pair to existing acceptance checks. Build: 49 pages; 141/141 checks. Both languages passed 1280px/390px layout, headings/TOC, emphasis/list, language-switch and console checks.
- Preview was prepared at `http://127.0.0.1:4321/blog/cloud-dev-workflow-agent-platform/`; screenshots/readbacks are in `/Users/zhuyawei/Downloads/homepage-preview-20261030/`. No publication at that stage; Henson subsequently authorized the release recorded above.

## 2026-10-11 — About experience copy cleanup

- Removed ByteDance's team-of-four wording in both languages.
- Removed the entire POIZON international merchant AI Agent claim; Henson clarified the project had not launched and should not be described as 0-to-1. Kept only open-platform responsibility.
- Restored the declared Markdown parser dependency locally with `npm install` after the initial build found it missing; package files unchanged.
- Build: 47 pages; acceptance: 136/136. Both About pages checked at 1280px and 390px; requested phrases absent, retained description correct, no horizontal overflow.
- Henson explicitly authorized commit, push and deployment. Source commit `42e7794` pushed to `main`; ECS deployment passed the build/136 checks, analytics manifest sync and Nginx validation/reload. Seven public URLs including both About pages match the build SHA256; removed copy is absent. Four unauthenticated analytics URLs return 401; Nginx and analytics timer active. Validated backup: `/var/backups/zhuyawei-pre-about-cleanup-20261011-42e7794.tar.gz` (3,329,783 bytes). No durable architecture or policy change.


## 2026-10-10 — Automatic Reading Estimates Per Translation

- Henson explicitly authorized implementation, commit, push and deployment. Replaced manually entered `readMins` with build-time Markdown prose counting; Chinese and English are calculated separately (D16), with mixed prose combining 400 Han characters/minute and 200 words/minute. Removed old fields from all 28 blog files and the content schema.
- Added a directly declared Markdown parser, 5 targeted unit tests and source-to-built-output checks for all 28 published translations. Article bodies, routes and publication/revision dates remain unchanged.
- Local build: 47 pages; AC: 136/136; unit tests: 5/5. Chinese/English Muse previews at 1280px/390px passed; new estimates are 18/21 minutes, with no overflow or page errors. Committed and pushed to main as `f2eaa62`, then deployed from the already verified build. All 28 live article pages are HTTP 200, match the build SHA256 and show the correct per-language estimates; 4 private analytics routes remain unauthenticated 401. Nginx validation/reload passed; pre-deploy site/manifest backup `/var/backups/zhuyawei-pre-reading-time-20261010-f2eaa62.tar.gz` validated (3,329,063 bytes).

## 2026-10-10 — Deployed: Meta Muse Workflows and Cloud Development

- Henson approved the final preview and explicitly authorized commit, push, merge and production deployment. Pushed article commit `0d47158` on the feature branch and merged as `abf108b` on main; main is pushed.
- Preserved the 13 newer upstream commits, including September 23 content and private analytics. Updated an obsolete AC assumption that an older Astra post must remain in the latest-three feed; it now verifies retention in the blog index while the new Muse article has both-home-feed coverage.
- Build: 47 pages; site AC: 108/108; analytics regressions: 15 passed with bundled OpenSSL 3. Local and live zh/en desktop/mobile checks passed, including TOC, code blocks and language switching. The live browser checker accounts for Nginx's trailing-slash normalization.
- Backed up and validated the current static site and analytics route manifest at `/var/backups/zhuyawei-pre-meta-muse-20261010-0d47158.tar.gz` before deployment. Deploy completed analytics-manifest synchronization, aggregation and Nginx validation/reload.
- Twelve public URLs returned 200 and matched built SHA256, including both new articles, home/indexes, preceding article/project, RSS, llms.txt and tracker. Four private analytics page/data/asset URLs returned 401; both new routes are in the manifest; Nginx and timer active.
- Configured post-commit KB hook regenerated 18 local published mirrors. New Chinese article body matches source; no KB commit/push. No requested release work remains; existing D12 governs future changes.

## 2026-10-10 — Meta Muse Release Authorized

- Henson approved the final local preview and explicitly authorized commit, push, merge and formal deployment to the personal site.
- Integrated the 13 newer origin/main commits before release to preserve the newer publications and private first-party analytics. Resolved only project-context overlaps, retaining both histories.
- Post-integration validation: 47 static pages, 108/108 site checks, 15 analytics regression tests, and repeated zh/en desktop/mobile previews. The older Astra article remains in both blog indexes; newest-home-feed checks now cover Muse. Analytics tests use bundled OpenSSL 3 because macOS LibreSSL does not support the existing hash command.
- Deployment and final verification remain pending at this checkpoint. Existing D12 authorization is satisfied; no new durable policy decision.

## 2026-10-10 — Local Preview: Meta Muse Workflows and Cloud Deployment

- Added bilingual `meta-muse-personal-workflow-cloud-deploy` from Henson's approved revision, preserving the Chinese body and providing an English draft translation, frontmatter and related reading. No shared design or component changes.
- Follow-up: reframed the introduction from maintaining Personal Agent to future development progressing in the cloud, with phone-based requirements, progress and decisions; synchronized zh/en and the Downloads revision.
- Follow-up: credited Henson’s existing automated development design as the basis of the Muse migration, including roles, review/repair loops and approval boundaries; synchronized zh/en and the Downloads revision.
- Editorial follow-up: condensed the development example to two paragraphs, preserving review/repair and a permission interruption; synchronized zh/en and the Downloads revision.
- Extended acceptance coverage for the bilingual routes, pairing, RSS, both home feeds, llms.txt and language switching.
- Build: 43 pages. AC: 99 passed / 0 failed. Verified zh/en at 1280px and 390px, including long titles, 17 TOC targets, three code blocks and round-trip language switching; no page overflow or observed browser errors.
- Local preview remains on port 4321. No push, ECS deployment or published-KB sync; no production change occurred during the initial preview. Existing publication gate D12 covers this candidate; no new durable decision was needed.

## 2026-09-23 — Open-source article published

- Henson approved the local Chinese preview and authorized deployment. Added the faithful English translation; both language entries are published. Content commit `4e8c290` pushed.
- Build and 98 checks passed; zh/en previews passed at 390px and 1280px. Deployed the verified build, validated/reloaded Nginx, and verified live article pages, RSS feeds and llms.txt against build bytes.
- Generated the KB mirror and recorded publication at the top of its log.

## 2026-09-23 — Local article preview

- Added a Chinese draft content entry matching the editorial body for requested local preview. Production build excludes the draft; English pairing remains required before publication.
- Build and 95 checks passed; local article returned 200 and showed no horizontal overflow at 390px and 1280px. Dev preview: port 4322. No push or deployment.

## 2026-09-23 — Public-facing workflow terminology

- Per Henson’s instruction, replaced DAL and Graph in the Chinese announcement with 自动化开发流程 and aligned the editorial notes. Read the external review as suggestions; other proposed rewrites remain unapplied.
- Documentation-only edit; `git diff --check` and absence of internal workflow names in the article verified. Not published.

## 2026-09-23 — Actual Muse integrations added

- Replaced the future-only comparison paragraph with Henson’s first-hand report: bills, calendar and knowledge base already connected on Muse, much faster than coding his own integrations.
- Preserved his decision to keep building for hands-on understanding and customization; no invented timings, speed ratios or equivalence claims. Editorial-only validation: `git diff --check`.

## 2026-09-23 — Parallel Muse practice added to draft

- Added Henson’s plan to build his tools on Muse as well as his own Personal Agent and compare actual use. Kept it explicitly prospective, without claiming migration success or comparative results.
- Editorial documents only; `git diff --check` passed. No publication.

## 2026-09-23 — Author motivations incorporated

- Added the author's reasons to keep building after Muse: hands-on AI/Agent learning and deeper personal customization.
- Clarified the open-source intention without inventing expectations of community assistance.
- Expanded Memory-first reasoning as everyday usability improvement, distinguishing it from DAL development efficiency. Author approved the opening wording about using Muse to explain his own direction.
- Chinese editorial draft only; no site content, translation or release changed. `git diff --check` passed.

## 2026-09-23 — Open-source announcement first draft

- Drafted a Chinese editorial document from Henson’s 13-point storyline and his clarification about large-company product definition.
- Checked Muse official materials and existing project essays; corrected publication-vs-development chronology and the history of per-round approval gates.
- Kept editorial questions and source boundaries separate from the article. Draft remains outside the production content collection; no translation or publication yet.

## 2026-09-23 — Personal Agent published

- Henson explicitly authorized the reviewed release. Pushed content commit `6230d1b` to main and deployed to ECS.
- Build and 95/95 checks passed; Nginx validation/reload succeeded. Chinese and English AI indexes and Personal Agent detail pages return 200 and match built HTML byte-for-byte. Homepage and llms.txt return 200.
- Regenerated the knowledge-base published mirror from canonical site source.

## 2026-09-23 — Personal Agent project release candidate

- Added Chinese and English AI project entries, a cover using the existing palette, MIT repository links, current capabilities, and Memory-first next steps. Existing articles remain linked reading rather than duplicated content.
- Fast-forwarded the local checkout to the latest remote baseline before final verification, preserving the two newer published articles.
- Production build and 95/95 acceptance checks passed; Chinese and English index/detail pages passed 390px and 1280px preview checks.
- Not deployed or pushed. Awaiting specific release authorization under D12; generated KB mirror deferred until publication.

## 2026-09-08 — Deployed: Computer Use to Everything Use

- Henson approved the final article and explicitly requested commit, push, merge, ECS deployment and KB persistence. Article commit `80b4485` merged via `bb0ad52` and pushed to main, including the previously deployed September 2 commits.
- Deploy rebuilt 41 pages, passed 92/92 checks, validated/reloaded Nginx and returned HTTP 200 on all verification routes. Live zh/en article HTML, both RSS feeds and llms.txt match local artifacts byte-for-byte.
- KB sync generated 15 files; article body matches source. KB commit `d782503` records the corpus, source wiki published link, index and operation log; the pre-existing query-log edit remains untouched and uncommitted.

## 2026-09-08 — Table Layout Fix, Local Only

- Fixed the reported empty area inside narrow-layout article tables. `display: block` on the table separated frame width from native column sizing; a build-time wrapper now owns borders and scrolling while tables retain native sizing.
- No new dependency or client JavaScript. Shared prose tables receive the fix, including existing articles.
- Verified zh/en table screenshots and matching table/head widths at mobile, 820px, and desktop. No page overflow; English mobile table remains locally scrollable. Build: 41 pages; AC: 92/92. Release authorization remains pending.

## 2026-09-08 — Local Preview: Computer Use to Everything Use

- Removed the ten-year open-platform experience introduction in both languages at Henson’s request; the preceding question now leads directly into the earlier articles.

- Follow-up edit requested by Henson: replaced DAL with “我的自动开发 loop” and updated the English mirror.

- Prepared `astra-computer-use-everything-use` in Chinese and English from Henson's supplied v1 draft, preserving the Chinese body and adding metadata, localized internal links, and explicit related reading. English retains the draft-translation convention.
- Verified the cited Artificial Analysis September 3 report's scores, token efficiency, and coding-task cost claims.
- Extended AC coverage for routes, bilingual pairing, language switching, homepage inclusion, and RSS. Build: 41 pages; AC: 92 passed, 0 failed.
- Checked zh/en previews at 1280px and 390px, with no page-level horizontal overflow or browser errors observed. Existing mobile table scrolling is retained.
- Preview server remains available at port 4321. Deployment and published-KB sync are pending Henson's review and explicit release authorization, following D12. No new durable policy decision was needed.

## 2026-09-02 — Deployed: Personal Agent OS Revision

- Published the authorized revision of `personal-agent-as-my-os` to ECS after local zh/en preview, desktop/mobile checks, a 39-page build, and 85 passing acceptance checks.
- The ChatGPT response now renders as one continuous left-bordered block, separate from Henson's prose; both language versions include the AI conclusion about turning ideas into real things.
- Synced the Chinese source into the knowledge-base mirror at `published/blog/personal-agent-as-my-os.md`.

## 2026-09-02 — Local Revision Pending Release Authorization

- Revised `personal-agent-as-my-os` in zh and en so the ChatGPT response is presented as a distinct block rather than blended into Henson's article prose.
- Added the closing thought that AI makes it possible to turn ideas into real things, and added AC coverage for the separation and conclusion.
- Added the same explicit local-preview-before-deploy gate to `AGENTS.md` and `CLAUDE.md`: build, acceptance checks, local zh/en preview, report results, then wait for Henson's release authorization before deploying.
- This revision is intentionally not deployed. The live site remains on the previous authorized version.

## 2026-09-02 — Published: Personal Agent as My OS

- Edited the supplied `personal-agent-as-my-os-draft-v0.3.md` into the published Chinese article `personal-agent-as-my-os`, preserving its personal narrative while clarifying three boundaries: vendor motives are Henson's inference rather than disclosed strategy; calling coding agents “suppliers” does not make them interchangeable commodities; and capability growth must remain governed, auditable, and reversible.
- Added a complete English mirror with the site's `draftTranslation: true` convention. Both versions link the memory, Personal Agent kickoff, Finance phase-one, and official OpenAI/Anthropic product evidence relevant to the argument.
- Added ordered `related` keys to the blog schema and resolver. The new article explicitly recommends `harness-governance-scar-tissue` and `agent-memory-knowledge-base`; older articles keep the strict same-category fallback.
- Extended AC coverage for the bilingual routes, GATE1 pair, RSS inclusion, language switching, and exact related-reading matches. `npm run build && node test/ac-checks.mjs` passed 82 / 82.
- Browser QA passed at 1280px and 390px: the long title wraps cleanly, the code tree stays within the reading column, mobile TOC behavior is correct, related links stack correctly, and there are no console errors or horizontal overflow.
- Deployed through `npm run deploy:ecs`; Nginx validation/reload succeeded and the Chinese article, English mirror, RSS feeds, and `/llms.txt` returned HTTP 200.
- Enabled `.githooks` on the new machine and corrected `scripts/sync-kb.mjs` so its documented default resolves `/Users/admin/henson-knowledge-base`; the generated `published/` mirror now includes the new article without requiring a per-run override.

## 2026-08-22 — Harness article selected for publication

- Henson selected `harness-governance-scar-tissue` as the sole public article for the DSH / Claude Code / Codex Harness / Personal Agent comparison.
- Removed the two superseded same-material article pairs, `agent-harness-teardown` and `harness-failure-direction`, in both Chinese and English so the blog index, home feed, RSS, sitemap, `llms.txt`, and the generated knowledge-base mirror can carry one canonical version only.
- The knowledge-base `published/` directory remains a generated mirror; it is refreshed from the surviving site source rather than edited directly.
- Ran `npm run deploy:ecs`: the production build passed all 76 checks, assets were synchronized to ECS, Nginx configuration validated and reloaded, and the production Chinese and English article routes returned 200. The removed Chinese routes returned 404.

## 2026-08-22 — Harness article narrowed to Personal Agent's six responsibilities

- Revised `harness-governance-scar-tissue` in both languages after Henson found the article difficult to follow because Personal Agent runtime concepts and Coding Graph Loop concepts reused similar terms with different meanings.
- Removed the Coding Graph Loop and multi-agent-orchestration layer in full, including its three false-green development/evaluation stories, provider/reviewer vocabulary, exact-SHA workflow, and conclusion references. That topic is reserved for a standalone article after the loop is complete.
- Rebuilt the candidate around six layers that all use the implemented Finance path as the sole case: product/framework, runtime loop, tool boundary, context/memory, permission/HITL, and evidence/recovery. The introduction now explicitly distinguishes completed Finance work from future personal-workflow expansion.
- First reduced the Chinese body from roughly 12.9K to 9.0K characters to remove the Coding Graph Loop and overloaded vocabulary. After Henson found the remaining Personal Agent decision content too thin, expanded it to roughly 12.2K characters and 27 minutes using only Finance decisions rather than restoring the removed topic.
- Added an upfront six-decision matrix and rebuilt every layer around the same decision chain: options considered, selected path, rejected alternatives, concrete rules, accepted cost, and later verification. Key trade-offs now include framework speed vs runtime replaceability, immediate feedback vs write correctness, general MCP reuse vs bounded business consequences, continuous UX vs governed context, clean terminal state vs preserved evidence conflict, and delivery speed vs real-world proof.
- Tightened evidence language: independent review reduces shared-assumption risk rather than proving correctness; general harnesses provide execution mechanisms rather than defining domain completion. External-source wording now matches the cited Axios and current DSH documentation.
- Corrected the opening chronology after Henson's review: DSH opened first; the Codex harness/App Server opening discussed by this article came later. Removed the misleading sentence that blended the older public Codex CLI repository with the later harness-opening event.
- Local `npm run build` and `node test/ac-checks.mjs` passed: 76 / 76. Not deployed.

## 2026-08-21 — Harness article rebuilt as a seven-layer judgment comparison

- Replaced the Chinese and English bodies of `harness-governance-scar-tissue` with a substantial seven-layer comparison: product/framework, runtime loop, tool boundary, context/memory, permission/HITL, multi-agent orchestration, and evidence/recovery.
- Each layer now relates Claude Code's exposed product scale, Codex's open harness/App Server, and DSH's plugin/provider architecture to an actual Personal Agent design decision. It explicitly distinguishes reuse, independent convergence, and domain-specific divergence, and states where Personal Agent is narrower or shallower than the public systems.
- Expanded the project evidence beyond four incidents: the five-second `CommitUnknown`, Session contamination, the manual-review dead end, three false-green development/evaluation harnesses, production backup permission failures, the unsafe first read-only restore composition, and real iPhone-to-ledger acceptance.
- Kept the strategic conclusion concrete and non-competitive: public harnesses clarify which infrastructure can be reused or reduced, while idempotency, authority, receipts, human evidence, recovery, and completion standards remain locally defined for personal workflows.
- Corrected the project framing after Henson's review: Personal Agent's ambition is the unified entry point for personal data management, requirement management, and the Coding Graph Loop. Finance is the deliberately narrow first validation slice and pressure test, not the final product boundary.
- Removed the repo-internal acronym “DAL” from the public article. Its first occurrence now explains the development Agent loop as a Coding Graph Loop from requirement clarification through coding, independent review, verification, and human merge; later references use plain-language “开发 Agent 闭环”.
- External claims remain tied to OpenAI's Codex agent-loop and App Server posts, the `openai/codex` repository, DSH architecture/capability-seam documentation, and public reporting of the Claude Code source-map exposure. Local `npm run build` and `node test/ac-checks.mjs` passed: 76 / 76. Not deployed.

## 2026-08-20 — New Draft Pair: Harness Governance Scar Tissue (coexists with agent-harness-teardown)

- Wrote a second, independent article on the same DSH / Claude Code / Personal Agent comparison: `harness-governance-scar-tissue` (zh + en, `draftTranslation: true` on en). Henson's instruction: ignore the existing version, rewrite under a new name; he will keep exactly one of the two.
- Reframing: the earlier `agent-harness-teardown` organizes by "seven layers"; this one organizes by "seven questions" (shape / recovery ratio / gate placement / human exit / store-expose split / harness-as-field / record purpose), each ending on scar tissue rather than architecture description.
- Fact corrections vs the earlier draft, from source-level verification: dropped the unverifiable "1,371 notes" count (GitHub API shows directories, not counts); dropped the wrong manual-resolution fix date (2026-08-16; git says commit 2950b6c is 2026-08-04); replaced the unsourced "40 vs 47" story with the verified DEV-040 Session-pollution root cause (seq 53 DirectAnswer, `state=succeeded` fed back as model-visible history, four-step closeout, PROJECT_STATUS.md:2342–2369). Added newly verified details: the reasoning-sandwich numbers (xhigh 53.9% vs high 63.6% vs sandwich 66.5%), the exact 513,216-line / 1,884-file counts, and the 2026-08-14 transcript deployment date.
- AC coverage: added zh/en routes, GATE1 pair, and an RSS assertion for the new slug (a comment marks it as coexisting until Henson picks one). `npm run build && node test/ac-checks.mjs` → 76 passed.
- Not deployed; both harness articles currently build side by side in the blog index, home feed, RSS, sitemap, and llms.txt — expected state pending Henson's keep-one decision.

## 2026-08-16 — Published: Agent Eval Methodology Article

- Published the bilingual `agent-eval-methodology` article (zh + en). The Chinese original was un-drafted; the English mirror keeps the site-wide `draftTranslation: true` convention.
- Thesis: in Agent Eval, the hardest failure is not the measurement but knowing what you're measuring and what conclusion the numbers support — three kinds of "false green," statistical discipline (drifting denominators, single-run causal claims, per-metric stability), evidence binding, and a diagnosable/correctable/recyclable loop, cross-checked against τ-bench, LLM-as-judge calibration, and benchmark-audit literature.
- AC coverage: added the bilingual routes and GATE1 pair, and pointed the "newly published post" RSS assertion at the new slug. `npm run build && node test/ac-checks.mjs` → 72 passed.
- Fixed the deploy script's incomplete sudo migration: rsync now runs with `--rsync-path="sudo rsync"`, so the non-root `henson-admin` can write into the `root:www-data` target directory. (d52d364 had added sudo to chown/chmod/nginx but left the rsync step unprivileged — the first content-adding deploy after permission normalization then failed with "Permission denied".) Recorded as DECISIONS D10.
- Deployed to ECS via `npm run deploy:ecs`; verified the public zh and en article routes both return HTTP 200.

## 2026-08-07 — Published: Personal Agent Phase One Retrospective

- Published the bilingual `personal-agent-phase-one` article (zh + en). The Chinese version mirrors the current Personal Agent Phase 1 retrospective; the English mirror retains the site-wide `draftTranslation: true` convention.
- The article is live at `/blog/personal-agent-phase-one/` and `/en/blog/personal-agent-phase-one/`, and is included in the production blog index, RSS, sitemap, and `/llms.txt`.
- Validation and deployment: `npm run deploy:ecs` passed with 69 checks, synced static files to ECS, passed `nginx -t`, reloaded Nginx, and verified both public article routes with HTTP 200.

## 2026-07-11 — Article Diagrams, readMins Unification, Date Timezone Fix

- Replaced the Loop Engineering article's arrow-chain blockquotes with two token-styled SVG diagrams under `public/blog/prompt-context-loop-engineering/` (feedback loop; publish state machine with one-shot badge, rollback edge, and clay human gate), one file per language. Blockquotes trimmed from 11 to 6 genuine quotations.
- Added body cross-links from the article to `/ai/multi-agent-workflow` (false-green case) and the agent-memory article (knowledge-base sync), both languages.
- Unified `readMins` across all five article pairs using zh content chars / 1200: 14, 12, 21, 15, 15.
- Fixed a build-machine timezone bug: `monoDate`/`monoDateShort` used local accessors, so date-only frontmatter (UTC midnight) rendered one day early when built on a machine west of UTC — production had shipped with every visible date shifted. Switched to UTC accessors and added an AC guard asserting the visible date matches frontmatter (66 checks).
- Deployed to ECS; live pages verified for corrected dates, served SVGs, and cross-links.

## 2026-07-11 — Publish Loop Engineering Article

- Published `prompt-context-loop-engineering` (zh + en): set `date: 2026-07-11`, removed `updated` and `draft: true` from both language files.
- Final content pass before publication: the workflow diagram now includes `ready_for_draft` with draft validation; added the landed two-tier trigger structure (a low-cost model runs the read-only daily scan and dispatches a stronger model only when a draft or upload is pending, always stopping before the publish click) and the material-change rollback rule. Both languages stay in sync.
- Privacy pass: removed the restaurant name and spend amount from the first-run evidence in both languages; workflow counts (15→9 images, 539-character body, 7 topics) are retained as process evidence.
- AC coverage: added the bilingual routes and GATE1 pair, asserted the published post appears in both RSS feeds, and kept a draft-exclusion guard. `npm run build && node test/ac-checks.mjs` → 65 passed.
- Deployed to ECS via `npm run deploy:ecs` with post-deploy path verification.

## 2026-07-11 — Public Social Media Loop Repository

- Added the privacy-scrubbed `hensonzyw-git/social-media-publish-loop` implementation link to both language versions of the local Loop Engineering article.
- Documented that the public repository contains only the reusable state machine, CLI, tests, and generic setup guidance; personal configuration, runtime state, images, drafts, publication evidence, browser data, and knowledge-base content remain local.
- Kept both article files at `draft: true`; no site publication or deployment was performed.

## 2026-07-11 — First Real Social Media Loop Run

- Replaced the Loop Engineering article's pre-run Xiaohongshu hypotheses with evidence from the first real run, `2026-7 遇外滩`, while keeping multi-run reliability metrics explicitly unproven.
- Recorded the verified page result: 9 ordered images, title “遇外滩，四人 8836”, a 539-character body, and 7 topics; Henson retained and completed the final public-publish decision.
- Added the operational failure that dominated the run: Chrome was not foregrounded, so the file chooser showed 9 selected images while its Open action stayed unavailable. The workflow now requires a foreground preflight, a fixed diagnostic order, bounded retries, and minimal evidence reads.
- Clarified the durable completion boundary: `upload_started` blocks repeated upload side effects, `ready_for_final_review` records verified page state, `kb_sync_pending` records confirmed publication awaiting knowledge sync, and `archived` requires verified KB page, index, and log updates.
- Kept both language files at `draft: true`; no site publication or deployment was performed.
- Validation: `npm run build && node test/ac-checks.mjs` passed with 61 checks; the draft remains excluded from production output.

## 2026-07-10 — Local Draft: Prompt, Context, Harness, And Loop Engineering

- Added a bilingual, development-only blog draft at `prompt-context-loop-engineering` for editorial review.
- The Chinese article explains Loop Engineering through verifier quality, coding-loop suitability, product-work boundaries, scheduled automation, and an iCloud-to-Xiaohongshu personal workflow.
- Clarified that a timer is only a trigger: repeated execution becomes a loop only when observed outcomes affect the next decision.
- Added clearly labelled, falsifiable pre-run hypotheses for the iCloud-to-Xiaohongshu loop, including expected failure modes and four post-run metrics; none are represented as completed results.
- Kept the article at `draft: true`, so production routes, the public blog index, sitemap, and `/llms.txt` remain unchanged.
- Validation: `npm run build && node test/ac-checks.mjs` passed with 57 checks; browser QA passed at 1440px and 390px without overflow or console errors.

## 2026-07-10 — GEO Freshness, Navigation, And Measurement

- Added optional truthful blog revision dates and wired them into JSON-LD `dateModified`, Article Open Graph metadata, sitemap `lastmod`, and `/llms.txt`; the visible article header intentionally remains publication date + reading time.
- Added bilingual related-reading paths to blog details and expanded generated `/llms.txt` coverage to AI-practice entries, repositories, and content dates.
- Date-stamped the MCP/CLI repository comparison and linked the two official repositories; replaced an unsourced context-cost percentage with Anthropic's published example and linked the relevant first-party tool-design guidance.
- Extended tracker-free Nginx reporting with named AI/search crawlers, crawler routes and status codes, and AI referrer domains.
- Deliberately skipped redundant visible author labels, expanded person/entity markup, RSS, IndexNow, FAQ conversion, and broad citation rewrites because the site's near-term purpose is a concise personal portfolio and judgment sample.

## 2026-07-06 — Server-Side Traffic Stats

- Added `scripts/traffic-stats.mjs` and `npm run stats:traffic` for basic visit reporting from ECS/Nginx access logs.
- Kept the public site frontend tracker-free; the script reports page views, approximate IP-based unique visitors, top pages, referrer domains, status codes, and daily page views, while filtering static assets, common bots, and non-site probe paths.
- Documented the operational workflow in `docs/traffic-stats.md` and linked it from the deploy docs and README.
- Recorded the decision that basic traffic stats come from server logs rather than frontend analytics scripts.

## 2026-07-06 — GEO Metadata And llms.txt

- Added JSON-LD support to `BaseLayout` and blog detail pages.
- Blog article pages now emit a schema graph with `BlogPosting`, `Person`, and `BreadcrumbList` nodes for AI/search-readable metadata.
- Added a generated `/llms.txt` endpoint that lists the site's core topics, Chinese articles, English article mirrors, and key pages.
- Added AC checks for `/llms.txt` and article JSON-LD.
- Validation: `npm run build && node test/ac-checks.mjs` passed with 53 checks.

## 2026-07-01 — Article: Agent as Service Caller

- Added and published a bilingual blog entry `agent-as-service-caller-open-platform`:
  - Chinese: `src/content/blog/agent-as-service-caller-open-platform.zh.md`
  - English mirror draft: `src/content/blog/agent-as-service-caller-open-platform.en.md`
- Article thesis: open platforms already know how to manage admission, permission, environment, and runtime boundaries; when agents become service callers, the platform also needs a verifiable per-action execution boundary for high-risk operations.
- Revised the article after editorial review:
  - compressed repeated OAuth/scope and trusted-confirmation framing;
  - added a clearly simulated price-change vignette to ground the opaque-channel problem;
  - preserved the first-party vs third-party Agent competition-boundary judgment as a core strategic claim;
  - clarified the relationship between capability tiering, pending action, and server-side risk control.
- Added AC route, pairing, and language-switch coverage for the new article.
- Validation: `npm run build && node test/ac-checks.mjs` passed with 49 checks after the revision.

## 2026-06-28 — Article: Agent Memory + Personal Knowledge Base

- Added and published a bilingual blog entry `agent-memory-knowledge-base`:
  - Chinese: `src/content/blog/agent-memory-knowledge-base.zh.md`
  - English mirror draft: `src/content/blog/agent-memory-knowledge-base.en.md`
- Article thesis: Agent memory should be externalized from product-specific chat memory into a shared, auditable context layer. Knowledge base handles long-term context; project git handles execution context.
- Added strong public compliance boundaries: company documents, internal materials, business data, meeting notes, company Feishu/spreadsheets, and sensitive context that can be traced back to internal projects must never enter the personal knowledge base or private sync repository.
- Added four article images under `public/blog/agent-memory-knowledge-base/`:
  - `kb-tree.png` — raw/wiki/published structure
  - `kb-index.png` — index as knowledge map
  - `kb-log.png` — operation log as audit trail
  - `kb-rules.png` — rules/schema page for Agent maintenance
- Validation: `npm run build && node test/ac-checks.mjs` passed after adding the new article routes to AC coverage. Local `npm install` was needed first because `@astrojs/sitemap` was declared but missing from `node_modules`.

## 2026-06-28 — Cross-Machine Context Files

- Added `AGENTS.md`, `PROJECT_STATE.md`, `docs/DECISIONS.md`, `docs/PROJECT_LOG.md`, and `docs/HANDOFF.md`.
- Clarified that this repo is included in cross-machine project context sync, while `hensonzyw-git/hensonzyw-git` is the excluded public GitHub profile repository.

## Existing Context

- Astro static site with bilingual Chinese/default and English routes.
- Design references live under `docs/design/`.
- Public site currently avoids exposing private career project material.

## 2026-09-23 — Private analytics prepared, release pending

- Added first-party pageview, 30s/50% and 60s/90% article signals, contact/repository/outbound clicks and language-switch tracking; no visitor cookies, third-party SDK or raw URL parameters.
- Built a private responsive dashboard with 1/7/30/90-day views and explicit measurement caveats. Kept operational assets outside public dist.
- Added Nginx ingestion/auth/rate limits, resource-limited minute aggregation, route-manifest synchronization, log rotation, deployment and rollback documentation.
- Passed build, 101 AC checks, 9 analytics regression tests, actual Chromium instrumentation and bilingual/mobile previews. Isolated ECS Nginx verified authentication for all assets/data, validation, actual 429 limiting and aggregate output; temporary test infrastructure removed.
- No production installation, credentials, commit or push in this step. Explicit release authorization remains pending.

### Analytics manual credential entry

At Henson's request, replaced auto-generated plaintext credentials with manual hidden terminal prompts for account/password/confirmation. Only a salted hash is stored and synced; no sensitive values are printed. Added real PTY tests verifying echo is disabled, plaintext absent from saved config/output, mismatches preserve old config and noninteractive input is refused. All 12 analytics tests pass. No real credentials configured and no deployment performed.

- Credential policy refinement: reduced the minimum password length to 8 characters at Henson's request; the real-terminal regression now verifies successful hidden configuration with an 8-character test password.

## 2026-09-23 — Private analytics deployed

Henson explicitly authorized deployment. The first run installed analytics files but the public `/analytics/` stayed 404 because `sites-enabled/zhuyawei.com` was a copied file. Updated the installer to modify and back up both enabled and available configurations, then redeployed successfully. Built 45 pages; 101 site AC and 12 analytics tests passed. Public zh/en home pages and tracker match local hashes; unauthenticated dashboard, data, CSS and JS all return 401; ingestion smoke request returned 200 with a filtered monitoring User-Agent; timer is enabled/active, aggregate fresh, Nginx and logrotate checks pass. Henson subsequently confirmed actual browser login using his own password. The D14 source was pushed as b542b10.

## 2026-09-23 — Historical server-log backfill candidate

A read-only ECS dry run confirmed a bounded pre-tracker log corpus (87 retained files, 2026-06-29 through launch day). Implemented one-time Nginx log cleaning into a separate private dashboard section. The 15 analytics tests cover the cutoff, route/status/bot filtering, IP estimate, sparse-day trends and removal of identifying fields; local 1280/390px browser previews passed with clearly labeled sample data. Production update remains pending.

## 2026-09-23 — Historical dashboard data deployed

Installed the one-time pre-tracker Nginx backfill into the existing private `/analytics/` dashboard. The private file covers 87 retained log days from 2026-06-29 to the 18:47 frontend-launch cutoff on 2026-09-23. It counts only GET/200 published-page requests after route, bot and IP cleaning and keeps historical totals separate from browser events. Build and 101 AC checks, 15 analytics tests and responsive browser preview passed. Production Nginx and timer are healthy; unauthenticated history JSON returns 401, and Nginx's file-reading identity can parse it. The first deployment command exited on an overly narrow verification identity after successful installation; fixed that check and confirmed the live file and cutoff.

## 2026-09-23 — Historical data discoverability

Henson could not see the new data in the top metrics. His authenticated Chrome tab showed the separate history section and its 22,372 requests below the frontend sections; the top metrics correctly showed only post-launch browser events. Added a prominent top link with the historical count and a jump to the existing history section, leaving the two data sources separate.

## 2026-10-30 — Open Wardrobe AI practice entry

Added bilingual AI entry `open-wardrobe` with abstract SVG cover, linked to the MIT open-source wardrobe repository. Henson authorized PR + merge + ECS deploy.


## 2026-11-02 — Local Wardrobe Admin v0.2

Implemented the approved cross-repository private admin artifacts under ops: full 36-key form, Unix adapter, strict CSRF/fixed routes, shared-auth Nginx and isolated systemd/installer. P3 pointer renamed to v0.2 and records approved/current document hashes. No commits or production actions. Local validation: build 51 pages, 150 AC, 26 admin tests passed / 1 socket skip, analytics 11 Python + 1 Node passed. Nginx missing and local sockets forbidden, so real integration, browser and UID checks are NO_EVIDENCE. See `docs/verification/wardrobe-admin-2026-11-02.md`.
