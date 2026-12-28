# OpenAlong 0.5.0 in AI Practice — 2026-12-28

Henson authorized the push and deployment of the revised [Chinese](https://zhuyawei.com/ai/openalong/) and [English](https://zhuyawei.com/en/ai/openalong/) project pages after final verification. The site advanced from `9d4cc6f` through the existing preview `610825c` to content commit `c95650717c3d02a7f0bc038e80923b798985b756`. The source changes cover only these two pages and their project records.

## Content and preview

The [official manifest](https://openalong.com/downloads/release.json) lists version 0.5.0 as release 14, issued December 26 at 15:12:25 UTC. The [public source commit](https://github.com/hensonzyw-git/OpenAlong/commit/667ac6a4d88aed9a7a6971f0af77d006ad558fee) declares 0.5.0. Each project page shows December 28 as the page update date and December 26 as the release date. Five notes cover the signed release and five cover later hosted changes. Each language retains every previous row and link, with 15 versions, 14 linked version labels and 61 notes in total. The original 0.3.7 entry still has no standalone source commit.

The final preview and deployment builds each generated 57 pages and passed 176 checks. At 320, 390, 600, 601, 860 and 1280 px, both tables fit without horizontal overflow. The verified source link was the only HTML difference from the approved preview.

## Backup and rollout

Before deployment, all 107 static files and the 56-route analytics manifest matched the previous build. The archive `/var/backups/zhuyawei-pre-openalong-050-20261228-c95650717c3d.tar.gz` contains those 108 files. It passed gzip validation and a comparison with the originals. Its SHA-256 is `379f269d815d545e5f0df94c2b8264ec166e89b9ad7c2add5cab5c327057aace`.

The standard `npm run deploy:ecs` workflow completed. Nginx passed its configuration check and reloaded. All 107 static files matched the linked preview and the analytics manifest was unchanged. Besides the two project pages, only dates changed in both AI lists, llms.txt and the two sitemap files. No articles changed.

## Live verification

- All 22 public URLs tested returned HTTP 200 and matched their preview bytes. The analytics and wardrobe admin endpoints returned HTTP 401 without credentials.
- The two live pages contained the expected version, release date, source link and all ten new notes. Chinese HTML SHA-256 is `db3f1db24a4ad34ab9ccfb5907e15a2803d02d1380e64b3f9c71692ca1ec812a`. English HTML SHA-256 is `f083e258835ffd4e895df19f003640d3cee0d37d74a72acaee4a764ee9a8a533`.
- The post-commit hook skipped the local knowledge base mirror because the configured directory was absent. This release did not change that repository.
