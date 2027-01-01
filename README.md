# bd2-pack-cp

《棕色塵埃 2》（BrownDust 2）官方禮包 CP 值互動試算表。

- **線上網址**：https://lyontw.github.io/bd2-pack-cp/
- **純靜態零建置**：無後端、無外部套件、免爬蟲；本機直接雙擊 `index.html` 或透過 GitHub Pages 皆可使用，支援右上角下拉選單切換歷史期數（可用 `?v=YYYYMMDD` 指定）。

## 換算與評級規則

- **免費鑽**：固定按 `200 鑽 = 1 抽` 換算。
- **付費鑽**：可即時切換 `90 鑽/抽`（日抽標準，預設）或 `200 鑽/抽`。
- **普池票（篩選專用抽抽樂券）**：可即時切換 `1`（新玩家）／`0.4`（中間玩家，預設）／`0`（老玩家）。
- **限定自選券**：可即時切換折算 `33 抽`（預設）或 `0`（不計入）。
- **名稱配色**：紅字粗體為推薦買（`≤ 15.5 元/抽`），黑字粗體為可以買（`≤ 20.0 元/抽`），橘底為當期新增禮包。

## 如何新增一期公告

1. 依 `data/20261231.js` 的格式新增 `data/YYYYMMDD.js`（可直接把官方公告網址貼給 AI Agent 協助整理）。
2. 在 `index.html` 的資料載入區補上一行：
   ```html
   <script src="data/YYYYMMDD.js"></script>
   ```
3. 提交並推送到 GitHub：
   ```powershell
   git add .
   git commit -m "Add YYYYMMDD packs"
   git push
   ```
   GitHub Pages 約 1 分鐘內自動更新，最新一期會依 `id` 降冪自動排在最前面並預設顯示。

## 資料檔欄位（`data/YYYYMMDD.js`）

```js
window.BD2_RELEASES = window.BD2_RELEASES || [];
window.BD2_RELEASES.push({
  "id": "YYYYMMDD",
  "meta": {
    "title": "期數標題",
    "source_url": "官方公告網址",
    "published_at": "YYYY-MM-DD"
  },
  "groups": [
    {
      "label": "截止標籤",
      "items": [
        {
          "name": "禮包名稱",
          "limit": "僅限1次",
          "twd": 125,
          "free_gems": 0,
          "tickets": 26,
          "selective_tickets": 0,
          "paid_gems": 0,
          "bonus_selector_draws": 0,
          "gold": "",
          "rice": 0,
          "other": "",
          "is_new": true
        },
        { "note": "全寬說明列（選用）" }
      ]
    }
  ],
  "paid_gem_shop": null,   // 選用：付費鑽石特別商店
  "limited_banner": null   // 選用：限定服裝抽抽樂清單
});
```
