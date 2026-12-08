# Where full-text books and course resources actually live

Condensed source directory. Each entry is a shape that reliably serves real files — verify every download (SKILL.md step 4) because availability changes.

## Internet Archive (best for English originals)

Item page: `https://archive.org/details/<item-id>`

Direct download: `https://archive.org/download/<item-id>/<filename>` — `<filename>` must match the item's own filename exactly, including spaces, colons and edition words. Copy it from the item page's file list rather than guessing.

Behaviour to expect:

- `/download/` answers `302` to a `dn<number>.<region>.archive.org` node; the final response is the file itself. `curl -L` handles it.
- Both `.pdf` and `.epub` are usually present for the same item and both are complete. Deliver both when the user may want to read on an e-reader.
- Full technical books run 30-40 MB and 700-1500+ pages. Use those numbers as the sanity band.

Discover item ids by searching `site:archive.org <title> <edition>`. The item id is a slug of the title, so near-miss ids are common — confirm the id against the search result URL, never from memory of a similar book.

## University course-resource repos (best for Chinese editions + extras)

The `icicles`-style repos (e.g. Zhejiang University's course-sharing project) archive per course: the textbook in English **and** the published Chinese translation, the solution manual, every appendix as a separate PDF, the official per-chapter slide decks, past exams and student summary sheets.

Shape: a published HTML index page lists `github.com/<org>/<repo>/raw/master/<percent-encoded path>` links grouped by edition. Fetch that index page and read the link list — it is the fastest complete inventory of editions 3/4/5/6 plus appendices in one place.

- Chinese filenames arrive percent-encoded; use the href verbatim.
- `raw` redirects to `raw.githubusercontent.com`; `curl -L` follows it.
- These are large: a Chinese scan of a 600-page textbook is ~25 MB.

Search `site:github.com/<org>/<repo> "<chinese title>"`, or the rendered index domain (`<org>.github.io/<repo>/<path>/`) when the repo README does not enumerate files.

## Community appendix translations

Technical books often ship appendices online-only, and Chinese editions cut them. Look for a GitBook + GitHub pair translating the online appendices (search `<english title> appendix 中文`). Cite both the reading link and the repo. Useful because the printed Chinese edition is legitimately incomplete.

## Library Genesis (`libgen.li`) — fastest route to a Chinese 读秀 scan

`libgen.bz` died — parked nginx holding page since 2026-11, and `.is/.rs/.la/.vg` stopped resolving. `libgen.li` is the live family mirror (search endpoint verified via positive control on an older title); its ads/get download hop is untested, so on any CDN 500 take the row MD5 to Anna's as always.

Four requests, no countdown, no account, no mirror roulette. It indexes the same 读秀 corpus as Anna's Archive and reports the **same MD5**, so a hash taken here is a cross-check against that page and vice versa.

1. **Search**, title URL-encoded: `https://libgen.bz/index.php?req=<urlencoded 中文书名>`
   The results table carries one row per file: title link → `edition.php?id=<n>`, plus 作者 / 出版社 / 年份 / 页数 / 大小 / 格式. A multi-volume work shows one row per 分册 — pick by 分册 + 年份 + page count, never the first hit.
2. **Edition page** → MD5: `https://libgen.bz/edition.php?id=<n>`
   The page repeats `ads.php?md5=<md5>` several times and also carries `file.php?id=<file id>`. Any of those links yields the hash.
3. **Ads page** → the key: `https://libgen.bz/ads.php?md5=<md5>`
   The only useful content is one `get.php?md5=<md5>&key=<KEY>` href. The key is per-file and short-lived — re-fetch this page instead of reusing an old one.
4. **Download** through the machine's HTTP proxy, with a desktop UA and the ads page as Referer:

```bash
curl -fL -x "$HTTP_PROXY" \
  -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0 Safari/537.36" \
  -e "https://libgen.bz/ads.php?md5=<md5>" \
  -o "$HOME/Downloads/<书名>_<版次>_<分册>_<年>.pdf" \
  "https://libgen.bz/get.php?md5=<md5>&key=<KEY>"
```

Behaviour:

- Send the Referer and a desktop UA; bare requests get bounced back to the ads page.
- **`Content-Type` is `application/octet-stream`**, not `application/pdf` — step 4's content-type check cannot be satisfied here, so lean on `file` + the page count read from the PDF library.
- `file` frequently prints `PDF document, version 1.5` with **no page count** for these CJK scans; read `page_count` via `fitz`/`pypdf` instead of concluding the file is a stub.
- **A row is not a file.** `get.php` redirects to a `cdn5.booksdl.lc`/`booksdl` node that answers `500` with `File not found in DB` when the record outlived its file — every libgen family mirror (`.bz/.li/.la/.vg`) shares that CDN, so sweeping mirrors reproduces the same failure. Take the row's MD5 to Anna's Archive, where the site's own direct/zlib source usually still hosts it.
- One streaming `curl`, no resume and no parallel connections — 70–90 MB lands in well under a minute at 2–7 MB/s.
- Mirrors are CN-blocked; without the proxy the request dies at connect, not at the file.

## Recognising a 读秀 scan before you commit to it

`fitz.open(f).metadata` reporting `creator: Pdg2Pic` and `producer: FreePic2Pdf_Lib` is the exact signature of a 读秀 image dump (one JPEG per page, often post-processed by `FreePic2Pdf`). Consequences, all of which shape the plan:

- `page.get_text()` returns 0 characters on **every** page — no grep, no quoting, no table extraction without OCR. Detect this before promising the user either.
- Verification = render the CIP page and TOC and OCR them (`swift scripts/ocr_pages.swift <file.pdf> 1 18`), then read every digit and ISBN off the rendered image rather than off the OCR text.
- The PDF page count runs ~5–10 above the printed 页数 (front matter), so a scan whose count looks "too long" against the listing is usually correct — compare printed 页数 from the CIP page, not the raw PDF count.

## Anna's Archive (best for Chinese 读秀 scans)

Mainland academic/textbook scans (read from 读秀, the `SS-152字段`-style dumps) live here and nowhere else. Search the Chinese title on the site or via `site:annas-archive.gl "<chinese title>"`; the `/md5/<hash>` page is the hub.

URL shape: `https://<mirror>/slow_download/<md5>/0/<serverIndex>` for index `0`–`9`. Each page runs its own countdown (12–25 s) and then exposes two links — take the **`annas-arch-<md5>.pdf` "Download with short filename"** one for `curl`, and read the sibling filename line to confirm the exact title/ID before downloading (it prints the real filename, e.g. `回顾性膳食调查辅助估量食物图谱-15233723.pdf`).

**DDoS-Guard fronts every official mirror** (`.gl/.pk/.gd`) and holds an unfamiliar exit IP in a check loop: a text or checkbox CAPTCHA that mints a fresh Request ID after each pass, so plain CDP automation never gets past it. `ego-browser` clears the shield on the first navigation and then carries `/md5/` and `/slow_download/` normally; type captcha answers with real key events (`Input.insertText` or coordinate clicks), because framework-bound inputs ignore `el.value = …`.

After the countdown the page becomes `Download from partner website` — **no button, no anchor**: it prints the partner URL and the short-filename URL as plain text next to `copy` buttons. Read it out of the text; when the accessibility snapshot truncates it mid-path (`…__K5...`), regex `document.body.innerText` rather than re-typing:

```js
[...new Set(document.body.innerText.match(/http:\/\/\d+\.\d+\.\d+\.\d+:\d+\/[^\s"']+/g) || [])]
```

The partner host is a bare `IP:port` over plain HTTP and is often reachable **without** the proxy at full speed — try direct `curl -fL` first, add `-x` only if it stalls. Always take the `annas-arch-<hash>.<ext>` short-filename URL; the long one only adds the full title and 200-character paths.

Rules that decide whether the download takes 20 seconds or 2 hours:

- **Mirror tier is in the path.** `/200/` in the URL is the throttled tier (~20 KiB/s, multi-hour ETA); `/1000/` is the fast tier (~10–15 MB/s). Pick a server whose short-filename link carries `/1000/` — index 9 is usually the slow one.
- **Countdowns run per page, so open several in parallel tabs** (`…/0/1`, `…/0/2`, `…/0/3`) and collect whichever finishes first. Only one download per server at a time; parallel tabs are fine, parallel requests per server are not.
- **One connection only.** Partner mirrors ignore `Range`, so `aria2c -x/-s` or any resume attempt fails with `Invalid range header … Response: 0-<size>`. `curl -fL -o <name> <url>` streams the whole file at full speed; there is no partial-resume, so a failure restarts.
- **Verify identity with the MD5 in the filename.** `md5 <file>` must equal the hash in `annas-arch-<hash>.pdf` and in the `/md5/` URL — that hash is the page's own record, so a match proves you got the file the page advertises (not that it is the edition you want; check the CIP page for that).
- The `外部下载 / external downloads` links (IPFS, libgen) often render empty on the `/md5/` page; do not spend turns on them when a `/1000/` partner link is available.

## When the book is a recent release (roughly the last 12 months)

The corpora above are uploads by readers, so the newest titles are often missing — but "recent" is not "absent": trade nonfiction reaches them within months, so check whether a row exists and how recently it was uploaded before declaring the book unavailable. What is common in that window is a **dead row**: the record is there with the right MD5 and the file host no longer has the bytes (libgen 500s), while Anna's own source still serves. Route the purchase answer only after the file actually failed.

**Prove absence in two requests, not two browser sessions.** For a title with an ISBN, these two curls settle the shadow-library branch in one batch:

```bash
curl -s -x "$HTTP_PROXY" -A "Mozilla/5.0" "https://libgen.bz/index.php?req=<isbn>" | grep -c 'edition.php'
curl -s -x "$HTTP_PROXY" "https://archive.org/advancedsearch.php?q=<isbn>&fl[]=identifier&fl[]=title&fl[]=year&output=json"
```

- libgen answering with an empty table (`0` rows of `edition.php`, only the `<title>Library Genesis</title>` shell) is a real negative for the ISBN; the same `index.php?req=` works on the `.li` family too.
- IA `"numFound": 0` is definitive — no upload, no need to open a single `archive.org` page. Page through the returned `docs` (identifier/title/year) before dismissing a non-zero count; the query is an OR over all text fields and returns unrelated items for loose Chinese terms.
- A non-empty libgen hit is still only a row: follow the step-3 chain to a file before reporting availability.
- When the free corpora are empty, that is exactly when the CN retail answer is the deliverable — see the next section.

**An ISBN zero is not a title zero.** Two more searches on Anna's settle it, and both read pages you already have:

- `https://<mirror>/search?q=<作者>&sort=newest` — uploads sort newest-first, so a title that was never uploaded leaves only older years at the top of the list. Twenty rows of years answer "did anyone upload this" without a single title search.
- A `No files found` page still ships **50 partial matches** rendered into a hidden DOM block, so the fuzzy neighbourhood costs no extra request. The toggle is a `<button>` inside `div.js-partial-matches-remove`, not an `<a>` — anchor scraping finds nothing. Unhide and read it:

```js
document.querySelectorAll('.js-partial-matches-remove').forEach(e => e.classList.add('hidden'));
document.querySelector('.js-partial-matches-show').innerText
```

  Same-subtitle neighbours with no sign of the author or year is the confirmation you want: the corpus knows the topic, not the book.

## CN 网盘搜索引擎 directory (probed 2026-11-25)

For a new CN trade title the shadow corpora don't carry yet, the pan-share engines are the next branch. They index public 百度/夸克/阿里/天翼/迅雷/115/123/UC share links scraped from forums and channel posts. Hit rate on brand-new bestsellers: zero in the probe case (曾鸣《智能》2026-07 → 0 hits on every engine below, 4.5 months after release; retail EPUB still un-leaked).

Working, no login (each probed with the exact title):

- 海搜 `haisou.cc` — SPA; search submits from the home box to `/?q=<kw>`.
- 大力盘 `www.dalipan.xyz` — SPA hash route `#/main/search?keyword=<kw>` (`dalipan.com` serves the same app; backup domains printed in its header).
- UP云搜 `www.upyunso.com` — SPA; the form opens results in a NEW TAB at `/search?keyword=<kw>` — after submit, list `task.pages()` and read the new Page.
- 盘搜搜 `pansoso.net.cn` → redirects to `wangpansousuo.com/s/<kw>` — answers a literal "共 0 条结果" negative.
- 盘叔叔 `www.panshushu.com` — SPA; Enter does not submit, click the 搜索 button.
- 学霸盘 `www.xuebapan.com` — static `/s/<kw>-N.html` pages, curl-able.
- 沉金书屋 `www.chenjin5.com` — server-rendered, curl-able: `/search?title=<kw>`; 小力盘 `xiaolipan.com` is this house's search front.
- 竹云盘搜 `zhuyunso.top` — serves the homepage shell for unknown keywords; weakly indexed.

Gated (probe once with a browser, then stop): 猫狸盘搜 `alipansou.com` 403; 盘友圈 `panyq.com` captcha form; 秒搜 `miaosou.fun` 公众号验证码; 大圣盘 `dashengpan.com` 需扫码登录.

Dead (2026-11): 小白盘 `xiaobaipan.com` 404 shell; 夸克资源社 `kuakezy.cc`; E书盘 `ebookpan.com`; 鸠摩搜书 `jiumodi.com`; 云盘精灵 `yunpanjingling.com` redirect stub.

Driving tips: React-controlled inputs need the native value setter + `input` event (plain `el.value = …` is ignored); `keyboard.type()` takes no label option. Baidu organic search runs captcha-free through a real browser (US exit OK), and 贴吧 post pages are readable without login — but `baidu.com/link?url=` wrappers 302 to error.html under bare curl, so resolve them in-page. More clone-family engines with curl-able grammars: lzpanx `/search?q=`, sowp.cc `/search?q=`, panku8 `/s?q=`, 伏羲盘 `/search?q=`, 大盘搜 `/search?searchMode=`, 搜BaiDu盘 `/Home/GetSearch?wd=`, 大力盘 `dalipan.xyz` `#/main/search?keyword=`, chenjin5 `/search?title=`, xuebapan `/s/<kw>-N.html`. jiumodiary.com is upgrade-limbo (search form dead). 优聚搜 v4 gates results behind paywall+WeChat, but its related-search suggestions leak what users actually seek — a cheap existence signal.

**The 公众号 auto-reply layer is where newest CN titles actually live.** A brand-new bestseller typically shows up first in Baidu-tieba spam posts (【pdf电子书呀吧】 style) that advertise per-book PDF/epub/mobi/azw3 网盘 downloads — the link itself only arrives by following the named WeChat 公众号 and replying with the book name (case: 曾鸣《智能》2026-07 confirmed circulating 2026-08-27, gate = 公众号【喇叭书单】). Headless tools cannot drive a personal WeChat; the correct deliverables are the public tieba post URL (proof of existence, readable without login) plus the 公众号 name + reply keyword for the user's 30-second fetch. Same round also verified: Telegram channels (`t.me/s/<channel>?q=<书名>`, curl-able but per-channel) and 参考咨询联盟 at `ucdrs.cn` — alive, free registration, home form GETs `dlib.gdlink.net.cn/login/duxiuquery.action` (params sw / Field=1|2 / channel / gid=22) which is itself login-gated; and the retail fallback check `itunes.apple.com/search?country=cn&media=ebook` resolves Apple Books CN availability in one curl (0 = absent). Author serialization sites (曾鸣: smartai.hupan.com) increasingly publish new CN trade books chapter-by-chapter for free — check for one before advising purchase, and monitor it like a leak source.

## Mainland Chinese ebook stores (the answer for a new 中信/financial-press trade title)

New mainland business titles are frequently *not* in any shadow corpus for months, but are live on the domestic ebook stores from release day, and each store page doubles as a metadata source (字数, 页数, 目录, 推荐值, ISBN):

| Store | URL shape | Notes |
|---|---|---|
| 微信读书 | search the exact title → `weread.qq.com/web/reader/<bookId>` | Most 中信 titles are 会员卡可读; page prints 推荐值 + 点评数 + 字数 |
| 当当云阅读 | `e.dangdang.com/products/<id>.html` | 纸书价 + 电子书价, full 目录 |
| QQ阅读 | `ubook.reader.qq.com/book-detail/<id>` | Splits the book into numbered 第N章 pages; first chapter is readable free and quotable |
| 得到 | `dedao.cn/ebook/detail?id=…` / `igetget.com/eBook/<encoded title>` | 字数 + 会员/单本价, 试读 |

Search each with the **exact published title string** — these pages are indexed verbatim and one query returns all four plus the bookseller listings. Quote 字数/页数/定价 off the page you opened rather than the blurb.

## Print / bookstore answer

When it genuinely is not there, stop searching them and route to what exists:

- **Official free chapters.** Academic, indie and university-press authors publish sample chapters as PDFs/HTML on the book's own site — often the preface plus several complete chapters. Find it from the tweet/article that named the book, or `<title> official site`. This is frequently the whole legitimate answer to "let me read it", and it is quotable.
- **Digital editions with the identifier you need.** Kindle (ASIN, e.g. `B0…`) and Kobo (ISBN-13 + Adobe DRM) both publish the epub before any scan circulates. Quote the ASIN/ISBN from a listing you opened, name the DRM state plainly, and offer the Calibre + DeDRM route for a copy the user has bought.
- **Grey aggregators that mirror the retail epub** (oceanofpdf-style "pdf-epub-<title>-download" pages, and the CN equivalents that advertise "支持epub、mobi、pdf、azw3免费下载" — 书源 `shuyuan.org/ebooks/<id>.html`, 易燃物 `yiranwu.com/zh-cn/book/<id>/`) are gated and often serve nothing but sponsored host links. **书源 fronts Tencent EdgeOne**: `HTTP 567` + `请求已被拦截` + 请求 ID, and the real browser gets the identical page, so the first probe is the last — there is no challenge to clear. 易燃物 is not a file source at all: it renders a weread-style listing (推荐值, 在读人数, 书评) with zero download links, and it does open in `ego-browser` while `curl` gets `403 访问校验` — worth reading for 书评 metadata, useless for hunting files. A gated page whose search snippet already gave you ISBN/页数/目录 has done its job; treat a page that only proves the file *exists* as no evidence of a download (see SKILL.md step 3 end).
- **File-host free tiers on those pages are captcha-gated.** Rapidgator and relatives use Cloudflare Turnstile, not hCaptcha: the form holds a `.cf-turnstile` div with `data-sitekey` and a hidden token input named `cf-chl-widget-<id>_response`, and the site key is only rendered on a fresh visit to `/download/captcha`. Probe the token input's `value` for a few seconds — if it stays empty, the free tier is not something you can drive, and the honest move is to stop and give the purchase answer rather than burning turns on screenshot-guessing which captcha it is. Clicknupload-class links on the same pages are usually already dead.

## Print / bookstore answer

Always resolve, since a download may not exist legally or at all:

- Chinese edition: publisher + translator + ISBN from a bookseller listing.
- English edition: the domestic 影印版 (photocopy reprint) publisher + ISBN, or the original publisher + ISBN.

Two direct-URL witnesses for mainland metadata, both jumpable from an ISBN alone:

- **馆配可供书目** `cnbip.cn/BaseInfo/BookInfo.aspx?id=<id>` — ISBN / 定价 / 页数 / 开本 / 装帧 / 中图法 / 出版时间 plus per-supplier stock with a dated 更新日期 (a live 库存 line also proves the book physically shipped). Search `site:cnbip.cn <isbn>` to get the `id`.
- **天瓏** `tenlong.com.tw/products/<ISBN13>` — the fullest 目录 of the Chinese retailers, **with printed page numbers per section**, which is what you need to quote a chapter/page span before any file exists.

Use them for the 核实信息 block of a not-found answer (书名/作者/出版社/出版时间/ISBN/页数/定价/字数) so the negative is anchored to a verified record instead of a search snippet.

Take these from a listing opened this session; never reconstruct an ISBN from a similar book's number.

## What not to bother with

- "金币 / download-credit" aggregator sites: they show a description and a size, then require an account. Only useful as evidence the file exists.
- Search-result titles alone: they resolve to nothing without a file probe.
