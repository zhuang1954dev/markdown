# markdown

Markdown 與文件結構互轉的 TypeScript 模組，給使用者自己的工具使用（目前為 [Sprout](https://github.com/zhuang1954dev/sprout)）。用法見 [README.md](README.md)。

## 技術選型

- TypeScript，以 `tsc` 建置成 JavaScript 與型別檔
- 測試：Vitest；lint：oxlint
- 沒有執行時的第三方套件

## 目錄結構

- `src/index.ts`：唯一入口，只匯出對外的函式與型別
- `src/types.ts`：對外型別
- `src/syntax.ts`：各語法共用的判斷（程式碼區塊記號、跳脫、圖片、網址）
- `src/parse.ts`、`src/inline.ts`、`src/table.ts`、`src/formula.ts`：區塊、行內語法、表格、公式的解析
- `src/stringify.ts`：輸出 Markdown

## 開發規範

- 純邏輯，不依賴 DOM、React、IndexedDB 或瀏覽器 API
- API 依使用者自己的工具設計，不為外部格式調整；例：文件結構用自訂型別，不相容 mdast（zhuang1954dev/sprout#471）
- 只實作通用的標準規格；通用但非標準的語法（公式、表格、刪除線）做成擴充功能，預設關閉，由呼叫端啟用
- 不加入特定工具的用法。例：行尾 `#標籤`、引用轉備註是 Sprout 的用法，寫在 Sprout 的 `src/export/markdownDoc.ts`
- 不寫死顯示給使用者的文字，由呼叫端提供
- 每個對外函式都要有單元測試，只透過入口 `src/index.ts` 測試對外行為
- import 同模組檔案時寫 `.js` 副檔名，例如 `'./types.js'`，建置後才能直接執行
- 很長的一行、很深的清單也要能在短時間內解析，修改解析規則時不可造成平方時間
- 變更 API、選項或與 CommonMark 不同的規則時，同一個 commit 更新 `README.md`

## 版本號

語意化版本，寫在 `package.json` 的 `version`：

- 只修正錯誤：加第三碼，例如 `0.1.0` → `0.1.1`
- 新增或變更 API：加第二碼，例如 `0.1.1` → `0.2.0`
- 升到 `1.0.0` 的時間由使用者決定

打包與更新到 Sprout 的步驟見 [README.md](README.md)「打包與更新」。

## Commit 規範

- 格式：`<type>(<scope>): <subject>`，scope 可省略
- type 限用：init、feat、fix、refactor、perf、docs、test、build、ci、chore、revert
- subject 不超過 72 個字元
- 引用 Sprout 的 issue 時寫完整名稱，例如 `zhuang1954dev/sprout#482`
- 不直接 push 到 `main`、不 force push，一律開 PR
