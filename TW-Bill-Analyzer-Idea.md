# 台灣帳單分析工具構想（TW Bill Analyzer）

> 建立時間：2026-03-05  
> 狀態：Idea / Incubation（先收斂需求，後續進 MVP）

## 1) 為什麼要做

目前台灣使用者在整理帳單時，常見痛點：

- 帳單來源分散：信用卡 PDF、銀行對帳單 PDF、電子帳單通知、發票平台
- 資料格式混亂：不同銀行欄位名稱、版型、日期格式都不同
- 手動整理成本高：需要人工抄到 Excel / Notion，容易漏與錯
- 難做長期分析：月度支出趨勢、類別占比、異常支出不易追蹤

本工具目標：

1. 從 PDF 自動抓出「指定欄位」
2. 正規化後存進資料庫
3. 用單頁 UI 做可視化與查詢

---

## 2) 產品目標（第一階段）

### 核心目標

- 使用者上傳帳單 PDF 後，可在 1 分鐘內得到可讀交易清單
- 支援至少 2-3 種常見台灣帳單格式（先從樣本最多的卡別/銀行開始）
- 提供「可修正」機制（抽錯可手動改）並保存修正結果

### 非目標（第一階段先不做）

- 不做自動登入網銀抓單（避免法規與資安風險）
- 不做複雜報稅功能
- 不做多租戶 SaaS 計費

---

## 3) 使用者故事（User Stories）

1. 我可以上傳一份信用卡 PDF，系統自動抽出交易明細（日期、店家、金額、幣別）
2. 我可以看到抽取信心分數，低信心欄位會被標記
3. 我可以手動修正錯誤欄位，修正會回寫資料庫
4. 我可以在儀表板看：
   - 本月總支出
   - 各分類支出占比
   - 每日/每週支出趨勢
5. 我可以依時間區間、分類、商家關鍵字做篩選

---

## 4) 資料欄位定義（初版）

### 文件層（BillDocument）

- `id`
- `source_type`（credit_card / bank_statement / utility / other）
- `issuer`（例如：國泰、玉山、台新）
- `account_last4`
- `period_start`, `period_end`
- `statement_date`
- `currency`
- `file_name`
- `file_sha256`
- `parse_status`（pending/success/partial/failed）
- `created_at`

### 交易層（BillTransaction）

- `id`
- `document_id`（FK）
- `txn_date`
- `post_date`（可空）
- `merchant_raw`
- `merchant_normalized`
- `amount`
- `currency`
- `is_credit`（退款/入帳）
- `category`（餐飲/交通/訂閱/購物/其他）
- `payment_channel`（card/bank_transfer/cash_like）
- `confidence_score`
- `raw_line`
- `created_at`

### 修正層（FieldCorrections，可選）

- `id`
- `transaction_id`
- `field_name`
- `old_value`
- `new_value`
- `corrected_by`
- `corrected_at`

---

## 5) 技術架構建議（MVP）

### Backend

- Python + FastAPI
- Parser 模組化：每家銀行/卡組一個 parser
- PDF 文字抽取：`pdfplumber`（文字型 PDF）
- OCR：`pytesseract` + `opencv`（掃描型 PDF）

### Database

- SQLite 起步（快速開發）
- schema 穩定後可升 PostgreSQL

### Frontend（單頁）

- React + Vite（或先用 server-rendered + Chart.js）
- 主要頁面：
  1. Upload
  2. Transactions Table
  3. Dashboard（趨勢 + 分類圓餅）

### 任務流程

1. 上傳 PDF
2. 預處理（文字抽取 / OCR）
3. parser 判斷格式並抽欄位
4. 寫入 DB
5. UI 顯示並允許修正

---

## 6) 抽取策略（Parsing Strategy）

### A. 規則優先（MVP 推薦）

- 根據版面關鍵詞判定模板（例如「本期應繳總額」、「交易明細」）
- 以 regex + 欄位對齊規則抽取
- 優點：可控、可除錯、成本低
- 缺點：新模板要加規則

### B. LLM 輔助（第二階段）

- 只用在低信心或新模板 fallback
- 把表格區塊切片後交由 LLM 做結構化抽取
- 設定輸出 JSON schema + 驗證器

---

## 7) 資料品質與防呆

- 重複檔案檢查：`file_sha256` 去重
- 日期/金額格式驗證
- 金額平衡檢查（可選）：明細合計 vs 帳單總額
- 低信心標記：`confidence_score < threshold`
- 不可解析行保留 `raw_line`，供人工回補

---

## 8) 單頁 UI 需求（v1）

### 區塊 1：摘要卡
- 本期總支出
- 交易筆數
- 最大筆支出
- 未分類筆數

### 區塊 2：圖表
- 每日支出趨勢（line chart）
- 類別占比（pie/donut）

### 區塊 3：交易表
- 欄位：日期、店家、分類、金額、信心分數
- 支援排序、搜尋、篩選
- inline edit（分類、店家名稱）

---

## 9) 資安與隱私

- PDF 原檔預設本機保存，不外傳第三方
- DB 至少加檔案權限保護
- 若上雲：加密 at rest + in transit
- 操作日誌需避免記錄完整卡號/個資

---

## 10) 里程碑規劃

### Milestone 1（1-2 週）
- 專案骨架（FastAPI + SQLite + React）
- 上傳 PDF + 基本抽取 + 入庫
- 單頁交易列表

### Milestone 2（第 3 週）
- 儀表板圖表
- 手動修正與保存
- 重複檔案與錯誤處理

### Milestone 3（第 4 週）
- 第二、第三種帳單模板支援
- parser 測試樣本集
- 匯出 CSV

---

## 11) 已知風險

1. 帳單模板差異大，規則維護成本上升
2. 掃描品質差會導致 OCR 錯字
3. 類別自動化容易誤判（需人工修正回饋）
4. 若引入 LLM，成本與隱私控管要先設計

---

## 12) 待釐清問題（下次討論）

1. 第一批要支援哪些銀行/卡別？
2. 類別 taxonomy 要幾層？（大類/小類）
3. 需不需要多人使用（帳號權限）？
4. 部署型態：本機優先還是雲端？
5. 是否要做 API 給其他系統串接？

---

## 13) 下一步建議

- 先收集 5-10 份真實（可脫敏）PDF 樣本
- 先做「一種模板打穿」
- 建立 parser 測試集，確保每次改版不回歸
- UI 先求可用，再逐步美化

---

## 附註

這份文件是產品構想與 MVP 規格草稿，後續可拆成：
- `PRD`（需求文件）
- `ARCH`（技術設計）
- `TASKS`（開發待辦）
