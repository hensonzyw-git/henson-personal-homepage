# OpenAlong article release — 2026-12-14

Henson reviewed the local preview and approved publication of the [Chinese article](https://zhuyawei.com/blog/openalong/) and its [English translation](https://zhuyawei.com/en/blog/openalong/). The release covers the article and its site checks. The OpenAlong service and private administration code were outside the release.

## Content

- Personal Homepage commit `8a06f01d00a955f4bdb2023486c4443382013081` includes both Markdown sources and the updated route and feed checks.
- The Chinese title and body reconstruct the approved `openalong.zh.draft.v2.md` byte for byte. The editorial copy is archived in OpenAlong commit `7767335`. The English file retains the preview's `draftTranslation: true` metadata.
- Both published HTML files match the local preview. The SHA-256 values are `8eb06ff1f076f1f94e486dd6fe46b79bf8bbb03ada6af788580e7aff062b8668` for Chinese and `3ab0997b5f2217eff9e0349ceb3b73bdd232175cb475e3adcbe210570cd8bed9` for English.

## Deployment and verification

- Local previews at 1280 px and 390 px covered both languages, the diagrams, all 16 section targets and switching languages. After updating to the latest site main, the release built 53 pages and passed all 157 acceptance checks.
- The verified pre-release backup at `/var/backups/zhuyawei-pre-openalong-20261214-8a06f01d00a9.tar.gz` contains the previous static site and the analytics route manifest. Its SHA-256 is `bd5f2cff76b3cc445dc838f14d4df64131c503ea783da11cbe32e3318fcbce6c`.
- Ran `npm run deploy:ecs`. Nginx validation and reload succeeded. All 102 deployed files matched the local build by SHA-256. The analytics manifest matched all 52 routes, including both new article URLs.
- Fourteen public URLs returned HTTP 200 and matched the local build, including both articles, both homepages, blog indexes, RSS feeds, sitemaps and `llms.txt`. Five unauthenticated requests covering analytics and wardrobe administration returned HTTP 401.
- The site generator refreshed 16 Chinese articles and five AI entries in the knowledge base. The new mirror matches the Chinese source. Only the sync date changed in the other 20 mirrors. Knowledge base commit `eb9db69` records the mirror, source links, index and log.
