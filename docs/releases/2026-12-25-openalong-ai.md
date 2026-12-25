# OpenAlong in AI Practice — 2026-12-25

After reviewing the bilingual preview, Henson authorized the long table for production, including the site commit, push, deployment and verification. The [Chinese project page](https://zhuyawei.com/ai/openalong/) and [English translation](https://zhuyawei.com/en/ai/openalong/) are live.

## Scope

Site commit `9d0afcfd1d3831cf0af45f81571f78b54015b4c8` adds both project pages, a cover, responsive table styles and acceptance checks. Each language shows 48 notes across 13 versions from 0.1.0 through 0.3.11. Each row displays the release date and all its notes together. See the [project log](../PROJECT_LOG.md) for sources and the early release history.

The build added three static files and removed none. The earlier OpenAlong article and the body content of all ten existing AI detail pages remained unchanged. This release covers only the personal site.

## Backup and deployment

All 104 live files matched the previous build before deployment. The site and analytics route manifest were backed up to `/var/backups/zhuyawei-pre-openalong-ai-20261225-9d0afcfd1d38.tar.gz`. The archive passed gzip validation and a comparison against the source files. Its SHA-256 is `f0c226877f267df03e225ffca6944be0bf6a6064762ea03feb53237286f18169`.

The local build produced 57 pages and passed 176 checks. Both languages passed table layout checks at 320, 390, 600, 601, 860 and 1280 px. Deployment with `npm run deploy:ecs` repeated the build and checks. Nginx passed its configuration test and reloaded successfully.

## Verification

- All 107 deployed static files matched the approved preview. The analytics allowlist matched all 56 routes, including both new paths.
- All 20 public URLs checked returned HTTP 200 and matched the build. The analytics and wardrobe administration pages returned HTTP 401 without credentials.
- The Chinese page SHA-256 is `b2c55474f4677364ddc11adb5992351d00f81c3915bf473ec37e78dc5b565cb3`. The English page SHA-256 is `ca0b66230b8e3d2cce05a9a7f1a9c55bd9b6f33706c24e2d2d9bd0ec088f6689`.
- The site hook refreshed 23 local knowledge base entries. The Chinese project page matches its source.

## Version 0.3.12

Later on December 25, Henson reviewed the preview results and authorized the site update, push, backup, deployment and verification. Site commit `ee0322de60efc41b39ede89928be789ed1eb5aa8` updates the version summary and prepends one row in each language. The [official manifest](https://openalong.com/downloads/release.json) gives the UTC release date of 2026-12-25. The [public source commit](https://github.com/hensonzyw-git/OpenAlong/commit/96abf255424ce25b0f6c0dba03803ac2f568e233) declares 0.3.12. The previous 13 rows are unchanged.

- The local and production builds each produced 57 pages and passed all 176 checks. Both previews showed 14 versions and 51 notes at 320, 390, 600, 601, 860 and 1280 px.
- The 107 live files matched the previous build before deployment. The site and analytics route manifest were backed up to `/var/backups/zhuyawei-pre-openalong-0312-20261225-ee0322de60ef.tar.gz`. The archive passed gzip validation and a comparison against its sources. Its SHA-256 is `6a53ebccaf399e72a79b9d4e744d04b13ef505c825897b655e279ac1416b6b61`.
- After deployment all 107 files matched the preview. Only the two OpenAlong project pages changed. The 56 analytics routes matched the generated manifest. Nginx passed its configuration test and reloaded. All 20 public URLs checked matched their expected files. Both protected endpoints returned HTTP 401 without credentials.
- The Chinese page SHA-256 is `db7291a572468f6c6fa6f30f764cbdf358f5d9f38dcff3ae93daf8a933d9b3d0`. The English page SHA-256 is `ac1e388d482bd50dec8cbbc96f648d5146d7bdc738e0bee11f1b58abc42d5d47`. The site hook regenerated 23 local mirror entries and the Chinese project page matched its source.
