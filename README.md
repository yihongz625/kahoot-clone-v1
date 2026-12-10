# QuizLive! — 仿 Kahoot 即時問答網站

免費架構：GitHub Pages（靜態網站）+ Firebase Realtime Database（即時同步）。

## 試玩

1. 開啟網站，輸入 PIN `888888`，輸入暱稱，點「加入遊戲」。
2. 點「開始遊戲」，第一題就會出現，答對越快分數越高。
3. 也可以在主持人模式建立 / 編輯測驗、新增題目、設定秒數。

## 開啟 GitHub Pages

1. 到 repo 的 Settings → Pages。
2. Build and deployment → Source 選 Deploy from a branch。
3. Branch 選 `main`、資料夾選 `/ (root)`，Save。
4. 等幾分鐘，網址會是 `https://yihongz625.github.io/kahoot-clone-v1/`

## 接 Firebase（跨裝置即時連線）

目前範例版是本機試玩流程，要讓不同手機 / 電腦即時同步：

1. 到 Firebase Console 建立免費專案（Spark 方案）。
2. 建立 Realtime Database，規則先設為測試模式（正式使用再收緊）。
3. 在專案設定裡建立 Web App，複製 `firebaseConfig`。
4. 把 `firebaseConfig` 貼進 `index.html` 裡預留的 Firebase 設定位置，重新部署即可。

建議資料結構：`rooms/{pin}/players`、`rooms/{pin}/state`、`rooms/{pin}/answers`。

## 檔案

- `index.html`：整個網站，單一檔案，可直接在 GitHub Pages 上跑。
