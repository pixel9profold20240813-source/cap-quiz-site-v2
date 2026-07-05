# 會考刷題網站 v2

## 本機開發
```
npm install
npm run dev
```

## 建置生產版本
```
npm install
npm run build
```
建置完成後，靜態檔案會輸出在 `dist/` 資料夾。

## 新增題庫
點右上角設定圖示「⚙」，貼上用「截圖工具」+「合併工具」產出的
`questions_merged.json` 完整內容即可新增題庫。

## 更新日誌

### v2.0.1
- 修正：自訂題庫原本使用 `window.storage`（僅Claude artifact環境可用），
  已改為 `localStorage`，修正正式部署後無法儲存自訂題庫的問題

### v2.0
- 國中會考刷題網站初版，內建115年自然科題庫（50題）
