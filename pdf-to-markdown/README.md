# PDF 轉 Markdown 工具（`pdf2md`）

獨立的 PDF → Markdown 轉換器（以 PyMuPDF 讀取版面），可把指引、衛教單張、論文等 PDF
轉成可編輯、可放進筆記或交給 LLM 的 Markdown。

以下指令都在 `pdf-to-markdown/` 資料夾內執行。

```bash
cd pdf-to-markdown
pip install -r requirements.txt
```

```bash
python -m pdf2md 指引.pdf                    # 輸出 指引.md（與 PDF 同資料夾）
python -m pdf2md 指引.pdf -o out.md --images # 另存圖片到 out_images/ 並插入連結
python -m pdf2md *.pdf -o markdown/          # 批次轉換到資料夾
python -m pdf2md 指引.pdf -p 1-3,5 -o -      # 只轉指定頁，印到標準輸出
```

| 參數 | 說明 |
| --- | --- |
| `-o, --output` | 輸出檔；多個輸入時為資料夾；`-` 印到標準輸出 |
| `-p, --pages` | 頁碼範圍，如 `1-3,5`、`4-` |
| `--images` | 另存圖片並插入 `![](...)` 連結 |
| `--page-breaks` | 每頁開頭插入 `<!-- page N -->` |
| `--keep-headers` | 保留頁首、頁尾與頁碼（預設移除） |
| `--no-tables` | 不偵測表格 |
| `--password` | 加密 PDF 的密碼 |

也可在程式中使用：

```python
from pdf2md import convert

result = convert("指引.pdf", pages="1-3")
print(result.markdown, result.warnings)
```

會還原的結構：

- **標題**：字級較大者依大小分級；與內文同字級、但用獨特字型的短行也視為標題（期刊常這樣排，
  字型名稱還常被混淆成 `AdvTT3e3c8cd7`），依首次出現順序往下排，並從同一區塊的段落中切出來。
- **段落**：跨行、跨區塊、跨頁接回（中文不補空格、英文斷字接回、`evidence-to-` 這類複合詞保留連字號）。
- **清單**：項目符號與巢狀清單、數字編號。
- **表格**：有框線的表格；以及「TABLE n」標題下、只靠對齊排版的無框線表格（依欄位位置與懸掛縮排重組，
  橫印旋轉 90° 的表格也可）。排版用的外框（如摘要側欄）不會被當成表格。
- **圖**：`--images` 時另存點陣圖；「FIGURE n」上方以向量繪製的流程圖、統計圖會整塊轉成 PNG，
  圖內散落的文字標籤不再混進內文。
- 等寬字型的程式碼、粗體／斜體；重複出現的頁首頁尾與頁碼會被移除。

### 網頁版（不需安裝、檔案不上傳）

`pdf2md/web/index.html` 用 pdf.js 在瀏覽器裡轉檔，PDF 不會離開該裝置，也沒有檔案大小限制；
直接用瀏覽器開啟即可。轉換規則由 `pdf2md/web/pdf2md-core.js` 移植自 Python 版，
`tests/test_pdf2md_web.py` 以同一批 PDF 對拍兩邊的標題、段落、清單與無框線表格
（需要 node：`npm install --prefix pdf2md/web`，缺少時該檔自動跳過）。
網頁版不做有框線表格與圖片擷取。

在 Claude 上發佈用的檔案由 `node pdf2md/web/build_artifact.js` 產生到 `pdf2md/web/dist/`
（CMap 會打包成 `cmaps.js`，因為發佈平台不提供二進位檔）。

限制：

- **掃描檔**沒有文字層，無法擷取，會出現「需先做 OCR」的警告。
- **沒有「TABLE n」標題的無框線表格**仍以一般文字輸出。
- **多欄排版**（如期刊雙欄內文）依由上而下、由左而右排序，兩欄段落可能交錯。
- 數學公式以 PDF 中的字元原樣輸出，不轉成 LaTeX。

## 測試

```bash
pip install -r ../requirements-dev.txt
npm install --prefix pdf2md/web   # 網頁版對拍測試用，可省略
python -m pytest
```
