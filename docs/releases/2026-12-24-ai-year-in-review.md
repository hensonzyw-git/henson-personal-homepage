# 2026 AI year in review — 2026-12-24

Henson explicitly approved production publication of both V7 pages after reviewing the preview. The [Chinese article](https://zhuyawei.com/blog/2026-ai-year-in-review/) and [English translation](https://zhuyawei.com/en/blog/2026-ai-year-in-review/) are live.

## Scope

Site commit `b4627bcca08a380727324ed7b7ebad10975ebc06` contains both sources and the paired route checks. The Chinese title and body reproduce the V7 Markdown exactly. Section 4 covers parallel work on Personal Agent. The English source retains the preview metadata. The generated site added two pages and removed none. On 12 earlier article pages, only the related reading section changed.

## Backup and deployment

Before deployment, the static site and analytics route manifest were backed up together at `/var/backups/zhuyawei-pre-ai-year-review-20261224-b4627bcca08a.tar.gz`. The archive passed gzip validation and a comparison against its source files. Its SHA-256 is `8902eaeecfaa808fd7b623192600514047c09f23326a0934d974ed845e569fbc`.

The approved local build produced 55 pages and passed 162 acceptance checks. Both languages passed layout and navigation checks at 1280 px and 390 px. Ran `npm run deploy:ecs` and verified the Nginx configuration and reload.

## Verification

- All 104 deployed static files matched the local build. The analytics manifest matched all 54 routes and includes both new paths.
- All 20 public URLs checked returned HTTP 200 and matched the build, including both articles, homepages, indexes, feeds, linked articles, sitemaps and `llms.txt`. The private analytics and wardrobe administration pages both returned HTTP 401 without credentials.
- The HTML matched the approved preview before and after deployment. Chinese SHA-256 was `458af5c618a13afc558a543d7df94f197f627608dd98439f8bb31c58731e8f92`. English SHA-256 was `4746ffa33b63d33c634025bb8af585a0e8adbe0b266dc1264d33e978aeca2427`.
- The site hook regenerated 22 local knowledge base mirrors. The Chinese article body matches its source.
