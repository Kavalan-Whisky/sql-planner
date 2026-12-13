# SQL 查詢規劃器視覺化（sql-planner）

互動式教學網站：解析 SELECT 子集，用虛構資料表的統計資訊估計選擇率，比較 Seq Scan / Index Scan 與 Nested Loop / Hash / Merge Join 的成本，顯示邏輯計畫與實體計畫樹。單一 `index.html`、無外部相依、全部在本機運算。

## 功能
- 內建 4 張範例表（users / orders / products / order_items）與欄位統計（列數、頁數、n_distinct、min/max、null 比例）
- SELECT 子集解析器：WHERE（`= < > <= >= <> != LIKE IN IS NULL`，AND 連接）、多個 JOIN … ON、GROUP BY 與聚合、ORDER BY、LIMIT
- 選擇率估計明細（等值 `1/n_distinct`、範圍 min/max 內插、IN、LIKE 前綴、AND 獨立性假設）
- 成本模型選掃描方式與 Join 演算法，計畫節點列出考慮過的替代方案與成本
- 索引開關：即時看到計畫在 Index Scan / Seq Scan、Nested Loop / Hash Join 之間切換
- 7 個範例查詢（主鍵點查、高命中率、大小表 Join、三表 Join 等）

## 使用方式
直接用瀏覽器開啟 `index.html` 即可（或部署到 GitHub Pages）。

## 技術筆記
- 成本常數約略比照 PostgreSQL（seq page / cpu tuple 等），但為教學簡化：join 順序固定書寫順序（左深樹）、不考慮快取/平行/直方圖、Merge Join 未實作索引免排序最佳化
- `window.__app` 暴露 `parseSQL`、`selectivity`、`chooseScan`、`joinCosts`、`chooseJoin`、`planQuery` 等核心函數供測試

## 免責聲明
本網站僅供教育與學習用途，所有資料表、統計與成本皆為虛構教學範例，估計結果不保證與任何真實資料庫一致；正式調校請以目標資料庫的 EXPLAIN 為準。
