# OneTap Save (一键存)

**Local-first browser extension (`v1.0.29`) for Google Chrome, Microsoft Edge (Desktop & Android), and Firefox (140+ Desktop & Android) — supporting 165+ sites for MP4/M3U8/DASH videos, 90+ e-commerce SKU ZIPs (WebP → JPG), 32-platform profile batch workbench, 30-platform comment CSV + AI analysis, offline Whisper subtitles, and privacy-blur screenshots — plus 20 free zero-upload browser tools in 40+ languages.**

[Official Website](https://onetapsave.com/) · [Documentation](https://one-tap-save.mintlify.site/) · [简体中文说明](README.zh-CN.md) · [Plugin Comparison](COMPARISON.md) · [FAQ](FAQ.md) · [20 Free Local Tools](https://onetapsave.com/tools/) · [Supported Sites (165+)](https://onetapsave.com/supported-sites) · [Telegram Community](https://t.me/onetapsave)

---

## Install (Free, No Account Required)

- **Chrome Web Store:** https://chromewebstore.google.com/detail/hknnkacdjiegggmfcmdhhfkblfejmnbc
- **Microsoft Edge Add-ons (Desktop & Edge Android):** https://microsoftedge.microsoft.com/addons/detail/ipjpigidjabpmnahjnfokakadmplinjd
- **Firefox Add-ons (Firefox 140+ Desktop & Android):** https://addons.mozilla.org/firefox/addon/%E4%B8%80%E9%94%AE%E5%AD%98/
- **20 Free Browser-Only Local Tools (0 KB Uploaded, 40+ Languages):** https://onetapsave.com/tools/
- **Open-Source Pure-JS MP4 Soft-Subtitle Engine:** https://github.com/onetapsave/mp4-tx3g-muxer

---

## What's New in v1.0.29 (Cumulative Highlights since v1.0.20)

- **165+ Supported Sites (90+ E-Commerce Stores):** Added regional & global marketplaces including Amazon, Shopify, AliExpress, eBay, Shopee, Lazada, Rakuten, Mercari, ZOZOTOWN, BOOTH, Mercado Libre, Magazine Luiza, Ozon, Wildberries, Yandex Market, Avito, Miravia, PcComponentes, El Corte Inglés, Zara, Mango, Wallapop, Vinted, Carousell, Zalora, Myntra, HKTVmall, PChome 24h, Pinkoi, Digikala, Taobao/Tmall, 1688, JD, Pinduoduo, plus Love Stories TV and DeviantArt/Lemon8 single-page parsers.
- **E-Commerce SKU ZIP & True WebP/AVIF → JPG/PNG Conversion:** Auto-organizes `01_Main` / `02_SKU` / `03_Detail` ZIP folders with Excel-ready UTF-8 BOM SKU CSV, batch-converts WebP/AVIF to true JPG/PNG (preserving animated GIFs), filters avatars via **Large images only (≥400px)**, and adds right-click **"Copy as standard PNG"**.
- **32-Platform Creator & Inspiration Profile Batch Workbench (Pro, Free Preview):** Scan loaded profile & search feeds across TikTok, X, Instagram, Reddit, Pinterest, Threads, Facebook, Pixiv, Behance, Dribbble, ArtStation, DeviantArt, Lemon8, Unsplash, Pexels, Bilibili, Xiaohongshu, Douyin, Kuaishou, Weibo, Huaban, ZCOOL, LOFTER, VK, OK.ru & more — with click-to-enlarge lightbox preview, standalone window pop-out, and local ZIP export with `metadata.csv`.
- **30-Platform Structured Comment & Review Export + AI Pain-Point Analysis:** Extract loaded reviews/comments locally into Excel UTF-8 BOM CSV, Markdown, or a 5-module AI analysis prompt for ChatGPT, Claude, or DeepSeek.
- **Offline Browser Whisper Speech-to-Subtitle:** Run Whisper Tiny, Base (~290MB), or high-accuracy Small (~967MB) 100% locally via WebGPU/JS (zero upload, automatic mirror fallback) to export timed SRT, timestamped plain text, AI Context Packs (`.md`), and 1-click AI SRT proofreading.
- **Full-Page Screenshot + Privacy Shield & Adaptive HLS Resilience:** Nested scroll-container stitching with sticky-header hiding, 1-click **Privacy Shield** auto-blur (emails, phones, cards, API keys, passwords), 30s resettable HLS timeout with 6 jittered retries & adaptive concurrency, and 0.1s lossless clip trimming + M4A audio extraction.

---

## What OneTap Save Does

OneTap Save detects the video, audio, subtitles, comments, and images already loaded in your active browser tab and saves them locally in one click — **with no separate desktop companion app (`0 MB` external binary) and no account required for free features**.

| Feature | Details |
|---|---|
| **Video, HLS/M3U8, DASH & M4A Audio** | Detects MP4, segmented HLS (`.m3u8`), and unencrypted DASH streams; remuxes locally to MP4 with 6-retry weak-network recovery, 0.1s clip trimming, and 1-click lossless M4A audio extraction (with 300% local volume boost & WAV export). |
| **90+ E-Commerce SKU ZIP & WebP → JPG** | Restores full-res originals across 90+ stores, sorts into `01_Main` / `02_SKU` / `03_Detail` ZIPs + Excel SKU CSV, batch-converts WebP/AVIF to real JPG/PNG, and adds right-click "Copy as standard PNG". |
| **32-Platform Profile Batch Workbench** | Scans loaded social & design feeds, filters by All / Videos & Originals / Covers Only, previews in lightbox, and exports local ZIP + UTF-8 BOM `metadata.csv`. |
| **30-Platform Comment CSV + AI Analysis** | Extracts loaded e-commerce reviews and social comments into Excel UTF-8 BOM CSV, Markdown, or 5-part AI pain-point analysis prompts. |
| **Offline Whisper & Bilingual `tx3g` Subtitles** | Runs local browser Whisper (zero upload) for SRT + AI Context Packs (`.md`), merges bilingual tracks, and embeds pure-JS ISO BMFF `tx3g` soft-subtitles into MP4 ([`mp4-tx3g-muxer`](https://github.com/onetapsave/mp4-tx3g-muxer)). |
| **Full-Page Screenshots & Privacy Shield** | Captures visible, region, delayed (3s/5s/10s), and nested-scroll full pages with annotations, Beautifier frames, Magic Eraser, and 1-click auto-blur for emails/phones/cards/passwords. |
| **Optional Cloud Backup (Pro)** | Upload directly to your own Google Drive, Dropbox, Microsoft OneDrive, Baidu Netdisk, WebDAV (Nextcloud / Jianguoyun / Alist / Synology), or Amazon S3 / Cloudflare R2 (credentials stay on your device). |
| **Privacy-First Local Execution** | Files download directly from the source site inside your browser session and never pass through OneTap Save servers. See [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md). |

---

## Free Plan vs. Pro

- **Free ($0, no account):** Unlimited standard MP4 videos, individual images, full-page screenshots, video frame grabs, single-HTML webpage archives, text excerpts, page attachments, local Whisper transcription, and up to 20 comments/reviews per export — plus **3 advanced downloads per day** shared across HLS/DASH merging, HLS clip trimming, image ZIPs, HLS/DASH audio extraction, and recording fallback.
- **Pro (optional, no auto-renewal, up to 3 computers):** Unlimited advanced downloads, up to 6 concurrent downloads, full 32-platform Profile Batch Workbench (ZIP + `metadata.csv`), unlimited comment/review exports, clean screenshots without signature bar, and automatic cloud backup. Plans: **30-Day Pass ($6)** · **1-Year Pass ($19)** · **Lifetime ($39)** (coupon `UPGRADE6` takes $6 off when upgrading after a 30-day pass). Full details: https://onetapsave.com/pricing

---

## Honest Limits & Compliance

- Does **not** decrypt DRM (Widevine, FairPlay, PlayReady) or bypass paywalls, logins, or private access controls.
- Live broadcasts are not supported.
- The **Chrome Web Store** edition restricts YouTube downloads per store policy ([why](https://onetapsave.com/guides/why-chrome-extensions-cant-download-youtube)); Edge and Firefox editions provide full support.
- Please save only content you own or have permission to keep, and respect each source website's terms of service.

---

## 2026 Comparisons, Guides & Free Local Tools

- [All 20 Free Local Browser Tools Hub (40+ Languages, 0 KB Uploaded)](https://onetapsave.com/tools/)
- [6 Best Video Downloader Extensions for Chrome, Edge & Firefox (2026)](https://onetapsave.com/blog/best-video-downloader-extensions-2026)
- [Best M3U8 & HLS Video Downloader Extensions (No Companion App, 2026)](https://onetapsave.com/blog/best-m3u8-hls-downloader-extensions-2026)
- [Best Bulk Image Downloader & WebP-to-JPG Extensions (2026)](https://onetapsave.com/blog/best-web-image-downloader-webp-to-jpg-extensions-2026)
- [Best Social Media & Designer Profile Bulk Downloader Tools (32 Platforms, 2026)](https://onetapsave.com/blog/best-social-media-profile-bulk-downloader-extensions-2026)
- [Best Comment & Review Exporter Tools (CSV + AI Analysis, 30 Platforms, 2026)](https://onetapsave.com/blog/best-comment-review-exporter-csv-ai-analysis-tools-2026)
- [Best Free Offline Video-to-Text & Local Whisper Subtitle Tools (2026)](https://onetapsave.com/blog/best-free-offline-video-to-text-whisper-tools-2026)
- [Best Full-Page Screenshot & Auto Privacy Blur Extensions (2026)](https://onetapsave.com/blog/best-full-page-screenshot-privacy-blur-extensions-2026)
- [Best Tools to Extract Audio (M4A / WAV) from Web Videos (2026)](https://onetapsave.com/blog/best-extract-audio-from-web-video-m4a-mp3-extensions-2026)
- [OneTap Save vs. Popular Downloaders & Capture Extensions (COMPARISON.md)](COMPARISON.md)
- [Frequently Asked Questions (FAQ.md)](FAQ.md) · [Supported Formats & Boundaries](SUPPORTED_FORMATS.md)

---

## Feedback & Community

- **Telegram User Group:** https://t.me/onetapsave
- **Bug Reports / Site Requests:** Open an **Issue** with your browser version, extension version, target site domain, and symptom.
- **Support & Licensing:** `support@onetapsave.com` · https://onetapsave.com/support
