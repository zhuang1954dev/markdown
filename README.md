# markdown

Markdown 與文件結構互轉的 TypeScript 模組，解析結果保留原文與位置。

## 功能

### 整份文件

`parseMarkdown` 把 Markdown 解析成區塊，`stringifyMarkdown` 把區塊寫回 Markdown。

```ts
import { parseMarkdown, stringifyMarkdown } from '@zhuang1954dev/markdown'

const document = parseMarkdown('# 標題\n- 項目\n  - 下一層')
document.blocks.map((block) => block.type) // ['heading', 'list']
stringifyMarkdown(document) // '# 標題\n\n- 項目\n  - 下一層\n'
```

- 區塊：標題、段落、清單、引用、程式碼區塊；啟用後有表格
- 標題、段落與儲存格的內容為 `{ source, inline }`：`source` 是原文，`inline` 是解析結果；輸出時以 `source` 為準

### 行內語法

`parseInline` 解析粗體、斜體、行內程式碼、連結、圖片；啟用後有刪除線、公式。每個片段都有在原文中的位置 `start`、`end`。

```ts
import { parseInline } from '@zhuang1954dev/markdown'

parseInline('**重要** 事項').inline
// [
//   { type: 'bold', children: [{ type: 'text', text: '重要', start: 2, end: 4 }], start: 0, end: 6 },
//   { type: 'text', text: ' 事項', start: 6, end: 9 },
// ]
```

### 對應回原文位置

給編輯器這類需要知道位置的工具使用：

| 函式 | 用途 |
|---|---|
| `splitCodeBlocks(text)` | 把文字切成程式碼區塊與其他文字，以換行接回就是原文 |
| `findTables(text, options)` | 找出表格與各儲存格的位置；不判斷程式碼區塊，先用 `splitCodeBlocks` 切開 |
| `parseTableCell(source, options)` | 解析儲存格的行內語法，跳脫的直線去掉反斜線 |
| `findFormulas(text, options)` | 找出公式的位置；不判斷程式碼區塊與行內程式碼 |
| `resolveEscapedDollars(text)` | 整段跳脫的內容（例如 AI 對話複製的文字）：程式碼區塊以外，成為公式記號的 `\$` 換成 `$`，公式內 `\` 後接標點拿掉一個 `\`；沒有配對的 `\$` 保留 |

## 選項

| 選項 | 預設 | 作用 |
|---|---|---|
| `formula` | `false` | 解析公式 `$...$`、`\(...\)`、`$$...$$`、`\[...\]`；輸出時文字中的 `$` 寫成 `\$` |
| `escapedDollarAsFormula` | `false` | 解析前先以 `resolveEscapedDollars` 處理，需同時啟用 `formula`；例：`跳脫成 \$（例如 \$Y\<C\$` 為文字「跳脫成 $（例如 」與公式 `Y<C`，`價格 \$5 到 \$10` 仍是文字 |
| `table` | `false` | 解析 GFM 表格 |
| `strikethrough` | `false` | 解析 `~~刪除線~~` |
| `image` | `true` | 解析圖片；`false` 時 `![` 是一般文字 |
| `isLink` | 都是連結 | 傳入 `( )` 之間的原文，回傳 `false` 時整段是一般文字 |

模組不檢查網址是否安全，顯示連結前由呼叫端判斷：

```ts
import { parseInline } from '@zhuang1954dev/markdown'

const isLink = (target: string) => /^https?:\/\/\S+$/.test(target)
parseInline('[文字](javascript:alert)', { isLink }).inline[0].type // 'text'
```

## 與 CommonMark 不同的地方

- 清單項目的縮排比上一個項目深就是下一層，不要求對齊內容
- 清單項目的第一行一律是文字，例如 `- # 甲` 的內容是「# 甲」
- 引用只包含 `>` 開頭的行
- 標題結尾的 `#` 保留為文字，例如 `# C #` 的內容是「C #」
- 行內記號不跨行

## 目前限制

- 不解析 `---` 分隔線、HTML、以 4 個空白縮排的程式碼區塊、參考式連結，都保留為文字

## 開發

- 安裝：`npm ci`
- 測試：`npm test`
- lint：`npm run lint`
- 建置：`npm run build`（輸出到 `dist/`）

### 打包與更新

套件不發佈到 npm，以打包檔放進使用它的 repo。以 Sprout 從 `0.1.0` 更新到 `0.2.0` 為例：

1. 在這個 repo 修改 `package.json` 的 `version`，執行 `npm install` 更新 `package-lock.json`，合併到 `main`。
2. 執行 `npm pack`，產生 `zhuang1954dev-markdown-0.2.0.tgz`（會先自動建置）。
3. 在 Sprout 把檔案放進 `vendor/`，刪除舊的打包檔。
4. 在 Sprout 執行 `npm install ./vendor/zhuang1954dev-markdown-0.2.0.tgz`，確認測試與建置通過後，和打包檔一起 commit。

Sprout 是公開的 repo，放進去的打包檔（包含這份 README）也會公開。
