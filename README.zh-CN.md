# 一键存（OneTap Save）

**支持 Chrome、Microsoft Edge（桌面端 & Android 手机端）与 Firefox（140+ 桌面端 & Android 手机端）的本地优先网页视频、电商主图 SKU 打包、社媒主页批量工作台、评论导出 CSV、离线 Whisper 字幕与隐私打码长截图扩展（`v1.0.29`）——覆盖 165+ 站点、免伴侣程序、免注册账号，并附带 20 款免费零上传本地网页工具。**

[中文官网](https://onetapsave.com/zh/) · [官方文档站](https://one-tap-save.mintlify.site/) · [English README](README.md) · [插件横评对比](COMPARISON.md) · [常见问题 FAQ](FAQ.md) · [20 款免费本地工具箱](https://onetapsave.com/zh/tools/) · [165+ 支持站点](https://onetapsave.com/zh/supported-sites) · [Telegram 交流群](https://t.me/onetapsave)

---

## 官方商店安装

- **Chrome 应用商店**：https://chromewebstore.google.com/detail/hknnkacdjiegggmfcmdhhfkblfejmnbc
- **Microsoft Edge 加载项商店（桌面端 & Edge Android，国内可直连自动更新）**：https://microsoftedge.microsoft.com/addons/detail/ipjpigidjabpmnahjnfokakadmplinjd
- **Firefox 附加组件（需 Firefox 140+，支持桌面端 & Android）**：https://addons.mozilla.org/firefox/addon/%E4%B8%80%E9%94%AE%E5%AD%98/
- **20 款零上传免费本地网页工具（40+ 语言）**：https://onetapsave.com/zh/tools/
- **开源纯 JS MP4 软字幕封装库**：https://github.com/onetapsave/mp4-tx3g-muxer

---

## v1.0.29 重点更新（较 v1.0.20 全面跃升）

- **全球支持平台扩容至 165+（含 90+ 国内外电商）**：全面覆盖淘宝/天猫、1688、京东、拼多多、小红书、抖音、B站、微博、快手、亚马逊、Shopify、Shopee、Lazada、乐天 Rakuten、Mercari、ZOZOTOWN、BOOTH、Mercado Libre、Magazine Luiza、Ozon、Wildberries、Yandex Market、Avito、Miravia、PcComponentes、El Corte Inglés、Zara、Mango、Wallapop、Vinted、Carousell、Zalora、Myntra、HKTVmall、PChome 24h、Pinkoi、Digikala 及 Love Stories TV。
- **电商主图 / SKU 分目录打包 & WebP 批量转真 JPG**：自动按 `01_主图` / `02_SKU` / `03_详情图` 分类打包 ZIP 并生成 Excel 不乱码 UTF-8 BOM `SKU清单.csv`；支持批量将 WebP/AVIF 本地真转码为标准 JPG/PNG（保留 GIF 动图）、一键「仅看大图 (≥400px)」过滤杂图，以及网页图片右键「复制为标准 PNG」。
- **32 平台社媒/灵感主页批量工作台（Pro，免费可预览）**：一键扫描抖音、小红书、B站、微博、快手、花瓣、站酷、LOFTER、TikTok、X、Instagram、Pinterest、Pixiv、Behance、Dribbble、ArtStation、DeviantArt、Lemon8、Unsplash、Pexels、Reddit、VK 等主页与搜索页已加载列表，支持点击单条放大预览、切出独立大窗与本地打包 ZIP（附 `metadata.csv`）。
- **30 平台评论/评价一键导出 CSV + AI 痛点分析**：本地提取已加载的电商评价与社媒评论，一键导出 Excel UTF-8 CSV、Markdown 或 5 模块 AI 卖点/痛点分析 Prompt。
- **离线本地 Whisper 语音转字幕**：内置 WebGPU/JS 本地 Whisper（含 Tiny / Base / 中文高精度 Small 模型，支持主源与国内镜像自动切换），零上传导出 SRT 字幕、时间戳纯文本、AI 投喂包（`.md`）及保留时间轴的「AI 一键校对字幕」。
- **整页长截图「隐私盾牌」与 HLS 弱网抗暂停**：支持复杂内滚动容器长图与自动藏吸顶栏，内置「隐私盾牌」一键自动模糊邮箱、手机号、卡号、密钥与密码框；HLS 引擎升级 30s 可重置超时、6 次防缓存退避重试与 0.1 秒无损裁剪 / 仅存 M4A 音频。

---

## 免费版与专业版

- **免费版（免注册账号）**：普通 MP4 视频、单张图片、整页长截图、视频高清截帧、单文件 HTML、离线本地 Whisper 转写、每次前 20 条评论导出全部免费；M3U8/DASH 合并、组图 ZIP 打包、流媒体提音频与录制共用每天 3 次。
- **专业版（可选，无自动续费，最多 3 台电脑）**：解锁全部高级下载不限次、6 并发、32 平台主页批量工作台、不限条数评论导出、去截图署名栏及 Google Drive / OneDrive / Dropbox / 百度网盘 / WebDAV / S3 / R2 可选云同步。方案：**30 天体验卡（$6）** · **一年卡（$19）** · **永久授权（$39）**（体验卡升级可用优惠码 `UPGRADE6` 立减 $6）。详情：https://onetapsave.com/zh/pricing

---

## 明确边界与合规说明

- 不绕过 DRM 加密（Widevine / FairPlay / PlayReady）、付费墙或私密登录；不支持直播流抓取。
- Chrome 应用商店版本遵循商店政策限制 YouTube；Edge 与 Firefox 版本支持完整解析。
- 请仅保存你本人拥有或已获授权使用的内容。

---

## 2026 实测对比与免费工具

- [20 款免费纯本地浏览器工具箱（0 KB 上传）](https://onetapsave.com/zh/tools/)
- [2026 最佳 M3U8 / HLS 视频下载插件横向对比](https://onetapsave.com/zh/blog/best-m3u8-hls-downloader-extensions-2026)
- [2026 最佳电商主图/SKU 批量下载与 WebP 转 JPG 插件对比](https://onetapsave.com/zh/blog/best-web-image-downloader-webp-to-jpg-extensions-2026)
- [2026 最佳社媒与灵感主页批量下载工具对比（32 平台）](https://onetapsave.com/zh/blog/best-social-media-profile-bulk-downloader-extensions-2026)
- [2026 最佳电商评价与社媒评论导出 CSV + AI 痛点分析工具对比（30 平台）](https://onetapsave.com/zh/blog/best-comment-review-exporter-csv-ai-analysis-tools-2026)
- [2026 最佳免费离线视频转文字与字幕工具对比（本地 Whisper）](https://onetapsave.com/zh/blog/best-free-offline-video-to-text-whisper-tools-2026)
- [2026 最佳免费整页长截图 + 隐私自动打码扩展对比](https://onetapsave.com/zh/blog/best-full-page-screenshot-privacy-blur-extensions-2026)
- [2026 最佳网页视频单独提取音频（M4A / WAV）工具对比](https://onetapsave.com/zh/blog/best-extract-audio-from-web-video-m4a-mp3-extensions-2026)
- [OneTap Save vs. 主流扩展与工具对比表（COMPARISON.md）](COMPARISON.md) · [常见问题（FAQ.md）](FAQ.md)

问题反馈或站点适配需求欢迎加入 Telegram 群 https://t.me/onetapsave 、直接提 Issue 或发邮件至 `support@onetapsave.com`。
