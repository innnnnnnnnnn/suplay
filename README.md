# suplay

一個自己做的跨平台影音播放 App：電視頻道、熱門電影、電視影集、本地 NAS，四種來源一個介面搞定。

以 [Tauri 2](https://tauri.app/) + React 19 + TypeScript 打造，桌面與行動裝置共用同一套介面。

## 功能

### 📺 電視頻道（IPTV）
- 載入任意 M3U 播放清單網址（例如 [iptv-org](https://github.com/iptv-org/iptv) 的公開清單），或開啟本機檔案
- 依語言快速載入頻道清單
- 頻道搜尋、最愛頻道收藏
- HLS 串流播放（hls.js）

### 🎬 熱門電影 / 📺 電視影集
- TMDB 資料牆：海報、評分、簡介，Netflix 風格瀏覽介面
- 搜尋電影與影集
- WebTorrent 串流播放

### 💾 本地 NAS（桌面版）
- 瀏覽本地／區網 NAS 上的影音檔案直接播放（Tauri 桌面模式限定）

## 技術

| 項目 | 使用 |
|---|---|
| App 框架 | Tauri 2（Rust） |
| 前端 | React 19、TypeScript、Vite 7、Tailwind CSS 4 |
| 串流播放 | hls.js、WebTorrent |
| 播放清單解析 | iptv-playlist-parser |
| 影視資料 | TMDB API |
| 圖示 | lucide-react |

## 開發

需求：Node.js、pnpm，以及 [Tauri 的系統相依套件](https://tauri.app/start/prerequisites/)（Rust 等）。

```bash
pnpm install

# 桌面 App 開發模式
pnpm tauri dev

# 只跑前端（瀏覽器）
pnpm dev

# 打包
pnpm tauri build
```

## 說明

suplay 本身不提供任何影音內容；頻道清單與串流來源由使用者自行載入，請只使用你有權觀看的來源。
