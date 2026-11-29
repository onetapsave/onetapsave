# OneTap Save (一键存)

**Local-first video (MP4, HLS/M3U8, DASH), bilingual subtitle (`tx3g`), multi-image ZIP & screenshot extension (`v1.0.20`) for Google Chrome, Microsoft Edge (Desktop & Android), and Firefox (140+ Desktop & Android) — plus 16 free zero-upload browser tools in 40 languages.**

[Official Website](https://onetapsave.com/) · [简体中文说明](README.zh-CN.md) · [16 Free Local Tools](https://onetapsave.com/tools/) · [2026 Extension Comparison](https://onetapsave.com/blog/best-video-downloader-extensions-2026) · [Edge Comparison](https://onetapsave.com/blog/best-edge-video-downloader-extensions-2026) · [Supported Sites (43+)](https://onetapsave.com/supported-sites)

---

## Install (Free, No Account Required)

- **Microsoft Edge Add-ons (Desktop & Edge Android):** https://microsoftedge.microsoft.com/addons/detail/ipjpigidjabpmnahjnfokakadmplinjd
- **Chrome Web Store:** https://chromewebstore.google.com/detail/hknnkacdjiegggmfcmdhhfkblfejmnbc
- **Firefox Add-ons (Firefox 140+ Desktop & Android):** https://addons.mozilla.org/firefox/addon/%E4%B8%80%E9%94%AE%E5%AD%98/
- **16 Free Browser-Only Local Tools (0 KB Uploaded, 40 Languages):** https://onetapsave.com/tools/
- **Open-Source Pure-JS MP4 Soft-Subtitle Engine:** https://github.com/onetapsave/mp4-tx3g-muxer

---

## What's New in v1.0.20

- **Mobile Edge (Android) & Firefox Android adaptation:** Responsive full-viewport popup & touch-friendly screenshot editor, safe fallbacks for desktop-only APIs, opt-in touch floating quick-save pill (off by default), and dedicated mobile-site DOM/API extraction for `m.bilibili.com`, `m.douyin.com` / `iesdouyin.com`, `m.tiktok.com`, `m.weibo.cn`, and `m.xiaohongshu.com` — with **zero new browser permissions**.
- **HLS clip trimming & zero-reencode MP4 `tx3g` soft-subtitles:** Trim HLS/M3U8 start/end time before merging, merge bilingual subtitles (SRT/VTT/ASS/TTML), and embed standard ISO BMFF `tx3g` soft-subtitles directly into MP4 locally without FFmpeg (`~7.6 ms` on a `19.77 MB` 720p MP4, `0` re-encoding).
- **Creative workflow upgrades:** Multi-Tab Batch Collector, Local Library with custom boards & 9-color HSV filtering, Screenshot Beautifier frames + Magic Eraser, and **WebDAV** (Nextcloud / Jianguoyun / Alist / Synology) + **Cloudflare R2 / S3** cloud backup.
- **40 languages everywhere:** Extension UI, website, and all **16 free zero-upload local browser tools** (`835` indexed URLs) localized across 40 languages including RTL (`ar`, `fa`).

---

## What OneTap Save Does

OneTap Save detects the video, audio, subtitles, and images that the web page you are viewing has already loaded and saves them locally in one click — **with no separate desktop companion app (`0 MB` external binary) and no account required**.

| Feature | Details |
|---|---|
| **Video, HLS/M3U8 & DASH Local Merge** | Detects MP4, segmented HLS (`.m3u8`), and DASH streams (H.264 / HEVC / AV1 + multi-track DASH audio), preserves quality choices, supports HLS start/end clip trimming, and merges segments locally in a resumable browser queue. |
| **Subtitles & MP4 `tx3g` Soft-Subs** | Captures HLS/DASH/webpage subtitles (SRT/VTT/ASS/TTML), merges bilingual dual-language tracks, and embeds pure-JS ISO BMFF `tx3g` soft-subtitles into MP4 without re-encoding ([`mp4-tx3g-muxer`](https://github.com/onetapsave/mp4-tx3g-muxer)). |
| **Desktop & Android Mobile Browsers** | Works on Chrome, Microsoft Edge (Desktop & Android), and Firefox 140+ (Desktop & Android), including mobile-site adapters for `m.bilibili.com`, `m.douyin.com`/`iesdouyin.com`, `m.tiktok.com`, `m.weibo.cn`, and `m.xiaohongshu.com`. |
| **Multi-Image ZIP, Multi-Tab & Local Library** | Packages ordered image galleries into ZIP (with optional WebP/AVIF → JPG/PNG conversion), collects across multiple open tabs, and organizes saves locally with custom boards and 9-color HSV filtering. |
| **Screenshots, Beautifier, HTML & Markdown** | Captures visible area, selected region, or full-page screenshots with annotation, mosaic blur, Beautifier frames, Magic Eraser, single-file offline HTML archiving, clean Markdown export, and native-resolution video frames. |
| **Optional Cloud Backup (Pro)** | Upload directly to your own Google Drive, Dropbox, Microsoft OneDrive, Baidu Netdisk, WebDAV (Nextcloud / Jianguoyun / Alist / Synology), or Amazon S3 / Cloudflare R2 (credentials stay on your device). |
| **Privacy-First Local Execution** | Files download directly from the original site inside your browser session and never pass through OneTap Save servers. See [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md). |

---

## Free Plan vs. Pro

- **Free ($0, no sign-up):** Unlimited standard MP4 videos, individual images, screenshots, video frames, single-HTML webpage archives, text excerpts, page attachments, direct MP4 audio extraction, 1-tab batch collection, and 3 default local library boards — plus **3 advanced downloads per day** shared across HLS/DASH merging, HLS clip trimming, MP4 `tx3g` soft-sub muxing, image ZIP archives, HLS/DASH audio extraction, and recording fallback.
- **Pro (optional):** Unlimited advanced downloads, up to 6 concurrent downloads, clean screenshots without signature bar (including Beautifier & Magic Eraser), multi-tab batch collection (2+ tabs), custom library boards & 9-color HSV filter, and automatic cloud backup (including WebDAV & S3/R2). Plans: 7-day pass ($3.99 one-time), Annual ($19/year), Lifetime ($39 one-time). Full details: https://onetapsave.com/pricing

---

## Honest Limits & Compliance

- Does **not** decrypt DRM (Widevine, FairPlay, PlayReady) or bypass paywalls, logins, or private access controls.
- Live broadcasts are not supported.
- The **Chrome Web Store** edition does not support YouTube downloads per store policy ([why](https://onetapsave.com/guides/why-chrome-extensions-cant-download-youtube)).
- Please save only content you own or have permission to keep, and respect each source website's terms of service.

---

## Guides, Comparisons & Free Local Tools

- [All 16 Free Local Browser Tools Hub (40 Languages, 0 KB Uploaded)](https://onetapsave.com/tools/)
- [Best Free Local Browser Tools Without Uploading Files (2026)](https://onetapsave.com/blog/best-free-local-browser-tools-no-upload-2026)
- [6 Best Video Downloader Extensions for Chrome, Edge & Firefox (2026)](https://onetapsave.com/blog/best-video-downloader-extensions-2026)
- [OneTap Save vs Video DownloadHelper (No CoApp)](https://onetapsave.com/blog/onetap-save-vs-video-downloadhelper-2026)
- [Best Video Downloader Extensions for Microsoft Edge (2026)](https://onetapsave.com/blog/best-edge-video-downloader-extensions-2026)
- [HLS & M3U8 Video Downloader — Local Merge vs. Online Sites](https://onetapsave.com/features/hls-m3u8-downloader)
- [How to Save a Video from Any Website (2026)](https://onetapsave.com/guides/save-video-from-any-website)
- [Supported Formats & Boundaries](SUPPORTED_FORMATS.md)

---

## Feedback & Bug Reports

This repository hosts public documentation, format support references, and issue tracking for OneTap Save.

- Found a standard MP4, HLS/M3U8, or mobile page that failed to detect or merge? Open an **Issue** with your browser name/version, extension version, media type, and symptom.
- Support & licensing inquiries: `support@onetapsave.com` · https://onetapsave.com/support
