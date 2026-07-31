# Architect Companion 5.0

## 核心更新
- 每天第一次開啟時建立並鎖定當日計畫。
- 修改課程進度不再重新生成今天的任務，只影響明天之後。
- 今日完成課程只會計入進度一次，取消完成時才會扣回。
- 每日任務使用固定 ID，重新整理頁面後仍保持一致。
- 自動從 4.2 的 `architecture-study-v2` 資料搬移課程、畢設與日誌資料。
- 未來三天為預覽；到當天第一次開啟時才正式鎖定。
- 日誌頁新增最近七天的自動任務紀錄。
- 新增「重新安排今天」，僅在使用者明確確認後重建當日計畫。

## 部署
把以下五個檔案覆蓋到 GitHub repository 根目錄：
- index.html
- manifest.webmanifest
- service-worker.js
- icon.svg
- README.md

部署後開啟：
https://rumell1026-ui.github.io/architecture-study-app/?v=5.0

看到「正式版 5.0」即表示更新成功。原有 4.2 資料會在首次開啟時自動搬移。
