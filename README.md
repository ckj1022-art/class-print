# 班級點點印

老師的列印小幫手：通知單、成果照片、個人卡、文件排版、日常卡，點一點就排好，可以匯出 PDF、Word 或列印檔。

Design by Ray Chen／陳耿睿

## 功能

- **通知卡**：16 種親師通知單，點選內容、語氣、回條，也能每人不同、直書、LINE 文字版
- **成果卡**：活動照片自動排版、裁切
- **個人卡**：提醒卡、平時成績通知、獎狀，逐一新增或整批貼上
- **文件排版**：上傳 Word、PDF 或照片，重排題號階層、字級行距，塞進指定頁數
- **日常卡**：桌上名牌、姓名貼、座位表、點名表、打掃表，可加注音
- **班級設定**：學校、班級、導師、全班名單填一次，各卡自動帶入

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 主程式（單一檔案） |
| `frames/` | 姓名卡與獎狀的背景圖 |
| `.nojekyll` | 讓 GitHub Pages 直接提供檔案 |

## 放上 GitHub Pages

1. 在 GitHub 建立新的儲存庫（Repository），例如 `class-dot-print`，設為 Public。
2. 按「Add file → Upload files」，把這個資料夾裡的**所有檔案和 `frames` 資料夾**拖進去，按「Commit changes」。
3. 到「Settings → Pages」，Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等 1～2 分鐘，網址會是 `https://你的帳號.github.io/class-dot-print/`。

## 注意

- 資料（班級名單、填寫內容）只存在使用者自己的瀏覽器，不會上傳到任何地方；換電腦或清除瀏覽資料會不見。
- 匯出 PDF、Word 圖片頁、注音功能需要連網路，會從 cdnjs、jsdelivr 載入工具。
