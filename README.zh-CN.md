# 一键存（OneTap Save）

**支持 Chrome、Microsoft Edge（桌面端 & Android 手机端）与 Firefox（140+ 桌面端 & Android 手机端）的本地优先网页视频、双语字幕、多图 ZIP 与截图标注扩展（`v1.0.20`）——免伴侣程序、免注册账号，并附带 16 款支持 40 种语言的免费零上传本地网页工具。**

[中文官网](https://onetapsave.com/zh/) · [English README](README.md) · [16 款免费本地工具箱](https://onetapsave.com/zh/tools/) · [2026 插件对比](https://onetapsave.com/zh/blog/web-video-image-extensions-compare-2026) · [Edge 插件推荐](https://onetapsave.com/zh/blog/best-edge-video-downloader-extensions-2026)

---

## 官方商店安装

- **Microsoft Edge 加载项商店（桌面端 & Edge Android，国内可直连自动更新）**：https://microsoftedge.microsoft.com/addons/detail/ipjpigidjabpmnahjnfokakadmplinjd
- **Chrome 应用商店**：https://chromewebstore.google.com/detail/hknnkacdjiegggmfcmdhhfkblfejmnbc
- **Firefox 附加组件（需 Firefox 140+，支持桌面端 & Android）**：https://addons.mozilla.org/firefox/addon/%E4%B8%80%E9%94%AE%E5%AD%98/
- **16 款零上传免费本地网页工具（40 种语言）**：https://onetapsave.com/zh/tools/
- **开源纯 JS MP4 软字幕封装库**：https://github.com/onetapsave/mp4-tx3g-muxer

---

## v1.0.20 重点更新

- **手机端 Edge（Android）与 Firefox Android 完整适配**：移动端自适应全宽弹窗与触屏截图标注、桌面专属扩展 API 安全降级、支持触屏点按的可选悬浮保存按钮（默认关闭），并深度适配 `m.bilibili.com`、`m.douyin.com` / `iesdouyin.com`、`m.tiktok.com`、`m.weibo.cn`、`m.xiaohongshu.com` 五大移动站，**零新增浏览器权限**。
- **HLS 首尾裁剪 & 纯 JS 零转码 MP4 `tx3g` 软字幕**：合并 M3U8 前可直接截取起止片段；支持多语种双语字幕合并（SRT/VTT/ASS/TTML）与免 FFmpeg 无损写入 MP4 软字幕轨（`19.77 MB` 720p MP4 仅耗时约 `7.6 ms`，画面音频零重编码）。
- **效率与云备份升级**：新增多标签页批量收集、本机灵感画板（自定义分组 + 9 色 HSV 颜色筛选）、截图套壳美化 + 魔法消除，以及 **WebDAV**（Nextcloud / 坚果云 / Alist / 群晖）与 **Cloudflare R2 / Amazon S3** 自动同步。
- **全站 40 种语言覆盖**：扩展界面、官网及全部 **16 款免费纯本地网页工具**（共 `835` 个索引页面）原生支持 40 种语言。

---

## 核心能力

- **网页视频与流媒体本地合并**：支持 MP4 与标准 HLS（`.m3u8`）/ DASH 流（H.264 / HEVC / AV1 + 多语种音轨），下载前可选清晰度、裁剪 HLS 片段并在本机断点续传合并。
- **全平台与移动站适配**：支持小红书图文/实况多图打包 ZIP 与视频、B 站音视频与字幕合并、抖音/快手公开视频、微博高清原图/Live Photo/视频、TikTok / Instagram / Pinterest / X / Vimeo / 公众号 / 淘宝 / 京东 / 站酷等 43+ 桌面与移动站。
- **截图、美化、离线网页与 Markdown**：支持可视区域、选区、整页长截图、箭头/序号/马赛克标注、套壳美化相框、魔法消除、单文件离线 HTML、纯净 Markdown 导出与原画质视频取帧。
- **隐私与本地优先**：直接在当前浏览器会话中从源站下载，文件不经过一键存服务器，无需注册账号。可选云盘凭据仅保存在本机。详见 [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md)。
- **免费额度与专业版**：普通 MP4 视频、单张图片、网页截图、视频取帧、单文件 HTML 与页面附件**不限次免费**（含单标签页收集与 3 个默认灵感画板）；高级任务（HLS/DASH 合并与裁剪、MP4 软字幕、多图 ZIP、音轨提取与录制）每天免费 3 次。专业版解锁不限次高级下载、6 并发、去截图署名栏、多标签页批量收集、自定义颜色画板与云盘/WebDAV/S3/R2 自动同步。

---

## 明确边界与合规说明

- 不绕过 DRM 加密、付费墙或私密登录；不支持直播流抓取。
- Chrome 应用商店版本遵循商店政策不支持 YouTube。
- 请仅保存你本人拥有或已获授权使用的内容。

---

## 常用中文教程与免费工具

- [16 款免费纯本地浏览器工具箱（0 KB 上传）](https://onetapsave.com/zh/tools/)
- [2026 零上传纯本地网页工具推荐](https://onetapsave.com/zh/blog/best-free-local-browser-tools-no-upload-2026)
- [怎么把网页里的视频保存到电脑（2026）](https://onetapsave.com/zh/guides/save-web-video)
- [小红书视频和图片怎么保存到电脑](https://onetapsave.com/zh/guides/save-xiaohongshu)
- [怎么把 B 站视频保存到电脑](https://onetapsave.com/zh/guides/save-bilibili)
- [抖音视频怎么保存到电脑](https://onetapsave.com/zh/guides/save-douyin)
- [M3U8 视频怎么保存成 MP4](https://onetapsave.com/zh/guides/m3u8-to-mp4)
- [网页视频和图片保存插件怎么选？5 款插件对比](https://onetapsave.com/zh/blog/web-video-image-extensions-compare-2026)

问题反馈可直接提 Issue 或发邮件至 `support@onetapsave.com`。
