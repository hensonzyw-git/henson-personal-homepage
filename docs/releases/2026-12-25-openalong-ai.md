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
