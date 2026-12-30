# Decisions — Personal Homepage

## D1 — This Repo Is Not The GitHub Profile README

`henson-personal-homepage` is the personal website repo. The public GitHub profile repository is `hensonzyw-git/hensonzyw-git` and is excluded from this context-file sync.

## D2 — Chinese Default, English Mirror

The site uses Chinese as the default language and maintains English mirror routes for key pages.

## D3 — Private Work Projects Stay Private By Default

Current public navigation does not expose a career project page. Work project materials remain private unless the user explicitly asks to publish them.

## D4 — Astro Content Collections Are The Content Layer

Blog and AI practice content should be managed through Markdown content collections and paired language handling rather than hardcoded page-only content.

## D5 — Design Direction Comes From Existing Design Artifacts

Preserve the design direction in `docs/design/` unless a newer approved design artifact is provided.

## D6 — GEO Metadata Is Generated From Existing Content Data

AI/search discoverability metadata should be generated from the canonical content collections and shared layout helpers. Blog detail pages emit JSON-LD (`BlogPosting`, `Person`, `BreadcrumbList`) and Article Open Graph metadata. Real content revisions use optional frontmatter `updated` values, which drive machine-readable `dateModified`, Article modified time, sitemap `lastmod`, and `/llms.txt`; build time must not impersonate content freshness. The visible article header remains publication date + reading time to avoid metadata noise. `/llms.txt` is generated at build time from the bilingual blog and AI-practice indexes rather than hand-maintained. The site remains a single-author personal blog, so no redundant visible byline, RSS feed, or expanded entity-graph layer is added solely for GEO.

## D7 — Basic Traffic Stats Come From Server Logs

Basic visit counts should be derived from ECS/Nginx access logs, not frontend analytics scripts. The public static site remains free of tracker pixels, third-party analytics CDNs, and client-side behavior-event collection unless a future product decision explicitly changes that boundary.

## D8 — Social Publication Completes Only After Durable Knowledge Sync

The social-media loop records execution truth in its own `.loop` state. `ready_for_final_review` means the publisher page was verified, not that the post is public. After Henson confirms publication, the task enters `kb_sync_pending`; it reaches `archived` only after the publication page, knowledge-base index, and append-only knowledge-base log are all verified. The Personal Homepage does not infer completion directly from chat history or the source material leaving `inbox/`; its article and project context must be updated from this durable evidence.

## D9 — The Public Social Loop Repository Contains Harness Code Only

The public `social-media-publish-loop` repository may contain the reusable state machine, CLI, tests, generic documentation, and placeholder configuration. It must exclude `.loop` runtime state, real source material, images, drafts, publication evidence, browser/profile details, personal filesystem paths, and knowledge-base content. Personal values belong only in ignored local configuration.

## D10 — Deploy rsync Escalates Via sudo (Non-Root Login + Passwordless sudo rsync)

Production deploys log in as the non-root `henson-admin` (no root SSH login) and escalate only for privileged steps. The rsync step runs with `--rsync-path="sudo rsync"` so the file sync can write into the `root:www-data` target directory; the post-sync `chown`/`chmod`/`nginx -t`/`reload` steps already run under `sudo`. `henson-admin` holds `NOPASSWD: ALL` in sudoers, so no interactive password is needed. This completes the migration begun in d52d364, which added sudo to chown/chmod/nginx but left rsync unprivileged — so the first content-adding deploy after a permission normalization (which leaves the directory at `root:www-data` 755/644) fails with "Permission denied" on `mkdir`/`mkstemp`.

## D11 — Related Reading May Be Editorially Matched

Blog frontmatter may provide an ordered `related` list of entry keys when an author has a stronger semantic match than simple recency. The detail page resolves those keys in the active language and preserves the declared order. Entries without an explicit list retain the strict same-category, newest-first fallback; the site never fills empty slots with unrelated posts merely to populate the section.

## D12 — Article Publication Requires Explicit Release Authorization

Henson clarified the scope on 2026-12-30. For a new or materially revised public article, complete the local build, acceptance checks and bilingual preview, report the results, then wait for Henson’s approval before publishing the article.

AI project version updates have standing approval for the personal site. Verify the release details, run the build and checks, preview both languages on desktop and mobile, then deploy directly and verify both live pages. Keep pending article changes out of that deployment.

## D13 — Editorial Tables Keep Native Layout

`Prose.astro` wraps rendered Markdown tables in a build-time scroll container. Borders and overflow belong to that wrapper; the table retains native table layout and fills the container. Do not set `display: block` on the table itself: below 860px that allowed its frame to fill the article while internal columns occupied only their intrinsic width. This approach needs no client JavaScript or new Markdown dependencies.

## D14 — First-Party Events And An Authenticated Static Dashboard

On 2026-09-23 Henson requested instrumentation and a publicly reachable private dashboard, and selected an independent username/password. This supersedes D7's no-frontend-event boundary. The public Astro site remains static: a same-origin vanilla JS tracker records pageviews, reading-depth signals and contact/repository/link intent. Nginx writes a dedicated restricted event log; a minute-based Python standard-library batch process generates aggregates. No application backend, database, third-party tracker/CDN or additional always-on service is introduced. The existing ECS was verified to have about 540 MB available and also hosts Personal Agent, so the batch has explicit resource limits.

The dashboard is a separate private operational artifact at `/analytics/`, outside `dist/`, public navigation and sitemap. Nginx Basic Auth protects the whole prefix including JSON and assets; noindex is supplementary. No new bilingual public route is created. Credentials stay outside Git. UV is explicitly IP + browser based estimation; reading thresholds mean visible time plus scroll depth, not verified comprehension. Historical server-log stats stay separate. The repository's explicit production release gate was satisfied by Henson's 2026-09-23 deployment authorization; this implementation is live.

D14 credential refinement: Henson explicitly requested manual configuration without displayed/printed credentials. `npm run analytics:configure` hides both username and password entry and saves only a salted SHA-512 crypt hash in a 0600 local file. Deployment requires this preconfigured file and synchronizes its account/hash over SSH stdin, including intentional changes on subsequent authorized releases. Plaintext is never persisted or passed in arguments. Actual login is verified by Henson, since the deployment process has no plaintext password.

Henson subsequently set the minimum password length to 8 characters. Hidden input, double entry and hash-only storage remain unchanged.

Production note: the ECS `sites-enabled/zhuyawei.com` is a copied file, not a symlink. Analytics installation updates and backs up both enabled and available configurations.

## D15 — Historical Server Requests Stay Separate From Browser Events

The private dashboard includes a one-time aggregate of pre-tracker Nginx access logs. The cutoff is 2026-09-23 18:47 Asia/Shanghai, before the first frontend tracker release; later access-log requests are not backfilled, preventing overlap. The importer accepts only GET/200 requests to currently published routes, filters known bots, assets/probes and non-public IPs, and strips URL parameters and referrer paths. Historical UV is an IP-based estimate; browser UV uses IP + User-Agent. Raw identifiers never enter dashboard JSON. The historical series is shown in its own section and is never summed with frontend events. The static snapshot remains available after raw logs rotate; its coverage is explicitly bounded by logs actually retained.

## D16 — Reading Time Is Derived Per Translation

As of 2026-10-10, blog reading estimates are computed at build time from each entry's own Markdown body by `src/lib/reading-time.mjs`; `readMins` is no longer a frontmatter field. The shared `BlogDetail` component uses the actual entry language, including fallback content, rather than copying the Chinese estimate to English. Markdown is parsed as a tree: headings, prose, link labels, inline code and readable HTML text count; fenced/indented code, images, link destinations/definitions, scripts/styles/SVG diagrams and markup do not. No client-side calculation is required.

Estimate minutes = ceil(Han characters / 400 + other words / 200), with a minimum of one minute. Unicode Han characters are counted individually, and other words use `Intl.Segmenter` in the content language. Mixed-language prose adds both contributions. These rates are conservative editorial assumptions for planning reading time, not empirical comprehension measurements. This supersedes the historical July 11 raw-character / 1200 convention and later manually entered estimates; publication and revision dates do not change merely because metadata is recalculated.

Validation: `npm run reading-time:test` covers language units, rounding, mixed text, independent translations and Markdown/HTML exclusions. The build acceptance suite checks every published translation's displayed estimate against its own source and rejects leftover manual values. Parser dependency is declared directly and locked.


## D17 — Private Wardrobe Adapter Exception (Local Candidate Only)

The approved wardrobe administration v0.2 is a narrow increment to D14: an independent Python standard-library Unix-socket adapter holds one dedicated human_adapter grant and exposes only fixed operator routes. The public Astro site stays static and independent of this service. The UI remains outside dist, public navigation, sitemap, RSS and llms; it is simplified Chinese and requires JS with an explicit noscript message. No bilingual public-route exception is implied elsewhere.

The whole `/wardrobe-admin` prefix uses the same analytics htpasswd file and realm, with a single configured operator username. Browser writes require exact Origin and signed double-submit CSRF; the browser never holds the wardrobe grant. Only category browsing, allowed labels, single-item edits, 2592000-second soft deletion and restoration are in scope; images and product identity remain read-only. No schema, connector, agent switch or permanent purge is introduced. Runtime deployment, credentials and real-data actions still require separate authorization. Implementation and deterministic local results are in the 2026-11-02 verification record; Nginx/socket/browser/UID evidence remains missing in this sandbox.

## D18 — OpenAlong Release History

On 2026-12-25 Henson required a matching update to the OpenAlong project in AI Practice for every official OpenAlong version, including patches. Update the Chinese and English project pages in the same release cycle. Include the current version, the UTC release date, detailed changes, any upgrade steps and a verified public source link when available. Keep one row per release and preserve older entries. A separate hook or plugin build number does not create an extra product release.

Follow [D12](#d12--article-publication-requires-explicit-release-authorization) for AI project updates. Publish directly after verification and preview. Confirm the version and notes on both public pages before marking the update complete. Record any failed verification in the handoff.
