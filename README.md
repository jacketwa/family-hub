# 家庭整合系統（網頁版）

這個儲存庫只放「網頁畫面」。資料、LINE、排程仍在 Google Apps Script。

| 檔案 | 用途 |
|---|---|
| index.html | 網頁本體（之後改版只要換這個檔） |
| config.js | Apps Script 部署網址（只設定一次） |
| sw.js、manifest.webmanifest、*.png | 讓手機把網頁存起來、加入主畫面像 App |

改版時：在 GitHub 打開 index.html → 編輯（鉛筆）→ 全選貼上新內容 → Commit。
手機下次打開會先顯示舊版、背景下載新版，再打開一次就是新版。
