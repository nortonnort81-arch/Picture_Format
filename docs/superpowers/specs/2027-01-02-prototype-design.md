# Picture_Format prototype: design

Status: approved in the design interview of 2027-01-01/02. Terms follow [GLOSSARY.md](../../../GLOSSARY.md). Decisions: [ADR 0001](../../adr/0001-web-app-first-static-export-for-capacitor.md), [0002](../../adr/0002-two-processing-modes.md), [0003](../../adr/0003-one-page-model-feeds-all-exports.md). Facts and options: [docs/research/](../../research/README.md).

## Intent

Students and people who have only a printed **original** need a **soft copy** (PDF, Word or Excel) that looks like the paper. Before building anything to sell, the owner wants a **working prototype** on their own computer. It should prove the whole path from photo to soft copy, and show how much better **cloud processing** is than **basic processing**. That gap is what Premium will sell later.

## Goals

- Take a photo, or upload one, of one or more **pages** of a printed English original. Together the pages make one **scan**.
- Crop and straighten each page in the browser.
- Read each page with either cloud processing (Azure) or basic processing (Tesseract.js in the browser), picked with a switch on the scan screen.
- Preview the result, with words the OCR was not sure about highlighted.
- Export one soft copy per scan:
  - **PDF:** each page photo with invisible, searchable text over it.
  - **Word (editable):** headings, paragraphs and tables as normal Word content.
  - **Excel:** one sheet per table, with the grid, merged cells and header row. Cloud processing only.
- Keep a **scan history** in the browser so a scan can be exported again.
- Works on the owner's computer, and on their Android phone over the same Wi-Fi.

## Non-goals (for the prototype)

- Accounts, sign-in, payments, Premium, the free trial, page allowances and pesos. The terms and research stay for later: [08-philippine-payments.md](../../research/08-philippine-payments.md).
- Any hosting beyond the owner's computer.
- Handwriting, and languages other than English.
- A text editor before export. Users fix things in Word or Excel.
- The "exact copy" Word style, which places blocks by x/y.
- Keeping borders, cell colours, fonts, bold or font size.
- The Android app (v2, via Capacitor, see ADR 0001).

## Anti-goals (failure even if it "works")

- The Azure key reaches the browser, or gets committed.
- A photo stays on Azure after it has been read. Delete each analyze result straight away.
- Any step that converts one soft copy into another (for example PDF to Word). Every export reads the page model (ADR 0003).
- Using Next.js server-only features, which would block the Capacitor wrap (ADR 0001).
- Cloud pages that could cost money. Free tier (F0) only.

## Constraints

- Runs locally: a Next.js static-export app plus a small local API server, both on the owner's computer.
- Azure Document Intelligence, F0 free tier, `prebuilt-layout`. The owner has no Azure account yet, so the app must work fully with basic processing alone. Cloud processing lights up once a key is set.
- When Azure refuses a page (quota used up, no key, network), the app says so and offers basic processing for that scan.
- Phone testing goes over the local Wi-Fi. A file input with `capture="environment"` opens the camera and needs no live viewfinder ([05-web-app.md](../../research/05-web-app.md)).

## Approaches

Settled in the interview and recorded in the ADRs:
- **Platform:** a web app as a static export (ADR 0001), instead of native Android first or React Native.
- **Processing:** both modes with a switch (ADR 0002), instead of cloud only (needs an account before anything works) or basic only (no tables, so no real Excel).
- **Exports:** one page model feeds every export (ADR 0003), instead of converting between formats.
- **Basic engine:** Tesseract.js, instead of PaddleOCR.js (lines only, no paragraphs) or a self-hosted PP-StructureV3 (needs 13 GB of RAM per worker) ([06](../../research/06-tesseract-vs-paddle.md)).

## Design

```text
[Scan screen]  add pages (camera or upload) · switch: Cloud | Basic
   → crop & straighten each page     (jscanify + OpenCV.js, loaded only when needed)
   → read each page
        Basic: Tesseract.js in a Web Worker → words, lines, paragraphs and blocks with boxes
        Cloud: POST page image → local API → Azure prebuilt-layout → delete result → JSON
   → convert to the page model
[Preview]  page image with recognized blocks drawn over it; low-confidence words highlighted
[Export]   PDF | Word | Excel (Excel disabled with a reason if the scan has no tables)
[History]  list of kept scans (IndexedDB): open, export again, delete
```

### Page model (the contract between readers and exporters)

Per page: the straightened image, its pixel size, and a list of **blocks** in reading order. Each block has a kind (`heading`, `paragraph` or `table`), a box and its lines. Lines hold words, and each word has text, a box and a confidence from 0 to 1. A table block holds its cells, each with row, column, row span, column span, whether it is a header, text and box. Boxes are in the page image's pixels.

- **Cloud** fills every field from Azure's `paragraphs` (with `role` for titles and headings), `tables` and `pages[].words`.
- **Basic** fills headings by a simple rule and never produces tables. *Builder's call:* for example, a line notably taller than the page's median line height counts as a heading.

### Exporters

- **PDF (pdf-lib):** one PDF page per scan page, sized to the image. The image is drawn full-page, and each word is drawn as invisible text at its box. *Spike first:* confirm that pdf-lib can write invisible text and that the text can be searched and selected in Chrome and in Android's PDF viewer ([04](../../research/04-pdf-docx-output.md)).
- **Word (`docx`):** blocks in reading order, with headings as Word headings, paragraphs as paragraphs and tables as Word tables with merged cells. A page break goes between scan pages.
- **Excel (ExcelJS):** one sheet per table. It writes the cells, merges, a bold header row, column widths in proportion to the cell boxes, and numbers or currency stored as numbers. If the scan has no tables, Excel is offered with a short explanation instead of producing an empty file.

### Local API

A small Node server on the owner's computer with one job: `POST /analyze`, which takes a page image and returns Azure's layout result. It reads `AZURE_DI_ENDPOINT` and `AZURE_DI_KEY` from a git-ignored `.env.local`, polls Azure until the analysis is done, calls Delete Analyze Result, and returns the JSON. A clear error comes back when Azure refuses the page (quota, no key, network). It also answers `GET /health` with whether a key is set, so the switch can show "Cloud (not set up)".

### Scan history

Scans, with their page images and page models, are kept in IndexedDB in that browser. Each device has its own history. Nothing is stored on any server.

### Setup for the owner

A short `docs/setup-azure.md` explains how to:
1. create a free Azure account;
2. create a Document Intelligence resource on the F0 tier, picking a region where `prebuilt-layout` is offered (Southeast Asia if it's listed, see [09](../../research/09-privacy-azure.md));
3. copy the endpoint and key into `.env.local`.

### Testing

- **Unit tests:** converting Azure JSON and Tesseract output into the page model, with saved fixtures; each exporter building a soft copy from a fixed page model, checking structure rather than pixels; the Excel merge and number handling.
- **Manual checks:** a small set of real phone photos (a class schedule, a handout, a receipt or table, a two-column page), each exported in both modes on the computer and on the phone.

## Left to the builder

- How the basic heading rule works, and how confidence thresholds are set for highlighting.
- The exact versions, pinned: jscanify, OpenCV.js, Tesseract.js, pdf-lib, docx, ExcelJS.
- How the phone reaches the dev server (LAN address; HTTPS only if a browser API turns out to require it).
- The UI look: plain and mobile-first, no design system.
- How the API server runs (plain Node or a minimal framework), as long as it needs one command to start.
