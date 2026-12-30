# Handoff — Personal Homepage

## OpenAlong 0.5.6 live — 2026-12-30

Site commit `f471164` shipped the [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) entries for [OpenAlong 0.5.6](https://openalong.com/downloads/release.json). The update covers Console naming, interactive OAuth confirmation, Codex Mac sign-in and existing installations. Both production pages match the preview at 390 and 1300 pixels, including all 21 versions, 82 notes and existing links. The build and 176 checks passed. Leave 0.5.6 unlinked until a matching public source revision is verified. No articles changed.

## OpenAlong 0.5.5 live — 2026-12-30

The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) project pages match the approved preview at `aa52613`. The signed hosted release confirms 0.5.5, sequence 19, on December 30 UTC. Both pages have 20 versions and 78 notes. Keep the new version unlinked until a matching public source revision is verified.

Henson gave standing approval for AI project version updates on the personal site. After a verified release, run the build, tests and bilingual previews, then deploy and verify directly. Ask for approval when publishing articles. See [D12 and D18](DECISIONS.md).

## OpenAlong 0.5.4 live — 2026-12-30

Henson approved the [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) site release after the final preview. Site commit `f69722a` includes both 0.5.3 and 0.5.4. The hosted release manifest confirms 0.5.4, sequence 18 and December 30 UTC. Keep both rows unlinked until a matching public source revision is verified.

The live pages match the preview byte for byte. Both contain 19 versions and 75 notes. All nine URL checks returned 200. The static content comparison found no difference. See the [project log](PROJECT_LOG.md) for details.

## OpenAlong 0.5.2 published — 2026-12-29

The [hosted release](https://openalong.com/downloads/release.json) is 0.5.2, sequence 16, issued December 29 UTC. Henson approved deployment after the bilingual preview. The [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) pages from `9cb2647` cover per-device rule updates, multiline limits, plugin upgrades and individual read permissions for third-party MCP services. Each page retains all previous entries and has 17 versions and 68 notes. Keep the original publication date. Add a source link to the existing row only after the corresponding public revision is available and verified.

Both builds passed 176 checks. Both languages fit at 320, 390, 768 and 1280 pixels. All nine deployment checks returned HTTP 200. Both public pages matched the previews byte for byte. The static file comparison found no differences after deployment. The optional knowledge base mirror skipped its missing local directory.

## OpenAlong 0.5.1 published — 2026-12-28

The [0.5.1 update](releases/2026-12-28-openalong-051.md) is live in both languages. Each page contains 16 versions, 15 linked releases and 64 notes. Keep the release dates in UTC and the original page date unchanged. Future releases follow D18 and need their own deployment approval. The local knowledge base mirror remains unavailable at the configured location.

## OpenAlong 0.5.0 published — 2026-12-28

Henson approved the revised project pages, including the verified source link, for deployment after the final checks. Site commit `c956507` is live. Both languages show 15 releases and 61 notes. The 0.5.0 row separates five changes in the December 26 release from five subsequent hosted updates. The read-only GitHub and Feishu trials remain limited to the owner. The page explicitly records the remaining cross-device test. See the [release record](releases/2026-12-28-openalong-ai.md).

No site deployment remains pending for this version. The optional knowledge base mirror did not run because the configured directory was unavailable. Check the mirror location before a future sync. The [D18 process](DECISIONS.md#d18--openalong-release-history) below applies to future releases.

## OpenAlong release history — 2026-12-25

The [0.3.12 update](releases/2026-12-25-openalong-ai.md#version-0312) from `ee0322d` is live in both languages. [D18](DECISIONS.md#d18--openalong-release-history) requires this sync for every official version, including patches. Keep deployment approval and public verification separate from the product release.

For future releases, prepend one table row per version in both [Chinese](../src/content/ai/openalong.zh.md) and [English](../src/content/ai/openalong.en.md). Keep all details visible inside the row. Leave blank lines around the Markdown inside each `<td>` for Astro to render the list. Describe key behavior, user choices and upgrade implications. Use the UTC release date. Keep the initial page date, update the version in `facts` and set `updated` to the latest update date. Releases on the same UTC day can share a date. Check the [hosted changelog](https://openalong.com/#changelog) and [self-hosted source](https://github.com/hensonzyw-git/OpenAlong) separately. Verify the version in the public commit before linking it. See the [project log](PROJECT_LOG.md) for the early versions.

## 2026 AI year in review — 2026-12-24

Henson approved V7 for production in both languages. The bilingual article from `b4627bc` is live and verified. No deployment is pending for this version. See the [release record](releases/2026-12-24-ai-year-in-review.md).

## OpenAlong article — 2026-12-14

The latest bilingual article is `6bfe8a6`, with the earlier September quote as its opening. Henson approved the revision for immediate publication. Both pages and the updated Chinese knowledge base mirror (`99919d9`) have been verified. The [release record](releases/2026-12-14-openalong.md) identifies the backup and the editorial source. This approval covered only the article.

## Online Wardrobe Admin — 2026-11-02

Deployed paired code Wardrobe `0c4c7a4` / Homepage `3483f89` after feature PR #31 / #2 merged. [Release record](releases/2026-11-02-wardrobe-admin.md) covers backups, artifact hashes, exact deployment and checks. Visit `https://zhuyawei.com/wardrobe-admin/` with existing analytics credentials; no DNS action. Production unauthenticated guard and trusted www-data reads passed; human login, clothing writes and 390px remain pending. Preserve zero migrations/agent=false. Current dedicated grant expires 2026-11-03 23:51:08 Asia/Shanghai; no automatic renewal. Do not treat historical pending-deploy sections below as current state.

## Original-image fallback repaired — 2026-11-02

F1 is fixed in the current uncommitted Homepage worktree; no longer an open code defect. UI 3/3, build 51 pages, AC 150/150; browser proved preview failure then original success, plus failed-original retry after recovery. [Repair report](verification/wardrobe-admin-image-fallback-fix-2026-11-02.md) pins source/test hashes and screenshots. Prior acceptance and implementation descriptions below are historical. Linux preview generation, 390px, cross-UID/systemd and production TLS remain unverified. No API/source permission changes, commit, push or deployment.

## Mac acceptance — 2026-11-02

Latest evidence: [report](verification/wardrobe-admin-mac-2026-11-02.md). Paired candidates remain Homepage `1add56c` / Wardrobe `f29ca9d`. Real local browser/Nginx/Unix/TCP writes now verified with synthetic data, but overall NOT PASSED: fix `ops/wardrobe-admin/ui/admin.js:64-69` original-image fallback after preview error, then recheck. Mac preview worker intentionally refuses non-Linux; do not count it as production image-generation evidence. Local preview remains on localhost:18765. No source fix, commit/push or deployment; original candidate status below describes the prior environment.

## Local Wardrobe Admin Candidate — 2026-11-02

Read `ops/wardrobe-admin/README.md` and `docs/verification/wardrobe-admin-2026-11-02.md`. Approved v0.2 implemented in this uncommitted worktree; 26 admin tests passed / 1 real-socket skip, build 51 pages, AC 150/150, analytics 11 Python + 1 Node passed. Preserve all local changes for coordinator review/commit. Nginx, real sockets/TCP, cross-UID, systemd and browser journeys remain NO_EVIDENCE. No deployment/grant/real-data authorization exists. P3 pointer is now `docs/衣橱后台_技术方案_v0.2_指针.md`. D17 records the limited always-on adapter exception; public Astro stays static.

## Latest Release — 2026-10-30

`cloud-dev-workflow-agent-platform` is published in zh/en after Henson's explicit confirmation of the local preview. Source commit `99abd3be6358180ff5df0f73d456d77db59a3480` is pushed to main. Build: 49 pages; 141/141 acceptance checks; prior zh/en 1280px/390px preview passed. Deployment verified all 97 static files and the analytics manifest against local hashes; 12 public URLs match dist; four private analytics URLs require authentication (401). Backup: `/var/backups/zhuyawei-pre-cloud-workflow-20261030-99abd3be6358.tar.gz`. Local generated KB mirror updated to 19 files; no KB commit/push. See `docs/releases/2026-10-30-cloud-dev-workflow-agent-platform.md`. No release work remains for this revision. Preserve unrelated social-draft/context changes; future revisions follow the existing publication gate.

Start here after `AGENTS.md`.

## About Copy Cleanup — Deployed (2026-10-11)

`src/data/resume.ts` now removes the 2017–2022 ByteDance team size and the whole POIZON international merchant AI Agent / 0-to-1 claim, in both languages, at Henson's request. POIZON keeps only open-platform responsibility. Build and 136/136 AC checks pass; bilingual previews at 1280px/390px show no overflow. Henson explicitly authorized commit, push and deployment; source commit `42e7794` is pushed and live. Seven public URLs match the local build SHA256; four analytics URLs require authentication (401). Nginx and the analytics timer are active. Pre-release backup: `/var/backups/zhuyawei-pre-about-cleanup-20261011-42e7794.tar.gz`. No release work remains. Pre-existing social-draft/context changes are retained locally and excluded from this task’s commits.


## Read First

1. `PROJECT_STATE.md`
2. `README.md`
3. `docs/DECISIONS.md`
4. `docs/design/README.md`

## Reading Time — Automatic Per Language (2026-10-10)

Henson explicitly authorized unifying all reading estimates, committing, pushing and deploying. All 28 published blog translations now use a shared Markdown-aware build-time estimator, with 400 Han characters/minute + 200 other words/minute, rounded up (minimum one). Removed all manually maintained `readMins` fields. Each translation is counted independently. Muse now displays 18 minutes in Chinese and 21 in English. Article prose and publication/revision dates are unchanged; see D16.

Local validation: 5 estimator tests, 136/136 site acceptance checks and a 47-page build passed. Chinese/English Muse previews at 1280px and 390px show the expected estimates with no overflow or page errors. Deployed and pushed as `f2eaa62`. All 28 live article pages return 200, display their independently computed estimate and match the local build SHA256. Four private analytics routes still return 401 without authentication; Nginx validation/reload passed. Backup: `/var/backups/zhuyawei-pre-reading-time-20261010-f2eaa62.tar.gz` (validated, 3,329,063 bytes).

## Latest Release — Meta Muse Workflows (2026-10-10)

`meta-muse-personal-workflow-cloud-deploy` is live in Chinese and English after Henson's explicit commit/push/merge/deploy authorization. Article commit `0d47158`; merge `abf108b`, both pushed. The 13 newer upstream commits were retained before release. Build: 47 pages; site AC: 108/108; analytics regressions: 15 passed using bundled OpenSSL 3. Local and live zh/en previews passed at 1280px and 390px, including language switching and code-block containment.

Twelve public URLs match the built bytes by SHA256; four analytics page/data/asset URLs still return 401 without credentials. Both new article routes are in the analytics manifest, Nginx and the timer are active. The pre-release static site and manifest are preserved in `/var/backups/zhuyawei-pre-meta-muse-20261010-0d47158.tar.gz`; restore into a separate directory, rsync the archived site back with `--delete`, and restore the archived manifest for rollback. The configured hook regenerated 18 KB mirror files, with the article body matching source. No KB commit or push was performed in this task.

The requested release is complete. The earlier local preview remains available on port 4321. Future article revisions follow D12; there is no outstanding release authorization for this version. No new durable policy decision was introduced.

## Live Private Analytics — 2026-09-23

Read `docs/analytics.md`. Henson manually configured hidden account/password input (8-character minimum) and explicitly authorized deployment. The account name/hash were passed over SSH stdin; never read or print the local credential file. `https://zhuyawei.com/analytics/` is live with Basic Auth over page, assets and JSON. First-party tracker is served from the main static site. Production verification: zh/en pages and tracker match local build hashes; unauthorized dashboard/assets/data return 401; collector smoke request returned 200; minute timer active with fresh aggregate; Nginx valid and logrotate debug passes. The smoke request used a filtered monitoring User-Agent, so it does not inflate the dashboard. The first installer pass modified sites-available only and yielded 404 because this host has a copied sites-enabled file; installer now updates/backups both and rerun succeeded. Henson confirmed real browser login with his own password; the agent never possessed it. The D14 source was pushed as b542b10. Future site deployments update the analytics route allowlist.

## Live Historical Traffic Backfill — 2026-09-23

The private dashboard now includes a one-time server-log history from 87 retained files, 2026-06-29 to the 2026-09-23 18:47 frontend-tracker cutoff. `ops/analytics/backfill.py` accepts only GET/200 published pages and filters known bots/probes; output contains no raw IP, UA or query. The historical section is separate from minute browser-event data and never sums with it. Fifteen analytics tests, 101 site AC checks and desktop/mobile preview passed. Production `history.json` is protected by Basic Auth (unauthenticated 401), readable by the Nginx group, and its source coverage precedes the cutoff. The first deployment attempt failed only in its final file-read verification because it used the service identity rather than Nginx's file-reading group; the verification command was corrected and passed. See `docs/analytics.md` and D15.

## Latest Article Release — 2026-09-23

`personal-agent-open-source` is live in zh/en, authorized by Henson after Chinese preview. Content commit `4e8c290` is pushed. Build and 98 checks passed; both languages passed mobile/desktop previews. Live article HTML, both RSS feeds and llms.txt match the build. Canonical source is now the paired `src/content/blog` entries; editorial files are historical working material. KB mirror and publication record are synchronized. Future releases follow D12.

## Latest Release — 2026-09-23

Personal Agent is live in the Chinese and English AI indexes and detail pages. Henson explicitly authorized this release. Content commit `6230d1b` is pushed; ECS deployment passed build, 95 checks and Nginx validation/reload. The four AI routes return 200 and match the build byte-for-byte. The generated KB mirror is refreshed. No release authorization remains pending for this version; future releases follow D12.

## Latest Release — 2026-09-08

`astra-computer-use-everything-use` is deployed in zh/en after Henson's explicit authorization. Article commit `80b4485`, merge `bb0ad52`, both pushed. The final text removes DAL and the ten-year introduction; shared table layout was fixed (D13). Build: 41 pages; AC: 92/92. Live article HTML, RSS and llms.txt match the build byte-for-byte. KB sync, source-page publication link, index and log are recorded in KB commit `d782503`. The pre-existing uncommitted KB query-log entry was preserved outside that commit. No release work remains; future changes follow D12.

## Before Editing

- Check whether the request is public-site content, private career material, or design/system work.
- Keep bilingual pairing in mind for route/content changes.
- Do not publish private work project content unless explicitly requested.
- Preserve the existing design direction unless the user provides a newer approved design artifact.

## Verification

- Run `npm run build` for code/content changes that affect the generated site.
- For documentation-only context updates, no build is required.
- GEO checks cover blog JSON-LD, Article publish/modified metadata, related reading, content-derived sitemap `lastmod`, and the blog + AI-practice `/llms.txt` index.
- Blog `updated` is optional and means a real content revision. Do not set it to build or deploy time.
- Date rendering must stay timezone-independent: frontmatter dates are UTC midnight, so `monoDate`/`monoDateShort` use UTC accessors and an AC check pins the visible date. Do not reintroduce local getters.
- Historical traffic stats remain independently queryable from server logs via `npm run stats:traffic`. Henson authorized and deployed the first-party tracker under D14; D15 separately backfilled cleaned pre-tracker requests into the private dashboard.
- ECS nginx logrotate keeps 365 days as of 2026-07-12 (was 14; backup at `/etc/logrotate.d/nginx.bak-20260712`). Log history earlier than ~2026-06-28 is permanently lost — launch-to-date totals cannot be reconstructed before that day.
- September 2 publication: `personal-agent-as-my-os`, 2026-09-02 (zh + en; English keeps `draftTranslation: true`). It reframes the unfinished Coding Graph Loop as the production line through which a user-owned Personal Agent can acquire governed capabilities, while coding/browser/research agents remain replaceable providers. The published edit distinguishes Henson's market inference from disclosed vendor strategy, rejects the idea that providers are already commodities, and defines self-extension as versioned, reviewable, testable, human-gated, and reversible. Its explicit related-reading keys are `harness-governance-scar-tissue` and `agent-memory-knowledge-base`. The ChatGPT response is presented as one continuous left-bordered block, separate from Henson's prose. `npm run deploy:ecs` built 39 pages, passed 85 checks, validated/reloaded Nginx, and verified the site routes, RSS, and `/llms.txt` with HTTP 200; desktop and 390px browser checks had no overflow or console errors.
- Preceding published article: `harness-governance-scar-tissue`, substantially rewritten on 2026-08-21 and revised again on 2026-08-22 (zh + en). It relates the actual Finance path to Claude Code, DeepSeek Harness, and Codex Harness/App Server across six responsibilities. Coding Graph Loop material was intentionally reserved for the later standalone direction now introduced by `personal-agent-as-my-os`. Earlier: `agent-eval-methodology` (2026-08-16), `personal-agent-phase-one` (2026-08-07), and `all-in-personal-agent` (2026-08-03).
- Deploy note: the rsync step now runs with `--rsync-path="sudo rsync"` (see DECISIONS D10). Without it, a content-adding deploy fails with "Permission denied" because the non-root `henson-admin` cannot write into the `root:www-data` target directory.
- This machine has `core.hooksPath=.githooks`; the knowledge-base sync default is `/Users/admin/henson-knowledge-base` and can still be overridden with `KB_DIR` on another machine.
- September 2 release gate status: Henson explicitly authorized that revision after local build, acceptance checks, and zh/en desktop/mobile preview. The revision is now deployed; future article releases must follow the same gate before `npm run deploy:ecs`.
- If this machine cannot build because `@astrojs/sitemap` is missing from `node_modules`, run `npm install` first.

### Loop Engineering Article TODO

- [x] Build the daily iCloud-to-Xiaohongshu loop and publish its reusable implementation at `hensonzyw-git/social-media-publish-loop`. The public repository excludes runtime state, personal configuration, images, drafts, publication evidence, browser data, and knowledge-base content.
- [ ] Run it on real material several times and record: manual minutes saved per post, human intervention count, duplicate/failed upload rate, and time from `ready` to final review.
- [x] Replace the article's pre-run hypotheses with the first observed result, including the Chrome foreground upload failure, bounded-verifier lesson, one-shot state boundary, and post-publication KB sync. Keep the multi-run metrics explicitly unproven.
- [x] Recheck that no private work data or platform-sensitive information enters the public article. Restaurant identity and spend amount were fuzzed out of the first-run evidence in both languages before publication.
- [x] Review the English draft translation after the Chinese evidence update; `readMins` stays 15. The en file keeps the site-wide `draftTranslation: true` convention.
- [x] Published 2026-07-11 with Henson's explicit approval: removed `draft: true` from both language files, set `date: 2026-07-11`, added the bilingual routes + GATE1 pair + RSS inclusion to AC (65 checks green), verified no mobile overflow, and deployed to ECS.

## Closeout

Update `PROJECT_STATE.md`, `docs/DECISIONS.md`, `docs/PROJECT_LOG.md`, and `docs/HANDOFF.md` when project direction or current state changes.

### Current (2026-10-30)

Open Wardrobe AI entry added (or in flight): see `src/content/ai/open-wardrobe.*.md`. Deploy via `npm run deploy:ecs` after merge.
