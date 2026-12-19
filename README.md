# QuizLive! — 仿 Kahoot 即時問答網站

免費架構：Cloudflare Pages（靜態網站）+ Firebase Realtime Database（即時同步）。

## 玩法

1. 主持人建立測驗，產生 6 位數 PIN，前往大廳。
2. 玩家在其他裝置輸入 PIN + 暱稱加入同一房間。
3. 主持人開始遊戲，倒數搶答，答對越快分數越高，連對有連擊加分。
4. 每題公布答案與排行榜，最後顯示頒獎台。

內建 3 組範例題庫：一般常識、台灣地理、科學小博士，也可在建立頁面自訂題目。

## 網站

正式網站：https://quizlive-tw.pages.dev/

## Firebase

已接上 Firebase 專案 `kahoot-clone-v1`，Realtime Database 位置 asia-southeast1，已套用限制規則（房間 24 小時內免登入加入、個人資料僅本人可讀寫）。
資料結構：`rooms/{PIN}/quiz`、`rooms/{PIN}/status`、`rooms/{PIN}/players`、`rooms/{PIN}/answers`。

## 檔案

- `index.html`：整個網站，單一檔案，部署在 Cloudflare Pages。
