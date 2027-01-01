# Research: photo → PDF / DOCX / Excel, keeping the layout

Researched 2027-01-01 from primary sources (official docs, repos, pricing pages). Each file cites its sources and marks claims it could not confirm as unverified. Nothing here has been tested on a device yet.

| File | Topic |
|------|-------|
| [01-capture.md](01-capture.md) | Edge detection, perspective correction, cleanup on the phone |
| [02-ocr-layout.md](02-ocr-layout.md) | OCR engines and which ones return layout |
| [03-tables-excel.md](03-tables-excel.md) | Table recognition and writing .xlsx |
| [04-pdf-docx-output.md](04-pdf-docx-output.md) | Building layout-faithful PDF and DOCX |
| [05-web-app.md](05-web-app.md) | Web app first: browser capture, free "basic" processing path, export libs in browser/Node, Stripe trials |
| [06-tesseract-vs-paddle.md](06-tesseract-vs-paddle.md) | Tesseract / Tesseract.js vs PaddleOCR (PP-OCRv6, PP-StructureV3, VL, PaddleOCR.js) for the free path: layout, benchmarks, photo robustness, cost per 1,000 pages, spike plan |
| [07-capacitor.md](07-capacitor.md) | Capacitor for the v2 Android app: vs Cordova/React Native/TWA, GitHub Actions builds, Next.js static export, ML Kit scanner plugin, Play Billing |
| [08-philippine-payments.md](08-philippine-payments.md) | Selling Premium in PHP: Stripe (not in PH), PayMongo / Xendit / Maya / Dragonpay / Paddle subscriptions, GCash limits, Google Play fees and PH payment methods, 12% VAT, shared entitlement model |
| [09-privacy-azure.md](09-privacy-azure.md) | Privacy for the cloud path: Azure Document Intelligence 24h retention and Delete Analyze Result, Southeast Asia region, Philippine DPA (RA 10173) / IRR / NPC Circular 2022-04: consent, notice, processor contract, 72h breach notice, registration |

## Proposed pipeline

1. **Capture (on device):** native scanner via `react-native-document-scanner-plugin`, which uses ML Kit on Android and VisionKit on iOS. It returns cropped, straightened page images. It needs an Expo dev build, not Expo Go. The capture step does not favour React Native or Flutter.
2. **Layout recognition (cloud, via our backend):** Azure Document Intelligence `prebuilt-layout`, about $0.01/page. It returns paragraphs, headings, reading order and tables with row/column spans. AWS Textract is the like-for-like alternative.
3. **One internal page model:** blocks, lines, words and tables, each with a bounding box. Every exporter reads from this model, so the recognizer can be swapped without touching the exporters.
4. **Exporters:**
   - **PDF:** the original photo with an invisible OCR text layer. The look matches the original exactly, and the text can be searched. Use `pdf-lib`, either on the device or on the backend.
   - **DOCX:** the `docx` library. *Editable* mode is the default: flowing styled paragraphs and real tables. An optional *Exact* mode places text frames where each block sat on the page.
   - **Excel:** the grid, merged cells, header row, column widths from the cell boxes, and numbers typed as numbers. Use XlsxWriter/openpyxl on the backend, or ExcelJS on the device.
5. **Review screen:** highlight low-confidence words and cells so the user can fix them before exporting.
6. **Fallbacks:**
   - **Offline:** ML Kit text recognition on the device, for plain-text export.
   - **Hard pages:** a vision LLM (Claude or Gemini) returning a JSON layout for handwritten or low-confidence pages, with the result checked in code.

## What "keeping the format" can and cannot mean

- **Can:** PDF looks identical. DOCX keeps headings, paragraphs, lists, tables and the rough position of each block. Excel keeps the grid, merges and headers.
- **Cannot without extra work:**
  - No recognizer returns cell borders, fills or colours.
  - Font size, bold and italic come only from the Azure and Google paid add-ons.
  - Fonts are approximated, not identified.

## Decisions needed

1. **Privacy:** is it acceptable to send document photos to a cloud service? This decides the whole architecture.
2. **Offline:** is full-quality export needed without a connection? If so, iOS 26's `RecognizeDocumentsRequest` helps on iOS only, and Android would need far more on-device work.
3. **Priority:** which of text documents, tables or handwriting matters most.

## Biggest risks / spikes to run first

- Whether `docx` and ExcelJS run under React Native/Hermes. If they don't, export moves to the backend.
- `pdf-lib`'s last release was in 2021. Pin the version.
- Engine accuracy on *our* documents: collect 20–50 real phone photos and compare Azure, Textract and a vision LLM.
