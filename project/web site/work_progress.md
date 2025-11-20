# 工作進度紀錄 (Work Progress)

---

## 當前階段
- **討論暫停 (Discussion Paused)**

---

## 可用資產清單

### 範本 (Templates)
- `header`
- `news-item`
- `ticker`
- `footer` (Implicitly discussed)
- `feature-card` (Implicitly discussed)
- `standard-page-layout` (待定義)

### 配色 (Color Schemes)
- `corporate-blue`
- `dark-mode`

### 特效 (Effects)
- `fade-in-on-scroll`
- `wave-animation` (for SVGs)

### SVG
- 可透過「先標記，後動畫」的策略製作局部動畫。

### JavaScript 範本 (JS Templates)
- (待建立 `js_templates.md` 後填充)

### 簡寫語法規則 (Shorthand Syntax Rules)
- (待建立 `shorthand_syntax.md` 後填充)

---

## 關鍵決策摘要
1.  **Figma 優先**: 相比直接用多模態模型讀取圖片，優先採用連接 Figma 等結構化工具的策略，以確保高保真度。
2.  **資產分離**: 結構(HTML)、樣式(CSS)、特效(JS/CSS)應作為獨立資產庫進行管理。
3.  **組裝而非創作**: 後續階段的核心是「組裝」已定義的資產，而非從零開始。
4.  **流程狀態管理**: 引入 `work_progress.md` 作為 LLM 的短期記憶和工作日誌。
5.  **標準佈局與主動詢問**: 建立 `standard-page-layout` 並在指令遺漏時主動詢問。
6.  **動態配色提取**: 可透過分析參考網站截圖（純視覺分析）來提取配色。
7.  **影片定義特效**: 可透過分析優化後的動畫影片來重現特效。
8.  **防止提示詞汙染**: 顏色提取應使用視覺分析而非原始碼。
9.  **影片輸入最佳化**: 縮短時長、降低幀率和解析度。
10. **處理細微效果**: 細微效果（透明度、羽化）可透過後續文字指令調整。
11. **滾動觸發動畫**: 採用「觸發與效果分離」策略（影片示範效果，文字描述觸發）。
12. **JS 範本庫**: 建立 `js_templates.md` 節省 Token 並提高一致性。
13. **混合式 Prompt**: 簡寫語法用於重複內容，自然語言用於宏觀佈局。
14. **互動式佔位符**: 遇到缺失資訊時主動詢問。
15. **最終目標：可配置網站與主題編輯器**: 產出包含 `theme-editor.html`，支援 CSS 變數調整和無後端圖片上傳。

---

## 下一步目標
- **等待下次會話**：討論 `README.md` 中列出的「待討論議題」，包括階段五、響應式設計、專案匯出與錯誤處理。