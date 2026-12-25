# eBirdRecentHotspot

![Project preview](docs/project-preview.webp)

[近期熱門鳥點](https://christorng.idv.tw/eBirdRecentHotspot/)：依台灣縣市、日期與鳥點整理 eBird 公開鳥單，支援手機及桌面、地圖與清單連結、縣市選擇及近期熱度排序。

- 使用 eBird 官方 API；每天更新最近四日，補登或修改可手動回抓。前端不接觸 API key。
- 可選 1–31 日範圍、以實際觀察時間篩選。官方日期端點每縣市最多 200 份，達上限提示可能截斷；缺日不視為零筆。
- 同地點、時間、鳥種數相同的同行紀錄合併顯示，但保留各清單與原始統計。私人鳥點不提供公開 hotspot 連結。

## 開發

Node.js 22+，無 npm 依賴：
```sh
npm test
npm run examples
python -m http.server 8000 --bind 127.0.0.1
```
開啟 http://localhost:8000/?data=examples。正式資料存於 `data` branch（索引、共用地點字典、逐日快照與摘要），程式在 main，GitHub Actions 發布 Pages。

自備 [eBird API key](https://ebird.org/api/keygen) 設為 `EBIRD_API_KEY`，執行 `npm run collect`、`npm run build`；可指定日期與天數：`node scripts/collect.mjs .local-data 2026-09-25 4`。勿提交金鑰。

[官方 API 文件](https://documenter.getpostman.com/view/664302/S1ENwy59) · [MIT License](LICENSE)。
