# Architect Companion 4.2

## 本次修正
- 「進度」頁是唯一課程進度來源。
- 修改任何科目後，「今天」、未來三天與 126 堂總進度立即同步。
- 下一科依各科目前完成堂數自動平衡安排。
- 保留 4.1 的加、減與直接輸入功能。
- 保留既有日誌、畢設與打卡資料。

## 你的目前正確設定
更新後進入「進度」頁：
- 法規：輸入 1，按儲存。
- 物環：輸入 0，按儲存。
- 設計：輸入 1，按儲存。

完成後回到「今天」，課程安排會自動依最新進度重算。

## 部署
將以下檔案覆蓋上傳至 repository 根目錄：
- index.html
- manifest.webmanifest
- service-worker.js
- icon.svg
- README.md

部署後開啟：
https://rumell1026-ui.github.io/architecture-study-app/?v=4.2

看到「正式版 4.2」即表示更新成功。
