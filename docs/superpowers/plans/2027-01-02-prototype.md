# Picture_Format Prototype Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A local web app that turns photos of a printed English original into a searchable PDF, an editable Word file or an Excel workbook, using cloud processing (Azure) or basic processing (Tesseract.js), picked with a switch.

**Architecture:** A Next.js static-export app does capture, straightening, basic processing, the preview, the exports and the scan history, all in the browser. A small local Node API server holds the Azure key and proxies `prebuilt-layout`. Both readers produce one `Page` model, and the three exporters read only that model (ADR 0003).

**Tech Stack:** Node 22, TypeScript, Next.js (App Router, `output: 'export'`), Vitest, jscanify + OpenCV.js, Tesseract.js 7, pdf-lib, docx, ExcelJS, idb-keyval (+ fake-indexeddb in tests), tsx for the API server.

**Spec:** [docs/superpowers/specs/2027-01-02-prototype-design.md](../specs/2027-01-02-prototype-design.md)

## Global Constraints

- `next.config` sets `output: 'export'`. No Server Actions, route handlers, middleware, cookies or `next/image` optimisation (ADR 0001).
- The Azure key is read only by `server/`, from `.env.local`, which is git-ignored. No `NEXT_PUBLIC_` variable holds it.
- Azure: Document Intelligence `prebuilt-layout`, API version `2024-11-30`, F0 free tier. Call Delete Analyze Result after every successful read.
- The app must work fully with no Azure key: basic processing only, and the switch shows "Cloud (not set up)".
- English only (`eng` traineddata). Printed text only.
- The dev server listens on `0.0.0.0` so the phone can reach it on the same Wi-Fi. The API on port `8787`, the app on port `3000`, with CORS allowing the app's origin.
- Every exporter takes a `Scan` and never reads another soft copy.
- Pin exact versions in `package.json`, with no `^`. pdf-lib and ExcelJS are stale, so pinning matters.
- UI copy uses glossary terms: "scan", "page", "soft copy", "Cloud", "Basic".

## Review Focus

1. **Phone photos over Azure's F0 file limit (4 MB, unverified):** the client downscales to a long edge of at most 3000 px as JPEG at 0.85 before uploading, and the server refuses anything over 4 MB with a clear message. Tests go in Task 7 (server) and Task 9 (`fitForUpload`).
2. **Azure refusing a page (429 quota, 401 bad key, network down):** the user sees a plain reason and a "Use Basic for this scan" action, and never a blank screen. Tests go in Task 7.
3. **A page with no recognized text:** every exporter still produces a valid file (the PDF has the image, Word has an empty section, Excel is "not available"). Tests go in Tasks 4, 5 and 6.
4. **Number-like text in tables:** `₱1,250.00`, `1,250` and `12%` become numbers with a format. `0917 123 4567` and `00123` stay text. Tests go in Task 6.
5. **Phone photos with EXIF rotation:** pages must reach the reader upright. Decode with `createImageBitmap(file, { imageOrientation: 'from-image' })`, checked by hand in Task 9 with a portrait phone photo.

---

## File structure

```text
package.json, next.config.mjs, tsconfig.json, vitest.config.ts, .env.example, .gitignore (+ .env.local)
src/model/page.ts            # Page, Block, Line, Word, TableCell, Scan types
src/readers/azure.ts         # azureToPages(result, sizes) → Page[]
src/readers/tesseract.ts     # tesseractToPage(blocks, size) → Page
src/readers/basic.ts         # runBasic(image) → Page   (browser: Tesseract.js worker)
src/readers/cloud.ts         # runCloud(image) → Page   (calls local API)
src/capture/straighten.ts    # straighten(file) → StraightenedPage (browser: jscanify)
src/capture/upload.ts        # fitForUpload(canvas) → Blob
src/export/pdf.ts            # buildPdf(scan) → Uint8Array
src/export/docx.ts           # buildDocx(scan) → Blob
src/export/xlsx.ts           # buildXlsx(scan) → ArrayBuffer | null; parseCellValue
src/history/store.ts         # saveScan, listScans, getScan, deleteScan
app/page.tsx                 # scan screen: add pages, Cloud|Basic switch, preview, export
app/history/page.tsx         # scan history
app/components/*.tsx         # PageList, ModeSwitch, Preview, ExportButtons
server/index.ts              # http server: GET /health, POST /analyze
server/azure.ts              # analyzeLayout(image, env, fetch) → AzureResult
tests/fixtures/*.json        # azure-layout.json, tesseract-blocks.json
tests/**/*.test.ts
docs/setup-azure.md
```

---

### Task 1: Scaffold and page model

**Files:**
- Create: `package.json`, `next.config.mjs`, `tsconfig.json`, `vitest.config.ts`, `.env.example`, `app/layout.tsx`, `app/page.tsx` (placeholder), `src/model/page.ts`
- Modify: `.gitignore` (add `node_modules`, `.next`, `out`, `.env.local`)
- Test: `tests/model/page.test.ts`

**Interfaces:**
- Produces, in `src/model/page.ts`:
```ts
export type Box = { x: number; y: number; w: number; h: number }; // page-image pixels
export type Word = { text: string; box: Box; confidence: number };  // 0..1
export type Line = { words: Word[]; box: Box };
export type TableCell = { row: number; col: number; rowSpan: number; colSpan: number; header: boolean; text: string; box: Box };
export type Block =
  | { kind: 'heading' | 'paragraph'; box: Box; lines: Line[] }
  | { kind: 'table'; box: Box; rows: number; cols: number; cells: TableCell[] };
export type Page = { width: number; height: number; blocks: Block[] };   // blocks in reading order
export type ProcessingMode = 'cloud' | 'basic';
export type Scan = { id: string; createdAt: string; mode: ProcessingMode; pages: { image: Blob; page: Page }[] };
export function blockText(b: Block): string;          // lines joined by '\n', words by ' '; table → cells row-major, tab/newline separated
export function scanHasTables(s: Scan): boolean;
```
- Scripts: `dev` = `next dev -H 0.0.0.0 -p 3000`, `api` = `tsx --env-file=.env.local server/index.ts`, `test` = `vitest run`, `build` = `next build`.

- [ ] **Step 1: Write the failing test** `tests/model/page.test.ts`: `blockText` of a paragraph with lines `["Hello","world"]` and `["Second"]` returns `"Hello world\nSecond"`. `scanHasTables` is `false` for a scan with only paragraphs and `true` once one page holds a table block.
- [ ] **Step 2: Run `npm test`.** Expected: FAIL (module not found).
- [ ] **Step 3: Scaffold** the Next.js app with `output: 'export'` and add the types and the two functions in `src/model/page.ts`.
- [ ] **Step 4: Run `npm test`, then `npm run build`.** Expected: tests PASS, and `out/` is produced with no "export" errors.
- [ ] **Step 5: Commit** `feat: scaffold static-export app and page model`.

### Task 2: Azure result → Page

**Files:**
- Create: `src/readers/azure.ts`, `tests/fixtures/azure-layout.json`
- Test: `tests/readers/azure.test.ts`

**Interfaces:**
- Consumes: the Task 1 types.
- Produces: `export type AzureResult` (the `analyzeResult` subset used below) and `export function azureToPages(result: AzureResult, sizes: { width: number; height: number }[]): Page[]`.

The fixture is hand-built from the documented v4 `analyzeResult` shape, because there is no Azure account yet:
- one page `unit: "pixel"`, `width` 1000, `height` 1400, with `words[]` (`content`, `polygon` of 8 numbers, `confidence`, `span {offset,length}`) and `lines[]` (`content`, `polygon`, `spans[]`);
- `paragraphs[]`: one with `role: "title"`, two with no role, plus one `sectionHeading` and one `pageFooter`;
- `tables[]`: one 3×3 table with a header row, where cell (0,0) has `columnSpan` 2, each with `boundingRegions[{pageNumber,polygon}]` and `spans`.

Mapping rules:
- A polygon becomes a Box using the min and max of x and y, scaled by `size.width / page.width` (handles `unit: "inch"`).
- `title` and `sectionHeading` become `heading`. Paragraphs with no role become `paragraph`. `pageHeader`, `pageFooter` and `pageNumber` are dropped.
- Words belong to a paragraph when their span lies inside one of its spans. Group them into lines the same way, using `lines[].spans`.
- Paragraphs whose spans fall inside any table cell's spans are skipped, because the table block carries them.
- Tables become `table` blocks, with `header` = `kind === 'columnHeader'`.
- Blocks are sorted in reading order: paragraphs keep Azure's order, and each table is inserted before the first paragraph whose first span offset is larger than the table's first span offset.

- [ ] **Step 1: Write the failing tests**
  - `azureToPages(fixture, [{width:1000,height:1400}])` returns one page whose block kinds are, in order, `['heading','paragraph','table','heading','paragraph']` (matching how the fixture orders them; no footer).
  - The table block has `rows` 3, `cols` 3, and the cell at `row 0, col 0` has `colSpan` 2 and `header` true.
  - The first heading's `lines[0].words[0].confidence` equals the fixture's value.
  - With `sizes` `[{width:500,height:700}]`, every box is half the size.
- [ ] **Step 2: Run `npx vitest run tests/readers/azure.test.ts`.** Expected: FAIL.
- [ ] **Step 3: Implement `azureToPages`** following the rules above.
- [ ] **Step 4: Run the same command.** Expected: PASS.
- [ ] **Step 5: Commit** `feat: map Azure layout result to page model`.

### Task 3: Tesseract output → Page

**Files:**
- Create: `src/readers/tesseract.ts`, `tests/fixtures/tesseract-blocks.json`
- Test: `tests/readers/tesseract.test.ts`

**Interfaces:**
- Produces: `export function tesseractToPage(blocks: TesseractBlock[], size: { width: number; height: number }): Page`, where `TesseractBlock` is Tesseract.js 7's `blocks` output: `paragraphs[].lines[].words[]`, each with `text`, `confidence` (0–100) and `bbox {x0,y0,x1,y1}`.

Mapping rules:
- Each Tesseract paragraph becomes one block, in Tesseract's order.
- A paragraph becomes `heading` when it has at most 2 lines and its mean line height is at least 1.4× the page's median line height. Otherwise it is `paragraph`.
- Confidence becomes `confidence / 100`. Words with empty `text` are dropped.
- Basic processing never produces `table` blocks.

- [ ] **Step 1: Write the failing tests**
  - The fixture has a big single-line title, two normal paragraphs and one paragraph holding an empty word. The result's kinds are `['heading','paragraph','paragraph']`.
  - The title word's confidence is `0.91` for an input of 91.
  - No word has empty text.
  - `tesseractToPage([], size)` returns `{ width, height, blocks: [] }`.
- [ ] **Step 2: Run `npx vitest run tests/readers/tesseract.test.ts`.** Expected: FAIL.
- [ ] **Step 3: Implement `tesseractToPage`.**
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Commit** `feat: map Tesseract blocks to page model`.

### Task 4: PDF exporter (searchable PDF)

**Files:**
- Create: `src/export/pdf.ts`
- Test: `tests/export/pdf.test.ts`

**Interfaces:**
- Consumes: `Scan`, `Page`.
- Produces: `export async function buildPdf(scan: Scan): Promise<Uint8Array>`.

Approach:
- One PDF page per scan page, sized to the image in points (1 px = 1 pt) and drawn full-page with `embedJpg` or `embedPng` (check the blob type).
- Each word is drawn with Helvetica (`StandardFonts.Helvetica`) in invisible text mode. The font size is set so the word's width fits `box.w`, and the baseline is `height - box.y - box.h`.
- Characters Helvetica can't encode (for example `₱`) are replaced with `?` in the text layer only.

- [ ] **Step 1: Spike.** In a scratch script, use pdf-lib to draw one word with `setTextRenderingMode(TextRenderingMode.Invisible)` through `pushOperators`, over a test image. Open it in Chrome and in Android's PDF viewer, and confirm that searching the word finds it. If invisible mode is not available, use `opacity: 0` on `drawText` and repeat the check. Write the working method in a one-line comment in `pdf.ts`.
- [ ] **Step 2: Write the failing tests**
  - A two-page scan produces a PDF that `PDFDocument.load` opens with 2 pages, the first sized to the first image.
  - `pdfjs-dist` `getTextContent()` on page 1 includes `"Invoice"` from the fixture page model.
  - A scan page whose `Page` has `blocks: []` still loads, with 1 page and no text items (Review Focus 3).
  - A word `"₱1,250"` doesn't throw.
- [ ] **Step 3: Run `npx vitest run tests/export/pdf.test.ts`.** Expected: FAIL.
- [ ] **Step 4: Implement `buildPdf`.**
- [ ] **Step 5: Run it again.** Expected: PASS.
- [ ] **Step 6: Commit** `feat: searchable PDF export`.

### Task 5: Word exporter (editable)

**Files:**
- Create: `src/export/docx.ts`
- Test: `tests/export/docx.test.ts`

**Interfaces:**
- Produces: `export async function buildDocx(scan: Scan): Promise<Blob>`.

Approach:
- Build one `docx` section per scan page, so pages are separated.
- `heading` blocks become `HeadingLevel.HEADING_1` for the first heading on a page, then `HEADING_2`. `paragraph` blocks become paragraphs, one text run per line, joined with line breaks.
- `table` blocks become `Table` with merges from `rowSpan`/`colSpan` and header cells in bold. Cells covered by a merge are not emitted.

- [ ] **Step 1: Write the failing tests.** Unzip the Blob with JSZip (a dependency of `docx`) and read `word/document.xml`:
  - it contains `Heading1`, the heading text, the paragraph text and `<w:tbl>`;
  - the merged header cell has `<w:gridSpan w:val="2"/>`;
  - a 2-page scan has 2 sections (`w:sectPr`);
  - an empty page produces a valid document (Review Focus 3).
- [ ] **Step 2: Run `npx vitest run tests/export/docx.test.ts`.** Expected: FAIL.
- [ ] **Step 3: Implement `buildDocx`.**
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Commit** `feat: editable Word export`.

### Task 6: Excel exporter

**Files:**
- Create: `src/export/xlsx.ts`
- Test: `tests/export/xlsx.test.ts`

**Interfaces:**
- Produces:
  - `export function parseCellValue(text: string): { value: string | number; numFmt?: string }`
  - `export async function buildXlsx(scan: Scan): Promise<ArrayBuffer | null>`, which returns `null` when `!scanHasTables(scan)`.

Approach:
- One worksheet per table, named `Page {p} Table {t}`.
- Cells are placed at `row + 1, col + 1`, and `mergeCells` is used for each span. Header rows are in bold.
- Column width is the column's share of the table box width × 100 characters, clamped to the range 8–60.

`parseCellValue` rules:
- Strip `₱`, `PHP`, spaces and thousands separators.
- `₱`/`PHP` prefixed gives `numFmt '"₱"#,##0.00'`. A `%` suffix gives the value divided by 100, with `numFmt '0%'`. A plain number with a thousands separator gives `'#,##0.##'`.
- The text stays as text when it has a leading `0` before another digit (`00123`, `0917…`), contains internal spaces between digit groups, or doesn't parse as a number.

- [ ] **Step 1: Write the failing tests** (Review Focus 4):

| Input | Expected result |
|---|---|
| `parseCellValue('₱1,250.00')` | `{value:1250,numFmt:'"₱"#,##0.00'}` |
| `'1,250'` | `{value:1250,numFmt:'#,##0.##'}` |
| `'12%'` | `{value:0.12,numFmt:'0%'}` |
| `'0917 123 4567'` | `{value:'0917 123 4567'}` |
| `'00123'` | `{value:'00123'}` |
| `'Total'` | `{value:'Total'}` |

  Also:
  - `buildXlsx` on the Task 2 page produces a workbook (load it with ExcelJS) with 1 sheet, `A1:B1` merged, and `A1` in bold.
  - `buildXlsx` on a scan with no tables returns `null` (Review Focus 3).
- [ ] **Step 2: Run `npx vitest run tests/export/xlsx.test.ts`.** Expected: FAIL.
- [ ] **Step 3: Implement `parseCellValue` and `buildXlsx`.**
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Commit** `feat: Excel export from tables`.

### Task 7: Local API server (Azure proxy) and setup doc

**Files:**
- Create: `server/azure.ts`, `server/index.ts`, `docs/setup-azure.md`, `.env.example` (`AZURE_DI_ENDPOINT=`, `AZURE_DI_KEY=`, `APP_ORIGIN=http://localhost:3000`)
- Test: `tests/server/azure.test.ts`, `tests/server/index.test.ts`

**Interfaces:**
- Produces:
  - `export class AzureError extends Error { code: 'no_key' | 'too_large' | 'quota' | 'auth' | 'network' | 'failed' }`
  - `export async function analyzeLayout(image: Uint8Array, contentType: string, env: { endpoint?: string; key?: string }, fetchFn = fetch, sleep = (ms: number) => new Promise(r => setTimeout(r, ms))): Promise<AzureResult>`
  - `export function createServer(env, fetchFn?): http.Server`
- HTTP:
  - `GET /health` returns `{ cloud: boolean }`.
  - `POST /analyze` takes a raw image body (`image/jpeg` or `image/png`) and returns `200 AzureResult`, or `4xx/5xx { code, message }`.
  - CORS allows `APP_ORIGIN` and the same origin on the LAN IP. Set `Access-Control-Allow-Origin` to the request's `Origin` when its port is 3000.

`analyzeLayout` flow:
1. `POST {endpoint}/documentintelligence/documentModels/prebuilt-layout:analyze?api-version=2024-11-30` with the header `Ocp-Apim-Subscription-Key`.
2. Poll the `Operation-Location` URL every 1 s, for up to 30 tries, until `status` is `succeeded` or `failed`.
3. `DELETE` the same result URL. A failed delete is logged but doesn't fail the request.
4. Return `analyzeResult`.

- [ ] **Step 1: Write the failing tests** with a fake `fetchFn` and `sleep = async () => {}` (Review Focus 1 and 2):

| Situation | Expected result |
|---|---|
| Success | returns `analyzeResult`, with calls in the order POST, GET (running), GET (succeeded), DELETE |
| No key | rejects with `AzureError` code `no_key`, and makes no fetch |
| Image over 4 MB (4 × 1024 × 1024 + 1 bytes) | `too_large`, and makes no fetch |
| Azure 429 | `quota` |
| Azure 401 | `auth` |
| `fetchFn` throws | `network` |
| Status `failed` | `failed`, and DELETE is still called |
| `/health` with no key | `{cloud:false}` |
| `/analyze` mapping `quota` | 429 with a JSON `code` |

- [ ] **Step 2: Run `npx vitest run tests/server`.** Expected: FAIL.
- [ ] **Step 3: Implement `analyzeLayout` and `createServer`.** The server listens on `0.0.0.0:8787` when `server/index.ts` is run directly.
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Write `docs/setup-azure.md`.** It covers: create a free Azure account; create a Document Intelligence resource on the **F0** tier, in a region whose pricing page lists `prebuilt-layout` (Southeast Asia if it's listed); copy the endpoint and Key 1 into `.env.local`; run `npm run api`; check that `http://localhost:8787/health` returns `{"cloud":true}`.
- [ ] **Step 6: Commit** `feat: local Azure layout proxy`.

### Task 8: Scan history store

**Files:**
- Create: `src/history/store.ts`
- Test: `tests/history/store.test.ts`

**Interfaces:**
- Produces:
  - `saveScan(scan: Scan): Promise<void>`
  - `listScans(): Promise<{ id: string; createdAt: string; mode: ProcessingMode; pageCount: number }[]>`, newest first
  - `getScan(id: string): Promise<Scan | undefined>`
  - `deleteScan(id: string): Promise<void>`

  These use idb-keyval with a custom store `('picture-format', 'scans')`.

- [ ] **Step 1: Write the failing tests** with `import 'fake-indexeddb/auto'`:
  - after saving two scans, `listScans` returns them newest first with the right `pageCount`;
  - `getScan` gives back the page models intact;
  - `deleteScan` removes one.
- [ ] **Step 2: Run `npx vitest run tests/history`.** Expected: FAIL.
- [ ] **Step 3: Implement the store.**
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Commit** `feat: scan history in IndexedDB`.

### Task 9: Capture, straighten and the two readers in the browser

**Files:**
- Create: `src/capture/straighten.ts`, `src/capture/upload.ts`, `src/readers/basic.ts`, `src/readers/cloud.ts`
- Test: `tests/capture/upload.test.ts`, `tests/readers/cloud.test.ts`

**Interfaces:**
- Consumes: `tesseractToPage` (Task 3), `azureToPages` (Task 2), the `/analyze` contract (Task 7).
- Produces:
  - `export type StraightenedPage = { image: Blob; width: number; height: number }`
  - `straighten(file: File): Promise<StraightenedPage>`. It decodes with `createImageBitmap(file, { imageOrientation: 'from-image' })`, loads OpenCV.js and jscanify on first call only, and uses jscanify `extractPaper`. If no paper is found, it returns the upright image uncropped.
  - `fitScale(width: number, height: number, maxEdge = 3000): number` (pure) and `fitForUpload(canvas: HTMLCanvasElement): Promise<Blob>`, which gives a JPEG at 0.85, scaled by `fitScale`.
  - `runBasic(p: StraightenedPage): Promise<Page>`. It uses one reused Tesseract.js worker (`eng`), with `tessedit_pageseg_mode` = `PSM.AUTO` and `{ blocks: true }` output.
  - `runCloud(p: StraightenedPage, apiBase = \`http://${location.hostname}:8787\`): Promise<Page>`. It throws `CloudError { code, message }` using the server's codes.
  - `cloudAvailable(apiBase?): Promise<boolean>`, which reads `/health` and returns false on any error.

- [ ] **Step 1: Write the failing tests.**
  - `fitScale`: `fitScale(4000,3000)` is `0.75`, and `fitScale(1200,900)` is `1`.
  - `runCloud` with a stubbed global `fetch`:
    - a 200 result gives a `Page` from `azureToPages`;
    - a 429 `{code:'quota'}` throws `CloudError` code `quota`;
    - a rejected fetch throws code `network`.
  - `cloudAvailable` returns `false` when fetch rejects.
- [ ] **Step 2: Run `npx vitest run tests/capture tests/readers/cloud.test.ts`.** Expected: FAIL.
- [ ] **Step 3: Implement the four modules.** `straighten` and `runBasic` are browser-only and have no unit tests.
- [ ] **Step 4: Run it again.** Expected: PASS.
- [ ] **Step 5: Manual check** in a scratch page or the browser console on `npm run dev`:
  - a portrait phone photo comes out upright and cropped (Review Focus 5);
  - `runBasic` returns blocks for a printed page.
- [ ] **Step 6: Commit** `feat: capture, straighten and readers`.

### Task 10: Screens and end-to-end check

**Files:**
- Create: `app/page.tsx`, `app/history/page.tsx`, `app/components/PageList.tsx`, `app/components/ModeSwitch.tsx`, `app/components/Preview.tsx`, `app/components/ExportButtons.tsx`
- Modify: `README.md` (how to run it: `npm install`, `npm run api`, `npm run dev`, open `http://<computer-LAN-IP>:3000` on the phone, and the link to `docs/setup-azure.md`)

**Interfaces:**
- Consumes: everything above. Pages are client components (`'use client'`).

Behaviour:
- **Scan screen:**
  - "Add page" is an `<input type="file" accept="image/*" capture="environment">`. On a computer the same input uploads, with `multiple` allowed.
  - Pages show as thumbnails you can remove.
  - The `ModeSwitch` Cloud|Basic shows "Cloud (not set up)" and is disabled when `cloudAvailable()` is false. It defaults to Cloud when available, otherwise Basic.
  - "Read pages" straightens and reads each page with a progress line ("Reading page 2 of 3…"), then saves the scan to history.
- **On `CloudError`:** show its message (`quota` reads "Azure's free monthly pages are used up") and a "Use Basic for this scan" button that re-reads with `runBasic`.
- **Preview:** the page image with block boxes drawn over it (heading, paragraph and table in different outline colours). Words with confidence < 0.6 are highlighted.
- **ExportButtons:** PDF, Word and Excel, each downloading `scan-{date}.{pdf|docx|xlsx}`. Excel is disabled when `!scanHasTables(scan)`, with a note: "No tables found. Excel needs Cloud processing and a page with a table."
- **History:** the list from `listScans`, where each row offers open (loads the preview and exports), export, or delete after a confirm.

- [ ] **Step 1: Build the screens.**
- [ ] **Step 2: Run `npm test && npm run build`.** Expected: all tests PASS, and the static export builds.
- [ ] **Step 3: Manual end-to-end check on the computer with basic processing (no key):** a class schedule photo and a two-column handout each export PDF and Word. The PDF text can be searched in Chrome, and the Word file opens in Word or LibreOffice with its headings. Excel is disabled with the note.
- [ ] **Step 4: Manual end-to-end check on the phone over Wi-Fi:**
  - the camera opens from "Add page";
  - a 3-page scan reads and all three downloads work;
  - the history survives a reload.
  - If a browser API refuses plain http on the LAN address, switch the dev script to `next dev --experimental-https -H 0.0.0.0` and record that in the README.
- [ ] **Step 5 (once an Azure key exists): Manual check with cloud processing.**
  - The table photo produces an Excel file with merged header cells and numbers stored as numbers.
  - Stopping the API server shows the network message and the Basic fallback.
- [ ] **Step 6: Commit** `feat: scan, preview, export and history screens`.
