# GOSU BAR — Gemini Gem 業務助理

本 repo 提供 Google Gemini Gem 所需的所有設定與知識庫，讓業務人員在與客戶進行需求訪談時，能有系統地挖掘需求，並找到 GOSU BAR 對應的解決方案。

## Gem 的目的

- 協助業務人員知道「要問客戶哪些問題」
- 根據客戶回答，推薦 GOSU BAR 的對應功能
- 確保需求訪談不遺漏關鍵細節

## Repo 結構

```
gem/
  instructions.md       # Gem 的主要 System Prompt（貼入 Gemini 設定頁）
knowledge/
  platform-overview.md  # GOSU BAR 平台總覽
  features/             # 各功能模組說明
  question-guides/      # 分情境的問題清單（業務訪談用）
  use-cases/            # 常見客戶情境 → GOSU BAR 解法對應
```

## 如何設定 Gem

1. 前往 [Google Gemini](https://gemini.google.com/) → Gems → 建立 Gem
2. 將 `gem/instructions.md` 的內容貼入「Instructions」欄位
3. 上傳 `knowledge/` 下所有 `.md` 檔案作為知識庫
4. 儲存並測試

## 維護說明

- 新增功能時，更新 `knowledge/features/` 下對應的功能說明
- 新增常見客戶情境時，在 `knowledge/use-cases/` 新增對應檔案
- 調整訪談流程時，修改 `knowledge/question-guides/` 下對應的問題清單
- `gem/instructions.md` 為 Gem 核心行為設定，謹慎修改
