# 03 — Table recognition and Excel export

Research date: 2027-01-01. Primary sources only. Anything marked **UNVERIFIED** came from a non-primary source, or the primary source did not say it.

## Summary

1. All three cloud APIs return a grid of cells with (row, column, span). **Azure Document Intelligence Layout** (`rowSpan`/`columnSpan`, `kind: columnHeader`, tables with or without borders, photos accepted) and **AWS Textract** (`CELL` + `MERGED_CELL` blocks) map most directly onto xlsx merges.
2. **Google Document AI Form Parser** says it handles only simple tables with no spanning cells. The Layout Parser docs list no image input types. For photographed tables with merged cells, Google is the weakest of the three.
3. Open-source options are **PaddleOCR table recognition v2** (Apache-2.0; it includes OCR and has `save_to_xlsx()`) and **Table Transformer** (MIT; structure only, no OCR; repo archived). Both mean running Python/GPU on a server.
4. Vision LLMs (Claude, Gemini) with **schema-enforced JSON output** can return cells with spans and typed values in one call. The API guarantees the JSON shape, not that the values are right. I found no primary benchmark for LLM table-structure accuracy on photos.
5. For writing xlsx, **ExcelJS** (MIT) covers merges, borders, widths, number formats and formulas in JS. **SheetJS CE** (Apache-2.0) writes merges, widths and number formats, and has an official Expo demo, but cell styling appears to be Pro-only (UNVERIFIED). On a Python backend, use **XlsxWriter** (write-only) or **openpyxl**.

## Comparison: recognizers

| Recognizer | Output for spans | Headers | Borderless | Handwriting | Image inputs / limits | OCR included | Source |
|---|---|---|---|---|---|---|---|
| AWS Textract `AnalyzeDocument` `FeatureTypes=["TABLES"]` | Each `CELL` has span 1. `MERGED_CELL` blocks carry `RowIndex`, `ColumnIndex`, `RowSpan`, `ColumnSpan` and point to their child cells | `EntityTypes`: `COLUMN_HEADER`, `TABLE_TITLE`, `TABLE_FOOTER`, `TABLE_SECTION_TITLE`, `TABLE_SUMMARY`. Table-level `STRUCTURED_TABLE` / `SEMI_STRUCTURED_TABLE` | Semi-structured type exists. Borderless accuracy not stated | Handwriting supported, **English only** | JPEG/PNG/PDF/TIFF. Sync: 10 MB, 1 page. ≤10,000 px per side. Minimum text height 15 px | Yes | [tables](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-tables.html), [quotas](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html) |
| Azure Document Intelligence Layout v4.0 | `tables[].rowCount/columnCount`. `cells[]` with `rowIndex`, `columnIndex`, `rowSpan`, `columnSpan`, `content`, `boundingRegions` | `kind: "columnHeader"` | Yes: "with or without borders, and with odd angles". Rotated tables supported | Yes (`isHandwritten` style per line) | Photos accepted. 500 MB paid / 4 MB free. Optional Markdown output (`outputContentFormat=markdown`) | Yes | [layout](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout) |
| Google Document AI Form Parser | API schema has `headerRows[]`, `bodyRows[]`, `cells[]` with `rowSpan`, `colSpan` | `headerRows` | Not stated | Not stated | Images and PDFs. **Docs say tables must be simple, with no cells spanning rows or columns** | Yes | [form parser](https://docs.cloud.google.com/document-ai/docs/form-parser), [Document ref](https://docs.cloud.google.com/document-ai/docs/reference/rest/v1/Document) |
| Google Document AI Layout Parser | `DocumentLayout` tree. Said to handle "merged cells and intricate headers". Cell field names not documented on that page | Yes | Not stated | Not stated | Listed types: HTML, PDF, DOCX, PPTX, XLSX. **No image types listed** (UNVERIFIED for JPEG/PNG). 20 MB / 15 pages online | For PDFs | [layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) |
| PaddleOCR table recognition v2 (PP-TableMagic) | HTML structure tokens (`<td colspan>`) plus cell boxes. `save_to_html()`, `save_to_xlsx()` | From HTML | Separate wired/wireless classifier (94.2% top-1), plus per-type structure and cell-detection models | Not stated | Self-hosted. Benchmarked on a T4 GPU / Xeon CPU | Yes (PP-OCRv5) | [pipeline](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/table_recognition_v2.en.md), [module](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/module_usage/table_structure_recognition.en.md), [repo, Apache-2.0](https://github.com/PaddlePaddle/PaddleOCR) |
| Microsoft Table Transformer (TATR v1.1) | Object detection classes: `table`, `table column`, `table row`, `table column header`, `table projected row header`, `table spanning cell`. Grid comes from intersecting rows and columns | `table column header` | Not stated | No OCR | Self-hosted, MIT. **Repo archived (read-only).** Trained on PubTables-1M + FinTabNet.c | **No**; needs separate OCR | [repo](https://github.com/microsoft/table-transformer), [config](https://huggingface.co/microsoft/table-transformer-structure-recognition-v1.1-all/raw/main/config.json), [paper](https://arxiv.org/abs/2110.00061) |
| Vision LLM (Claude) + structured outputs | Whatever the schema asks for, e.g. `{r, c, rowSpan, colSpan, text, type}` | Schema-defined | Model-dependent, no published figure | Model-dependent | JPEG/PNG/GIF/WebP, ≤8000×8000 px. Large images are downscaled (token cost depends on size) | Yes (the model reads the text) | [vision](https://platform.claude.com/docs/en/build-with-claude/vision), [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) |
| Vision LLM (Gemini) + structured output | Schema-defined (JSON Schema subset) | Schema-defined | Not stated | Not stated | Some schema constraints are silently ignored. Deeply nested schemas can be rejected with a 400 | Yes | [structured output](https://aistudio.google.com/docs/structured-output) |

PaddleOCR per-module accuracy, as the docs report it: SLANet 59.52%, SLANet_plus 63.69%, SLANeXt_wired 69.65%, wired cell detection (RT-DETR-L) 82.7% mAP. The docs give no end-to-end figure ([source](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/table_recognition_v2.en.md)).

## Comparison: xlsx writers

| Library | Lang / licence | Merges | Borders / fonts / fills | Column widths | Number formats | Formulas | Runs in RN/Expo? | Source |
|---|---|---|---|---|---|---|---|---|
| ExcelJS 4.4.0 | JS, MIT | `ws.mergeCells('A4:B5')`. Value and style live on the master cell | Yes (`border.top/left/...`, style + argb) | `column.width`, `defaultColWidth` | `cell.numFmt` | `{formula, result}`, shared and array formulas. **It does not calculate; you supply `result`** | Browser bundle exists (document API only, no streaming). Node-oriented dependencies (archiver, unzipper, readable-stream, tmp). **RN not documented: UNVERIFIED**, needs a spike | [README](https://raw.githubusercontent.com/exceljs/exceljs/master/README.md), [npm](https://registry.npmjs.org/exceljs/latest) |
| SheetJS CE 0.20.3 | JS, Apache-2.0 | `!merges` (overlapping merges are not detected) | **Probably not written in CE; styling is said to be a Pro feature (UNVERIFIED; only third-party sources say so).** Forks like `xlsx-js-style` add basic styles | `!cols`, needs `cellStyles: true` | `z` | `f` | **Yes, official RN/Expo demo** (base64 + `expo-file-system`) | [licence](https://docs.sheetjs.com/docs/miscellany/license), [merges](https://docs.sheetjs.com/docs/csf/features/merges), [colprops](https://docs.sheetjs.com/docs/csf/features/colprops), [RN demo](https://docs.sheetjs.com/docs/demos/mobile/reactnative) |
| openpyxl 3.1.3 | Python, MIT | `merge_cells`. Style merged cells via the top-left cell | `Border(Side...)`, fonts | `column_dimensions` (width not covered on the styles page) | `number_format` | Stores formulas, doesn't evaluate them. `data_only` reads the cached values | Backend only | [docs](https://openpyxl.readthedocs.io/en/stable/), [styles](https://openpyxl.readthedocs.io/en/stable/styles.html), [tutorial](https://openpyxl.readthedocs.io/en/stable/tutorial.html) |
| XlsxWriter | Python, BSD-2 | `merge_range("B7:D8", text, fmt)` | "Full cell formatting support" | `set_column()` (chars), `set_column_pixels()` | via Format | `write_formula(..., value=)`. Doesn't calculate; optional cached value | Backend only. **Cannot read or modify existing files** | [intro](https://xlsxwriter.readthedocs.io/introduction.html), [worksheet](https://xlsxwriter.readthedocs.io/worksheet.html), [merge example](https://xlsxwriter.readthedocs.io/example_merge1.html) |

**SheetJS distribution warning:** the npm registry `xlsx` package is stuck at 0.18.5. Install 0.20.3 from the SheetJS CDN tarball, and vendor it ([source](https://docs.sheetjs.com/docs/getting-started/installation/nodejs)).

## Details

### Converting a recognizer's output to xlsx merges
- **Azure:** direct. For each cell with `rowSpan>1 || columnSpan>1`, merge `(rowIndex, columnIndex)` to `(rowIndex+rowSpan-1, columnIndex+columnSpan-1)`. Indices are 0-based.
- **Textract:** read the `MERGED_CELL` blocks for the merge ranges (1-based `RowIndex`/`ColumnIndex`). Take the text from the child `CELL` → `WORD` blocks. In the AWS example, the text sits in only one of the five child cells.
- **PaddleOCR / LLM HTML:** walk `<tr>/<td rowspan colspan>` while tracking occupied slots, to turn HTML into a grid.
- **TATR:** rows × columns give the grid. Each `table spanning cell` box becomes a merge. Assign OCR words to cells by box overlap.

### Format fidelity beyond the grid
None of the APIs above documents returning cell border styles, fills or font sizes. So "matching the original" in xlsx means matching the **grid, merges, header rows, column-width proportions and value types**. Widths can come from the cell bounding boxes (box width relative to the table width). Borders can be a uniform thin grid, or none when the source table is borderless (Textract `SEMI_STRUCTURED_TABLE` or PaddleOCR's wireless class give that signal). This is an inference, not a documented feature.

### Number and currency typing
Recognizers return text. Parse it into numbers yourself: strip currency symbols and thousands separators, handle `(123)` negatives and the user's decimal separator. Then set a number format (`#,##0.00`, `"$"#,##0.00`) so Excel can add up the values. Write totals as formulas with a supplied `result`, because none of the JS/Python writers compute formulas (ExcelJS README, XlsxWriter docs).

## Recommended pipeline

1. **On the phone:** capture, crop and deskew (covered by another research topic). Upload a JPEG ≥ ~1500 px on the long side. Textract needs text ≥15 px high ([source](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html)).
2. **Backend table step:** use **Azure Layout** as the default. It accepts photos, handles borderless and rotated tables, reports handwriting, and exposes `rowSpan`/`columnSpan` directly. Textract is the equal-strength alternative if the stack is already on AWS, but its handwriting is English-only.
3. **Optional second opinion:** a vision LLM with a strict JSON schema (`cells[{row,col,rowSpan,colSpan,text}]`). Use it for handwritten or low-confidence tables, or to repair OCR text inside a grid the recognizer already found. Don't let it invent the grid unchecked. Validate in code that the spans tile the grid with no overlaps.
4. **Normalise** into one internal `Table{rows, cols, cells[{r,c,rs,cs,text,value,type}], colWidthsRel}`, so the recognizer can be swapped.
5. **Write xlsx:** pick one of these.
   - **Backend (simplest, proven):** XlsxWriter or openpyxl. Both write merges, borders, widths, number formats and formulas.
   - **On device (offline/private):** SheetJS CE is the only writer with an official Expo demo, but it probably can't write borders/bold (UNVERIFIED). ExcelJS has the features but its RN compatibility is unverified. A 1-day spike should decide.
6. **Review screen:** show the grid with low-confidence cells highlighted before export.

## Known hard cases
- **Tables across pages or photos:** Azure says to split, process and stitch tables in post-processing. Google Layout Parser may split them into two tables ([Azure](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout), [Google](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk)).
- **Merged cells in Google Form Parser:** not supported ([source](https://docs.cloud.google.com/document-ai/docs/form-parser)).
- **Non-English handwriting in Textract:** not supported ([source](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html)).
- **Borderless tables:** the open models need a separate wireless model. SLANet_plus was the improvement aimed at them, and all modules score below 70% ([source](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/module_usage/table_structure_recognition.en.md)).
- **Multi-line cells:** Textract cell text must be collected from child WORDs, and line breaks are not preserved as `\n` (inferred from the block model). In xlsx, set wrap text.
- **Overlapping merges:** SheetJS does not detect them, and Excel flags the file as corrupt. Validate before writing ([source](https://docs.sheetjs.com/docs/csf/features/merges)).
- **Borders on merged ranges:** openpyxl takes the style from the top-left cell ([source](https://openpyxl.readthedocs.io/en/stable/styles.html)). The styled SheetJS forks need borders on every edge cell (UNVERIFIED, third-party).
- **LLM output:** the JSON shape is guaranteed, the values are not. Claude downsizes large images, so small print may be lost ([source](https://platform.claude.com/docs/en/build-with-claude/vision)).

## Open questions
1. Does ExcelJS 4.4.0 run under Hermes/Expo with polyfills (Buffer, stream)? Needs a spike.
2. Does SheetJS CE write cell styles (borders/bold) at all? Check against the SheetJS Pro feature page or by testing.
3. Does Google Layout Parser accept JPEG/PNG input? Test via the API.
4. What are the accuracy and cost per page of Azure Layout vs Textract vs Claude on *our* sample photos (ruled, borderless, handwritten, currency)? No primary head-to-head benchmark was found. Build a 20-image eval set.
5. What are current per-page prices? Not collected here. Check the vendors' pricing pages before choosing.
6. Privacy: sending documents to a cloud API vs on-device processing is a product decision.
