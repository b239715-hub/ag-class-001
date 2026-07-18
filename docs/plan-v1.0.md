# AI 新聞報導輔助寫作助手實作計畫 (v1.0)

此專案旨在開發一個極致美觀、實用且響應迅速的單頁網頁應用程式 (SPA)，輔助用戶進行新聞報導的撰寫與編輯。透過左側的 AI 聊天視窗與右側的文章檢視視窗，用戶可與 AI 協作，從討論主題、挑選風格，到生成大綱與潤飾全文。

## 使用者審查與反饋 (User Review Required)

> [!IMPORTANT]
> 1. **Gemini API 金鑰安全**：金鑰將完全保存在瀏覽器的 `localStorage` 中，所有 API 請求直接由瀏覽器發送至 Google Gemini 官方端點，不經過任何第三方後端，確保隱私安全。
> 2. **AI 回應與文章同步機制**：我們將利用 Gemini 的 JSON Mode (`responseMimeType: "application/json"`)，使 AI 的每一次對話回應都能**同時**回傳「聊天文字訊息」與「結構化的文章狀態（大標題、副標題、段落列表）」。如此一來，文章視窗即可實時且無縫地隨對話更新。

---

## 系統設計與架構

### 1. 檔案結構 (單頁應用)
```
/ (工作區根目錄)
├── index.html          # 主頁面結構與 HTML5 語義化標籤
├── style.css           # 現代極簡社論風格 (Modern Minimalist Editorial) CSS (支援深/淺色)
├── app.js              # 應用程式邏輯、Gemini API 呼叫、狀態管理與事件綁定
└── docs/
    └── plan-v1.0.md    # 專案實作計畫書 (此文件)
```

### 2. 介面版面配置 (UI Layout)
介面將採用左右分欄的響應式佈局：
- **頂部工具列 (Header)**:
  - 應用程式標題與精緻的副標題。
  - **深/淺色模式切換** 按鈕（滑順的 CSS 轉場）。
  - **設定 (API Key & 選擇模型)** 按鈕（開啟 Modal 彈窗）。
- **左欄：AI Chat View (AI 對話區)**:
  - **歷史訊息列表**：呈現用戶與 AI 的對話，氣泡設計優雅，支援 Markdown 渲染（或基礎格式）。
  - **快速指令工具列**：
    - `💡 生成大綱` / `✍️ 產生全文` / `🎯 調整語氣` / `🔍 潤飾檢查`。
  - **對話輸入框**：自動增高的多行輸入框 (Textarea) 搭配發送按鈕。
- **右欄：Article View (文章檢視與編輯區)**:
  - **頂部操作列**：顯示字數統計、一鍵複製 (Markdown/純文字)、匯出為 `.md` 檔案按鈕。
  - **可編輯大標題**：點擊可直接編輯 (Inline editing, `contenteditable`)，側邊附有 AI 優化按鈕。
  - **可編輯副標題**：點擊可直接編輯，側邊附有 AI 優化按鈕。
  - **可編輯段落列表**：每個段落為獨立的可編輯區塊，側邊提供：
    - AI 段落優化選項（擴寫、縮寫、重寫）。
    - 結構調整功能（上移、下移、刪除、新增段落）。

### 3. Gemini API 串接與 JSON 綱要 (Schema)
為了確保 AI 的回應能同時更新對話與文章，我們會發送 System Instruction，並設定 API 的輸出格式為 JSON。

**請求綱要 (JSON Schema)**:
```json
{
  "type": "OBJECT",
  "properties": {
    "chatResponse": {
      "type": "STRING",
      "description": "AI 給用戶的對話回覆訊息，以親切、專業的新聞導師口吻進行對話。"
    },
    "articleUpdated": {
      "type": "BOOLEAN",
      "description": "本次對話是否有更新或產生文章內容（標題、副標題、大綱或內文）。"
    },
    "article": {
      "type": "OBJECT",
      "properties": {
        "title": { "type": "STRING", "description": "新聞報導的大標題" },
        "subtitle": { "type": "STRING", "description": "新聞報導的副標題或導言" },
        "paragraphs": {
          "type": "ARRAY",
          "items": { "type": "STRING" },
          "description": "新聞報導的段落陣列"
        }
      }
    }
  },
  "required": ["chatResponse", "articleUpdated"]
}
```

---

## 實作內容與變更

### [Component: Frontend Web App]

#### [NEW] [index.html](file:///c:/Users/b2397/Desktop/Gemini服務整合與AI代理人開發/index.html)
- 建立主 HTML5 結構，引入 Google Fonts (Inter、Noto Serif TC)。
- 設計對話欄與預覽欄雙欄版面。
- 整合 Model 選擇面板（預設推薦 `gemini-3.5-flash`、`gemini-3.5-pro`，並提供動態模型獲取清單）。

#### [NEW] [style.css](file:///c:/Users/b2397/Desktop/Gemini服務整合與AI代理人開發/style.css)
- 定義淺色與深色模式配色系統，支援溫和的紙張米白背景與優雅的微動畫。
- 文章檢視採用專業新聞排版，側邊按鈕僅在 Hover 時浮現，保持極簡清爽。

#### [NEW] [app.js](file:///c:/Users/b2397/Desktop/Gemini服務整合與AI代理人開發/app.js)
- 管理對話歷史、金鑰設定與文章結構。
- 整合 API 的 JSON Mode，並新增 **「動態可用模型拉取與遷移機制」**。
- 提供標題與各別段落的點擊即時編輯、AI 局部優化調整、拖拽/位置微調及 Markdown 匯出下載。

---

## 驗證與測試計畫

### 1. 手動測試項目
- **金鑰與動態模型**：點擊右上角設定按鈕，輸入 API 金鑰，確認保存後能自動動態拉取該金鑰支援的模型並填入選單。
- **對話與同步**：在對話框輸入主题要求，確認 AI 在回覆時同時更新右側大標題、副標題與多個段落。
- **快速指令**：點擊生成大綱、全文等，確認右側顯示正確。
- **文章編輯與局部優化**：
  - 雙向點擊修改文字，確認正常同步。
  - 點擊段落旁優化按鈕（如擴寫、縮寫），確認只有選中段落單獨更新。
- **主題切換與匯出**：切換深淺色模式，並測試一鍵複製（Markdown/純文字）與匯出 `.md` 檔案下載。

### 2. 本地測試環境
- 啟動本地 Python 開發伺服器。
- 瀏覽器網址：`http://localhost:8000`
