# Frequently Asked Questions — OneTap Save (一键存)

Concise, verifiable answers to the most common questions about **OneTap Save (`v1.0.20`)**, its privacy model, browser/Android support, formats, pricing, and boundaries.

---

## 1. Does OneTap Save upload my videos, images, or browsing URLs to a server?
**No.** OneTap Save is **100% local-first**. Media detection, HLS (`.m3u8`) and DASH audio+video merging, MP4 `tx3g` soft-subtitle muxing, multi-image ZIP packaging, screenshot annotation, and all **16 free web tools** (`https://onetapsave.com/tools/`) execute directly inside your browser. Your files never pass through OneTap Save servers. See [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md).

## 2. Do I need to install a desktop Companion App or FFmpeg?
**No (`0 MB` external binary required).** Unlike legacy downloaders that ask you to install a separate native desktop Companion App (CoApp) or configure FFmpeg locally, OneTap Save merges HLS/M3U8 segments, DASH audio+video tracks, and MP4 `tx3g` soft-subtitles purely inside your browser.

## 3. Which browsers and mobile platforms are supported?
OneTap Save (`v1.0.20`) officially supports:
- **Google Chrome** (Windows, macOS, Linux, ChromeOS) — [Chrome Web Store](https://chromewebstore.google.com/detail/hknnkacdjiegggmfcmdhhfkblfejmnbc)
- **Microsoft Edge (Desktop & Edge Android)** — [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ipjpigidjabpmnahjnfokakadmplinjd)
- **Mozilla Firefox 140+ (Desktop & Firefox Android)** — [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/%E4%B8%80%E9%94%AE%E5%AD%98/)

Android Chrome does not support third-party extensions, so Android users should install OneTap Save in **Microsoft Edge for Android** or **Firefox for Android**.

## 4. Which mobile websites have dedicated deep extraction in v1.0.20?
In addition to 43+ desktop sites and universal MP4/HLS/DASH sniffing, `v1.0.20` includes dedicated mobile-site adapters for:
- `m.bilibili.com`
- `m.douyin.com` & `iesdouyin.com`
- `m.tiktok.com` (including mobile reflow payloads)
- `m.weibo.cn` (including original `/large/` images & Live Photos)
- `m.xiaohongshu.com`

## 5. Why do some downloaded 1080P/4K web videos have no sound, and how does OneTap Save fix it?
Modern video platforms deliver high-resolution videos via **MPEG-DASH** or split tracks (separate video and audio streams). Tools that only grab the video stream produce silent files. OneTap Save automatically detects paired video and audio tracks and merges them locally in your browser into a playable MP4 with audio.

## 6. How does OneTap Save handle subtitles and bilingual soft-subtitles?
OneTap Save extracts webpage, HLS, and DASH subtitles (`SRT`, `VTT`, `ASS`, `TTML`), supports merging two languages into a bilingual track, and can embed standard ISO BMFF **`tx3g` soft-subtitles** directly into MP4 files without re-encoding video or audio (powered by our open-source pure-JS library [`mp4-tx3g-muxer`](https://github.com/onetapsave/mp4-tx3g-muxer)).

## 7. Does OneTap Save work on DRM-protected platforms (Netflix, Disney+, paid DRM courses)?
**No.** OneTap Save **never** breaks, decrypts, or bypasses DRM (Widevine, FairPlay, PlayReady), paywalls, or private access controls. Live broadcasts are also not supported. See [SUPPORTED_FORMATS.md](SUPPORTED_FORMATS.md).

## 8. Why doesn't the Chrome Web Store edition download YouTube videos?
Chrome Web Store developer policies prohibit YouTube download functionality in Chrome extensions. Learn more: https://onetapsave.com/guides/why-chrome-extensions-cant-download-youtube.

## 9. Is OneTap Save free? Do I have to create an account?
**No account is required.**
- **Free plan ($0):** Unlimited standard MP4 downloads, single images, full-page/region screenshots, video frame capture, single-file HTML archiving, text excerpts, page attachments, direct MP4 audio extraction, 1-tab batch collection, and 3 default local library boards — plus **3 advanced downloads per day** shared across HLS/DASH local merge, HLS clip trimming, MP4 `tx3g` soft-sub muxing, multi-image ZIP archives, HLS/DASH audio extraction, and recording fallback.
- **Optional Pro:** Unlocks unlimited advanced downloads, up to 6 concurrent downloads, screenshot signature bar toggle (including Beautifier & Magic Eraser), multi-tab batch collection, custom library boards & 9-color HSV filter, and optional cloud backup (Google Drive, Dropbox, OneDrive, Baidu Netdisk, WebDAV, Amazon S3 / Cloudflare R2). Pricing: 7-day pass ($3.99 one-time), Annual ($19/year), Lifetime ($39 one-time) — https://onetapsave.com/pricing.

## 10. What are the 16 free browser-only tools on onetapsave.com?
Even without installing the extension, https://onetapsave.com/tools/ offers **16 completely free, zero-upload browser tools** localized in **40 languages**, including:
- **Video/Audio/Subtitles:** M3U8 Online Tester & Downloader, 4K Video Frame Extractor, Video to GIF, Extract Audio (WAV/M4A), Subtitle Converter & Bilingual Merge.
- **Images/Screenshots:** Photo Watermark Remover, Batch Anti-Theft Watermark, EXIF Viewer & Lossless GPS Stripper, Smart Batch Image Compressor, Batch WebP/AVIF/SVG Converter + ZIP, Long Image Stitcher & 9-Grid Cutter, Screenshot Annotator & Mosaic Blur, Screenshot Beautifier.
- **PDF/Docs:** Merge/Split/Rotate PDF, Images to PDF, HTML/Webpage to Clean Markdown.

## 11. Does OneTap Save add extra browser permissions for mobile support?
**No.** `v1.0.20` mobile adaptation uses **zero new browser permissions** (`permissions` and `host_permissions` remain minimal and identical to prior audited store releases).

## 12. Where can I report a bug or request site compatibility?
- Open an issue in this repository (`https://github.com/onetapsave/onetapsave/issues`) with your browser name/version, extension version, media type (MP4 / M3U8 / DASH / image), and symptom.
- Email support: `support@onetapsave.com` · https://onetapsave.com/support
