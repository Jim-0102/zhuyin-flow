# 注音字流

字卡變成火車車廂，一列一列開過來，跟著大聲唸。給親子共學和學生練習注音符號的互動網頁，靈感來自[萌典字流](https://flow.moedict.tw/)。

**線上版：https://zhuyin-flow.pages.dev/**

## 功能

- **火車字卡**：1–2 條軌道，第 1 軌是新自強號、第 2 軌是太魯閣號造型，每列火車有車頭、4 節車廂字卡和車尾，整列一起流動
- **353 張卡**：37 個基本注音符號（聲母 21、介音 3、韻母 13）、21 個結合韻、275 張聲調拼讀卡（聲母＋韻母／結合韻＋聲調的常見音節）、01–20 數字卡
- **加入內容勾選**：聲母、結合韻、聲調拼讀卡、數字都可以個別開關，學生可以只練需要的範圍
- **點卡發音**：念注音用裝置內建中文語音（Web Speech API，zh-TW）；念字與念例句預設用台灣女聲（[魯肉飯 TTS](https://luroufan-tts.jakevin.uk/)，瀏覽器端合成，首次點卡下載約 3.33 MiB，失敗自動退回裝置語音），可在頁面上關閉
- **例句與朗讀勾選**：353 張卡各有一句例句；念注音／念字／念例句可個別開關
- **「還不熟」標記**：點星星標記，標記的卡會更常出現，也可切換複習模式專門練；標記和進度存在瀏覽器 localStorage
- **練習模式**：先只看注音自己唸，點卡才顯示例字並發音
- **紅綠燈與速度**：紅燈暫停、黃燈半速、綠燈播放，速度 1–5 級
- **預設練習連結**：老師調好設定後按「複製練習連結」，把連結傳給學生，打開就是預設好的練習範圍（參數見下表）
- **PWA**：可安裝到手機、平板、電腦主畫面，離線也能練習

## 預設練習連結參數

在網址後加上參數即可預設練習，頁面上調整設定時網址也會即時同步。

| 參數 | 值 | 說明 |
| --- | --- | --- |
| `lanes` | `1` / `2` | 軌道數 |
| `speed` | `1`–`5` | 速度級數 |
| `signal` | `red` / `yellow` / `green` | 紅綠燈（暫停／半速／播放） |
| `cat` | `all` / `initial` / `medial` / `final` / `combined` / `spelling` / `numbers` | 練習範圍（全部／聲母／介音／韻母／結合韻／拼讀／數字） |
| `initial` | `0` / `1` | 是否加入聲母 |
| `combined` | `0` / `1` | 是否加入結合韻 |
| `spelling` | `0` / `1` | 是否加入聲調拼讀卡 |
| `numbers` | `0` / `1` | 是否加入數字卡 |
| `practice` | `1` | 開啟練習模式 |
| `readZhuyin` | `0` / `1` | 是否念注音 |
| `readWord` | `0` / `1` | 是否念字 |
| `readSentence` | `0` / `1` | 是否念例句 |
| `twVoice` | `0` / `1` | 念字／例句是否用台灣女聲（魯肉飯 TTS） |

範例：只練結合韻、不練聲母、1 軌慢速練習模式

```
https://zhuyin-flow.pages.dev/?lanes=1&speed=1&cat=combined&initial=0&spelling=0&numbers=0&practice=1
```

## 在自己電腦上跑

純靜態網站，不需建置。在專案目錄執行任一靜態伺服器即可，例如：

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

（PWA 安裝與 service worker 需要 HTTPS 或 localhost。）

## 部署自己的版本

把整個目錄部署到任一靜態網站服務即可（Cloudflare Pages、GitHub Pages、Netlify 等），不需要任何建置指令。若部署在子路徑下，請把 `index.html`、`manifest.webmanifest`、`sw.js` 裡的絕對路徑（`/icons/...`、`/sw.js` 等）改為相對路徑。

## 授權

本專案以 [CC0 1.0 公眾領域貢獻宣告](https://creativecommons.org/publicdomain/zero/1.0/deed.zh_TW)釋出，詳見 [LICENSE](LICENSE)。你可以自由複製、修改、再散布，包含商業用途，不需標示出處。

說明：

- 字卡內容（注音、例字、例詞）為本專案自行整理，一併以 CC0 釋出
- 發音使用裝置內建語音合成與魯肉飯 TTS（[luroufan-tts](https://luroufan-tts.jakevin.uk/)，Apache-2.0 授權，感謝作者 jakevin_lo 開源），本專案不含音檔；魯肉飯模型於瀏覽器端載入合成，文字不上傳伺服器
- 字型透過 Google Fonts 載入 Noto Sans TC，未打包於本專案
- 「新自強號」「太魯閣號」為台灣鐵路列車名稱，火車造型為本專案自行繪製，未使用台鐵官方標誌；本專案非台鐵官方產品
- 靈感來自[萌典](https://www.moedict.tw/)與[萌典字流](https://flow.moedict.tw/)，感謝 g0v 社群的開放精神
