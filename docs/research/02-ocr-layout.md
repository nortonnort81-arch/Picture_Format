# 02 — OCR and layout analysis engines

Research date: 2027-01-01. Primary sources only; each claim has a link. **[unverified]** marks anything I could not confirm in an official source.

## Summary

1. On-device engines (ML Kit, Apple `VNRecognizeTextRequest`, Tesseract) give you text plus boxes for blocks/lines/words. They do not give headings, tables or reading order. We would have to rebuild layout from the geometry ourselves.
2. Apple's `RecognizeDocumentsRequest` (iOS 26+) is the only on-device OS API that returns paragraphs, lists and **tables**. It only runs on iOS 26+, and there is no Android equivalent.
3. Cloud layout APIs (Azure prebuilt-layout, Google Layout Parser / Enterprise OCR, AWS Textract LAYOUT+TABLES) return titles, section headings, paragraphs, tables with cells, reading order and handwriting. They cost about $0.01–0.015 per page.
4. Google Enterprise OCR's font-style add-on and Azure's font/style add-on are the only options here that return **font size, bold, italic and colour**, which we need to keep the look of the original in DOCX.
5. Recommendation: use a cloud layout API for the export step (Azure prebuilt-layout is the best single fit: markdown output, tables, handwriting in 12 languages). Use ML Kit on the device only for live preview and offline text. Test a vision LLM as a fallback for hard pages.

## Comparison table

| Engine | Layout returned | Tables | Font style | Handwriting | Languages | Where it runs | Price / page | Licence | RN / Flutter |
|---|---|---|---|---|---|---|---|---|---|
| Google ML Kit Text Recognition v2 | block → line → element → symbol, boxes, corner points, rotation, confidence, language | No | No | Not documented | Latin, Chinese, Devanagari, Japanese, Korean | On device | Free [unverified: no price page; terms do not mention fees] | Google APIs ToS | Flutter `google_mlkit_text_recognition` (community); RN `@react-native-ml-kit/text-recognition` (MIT, community) |
| Apple Vision `VNRecognizeTextRequest` | Text observations (lines) with boxes; fast/accurate levels | No | No | Not documented | `supportedRecognitionLanguages()` at runtime | On device, iOS 13+ | Free (OS API) | Apple SDK | Native module needed [unverified: no official RN/Flutter binding] |
| Apple Vision `RecognizeDocumentsRequest` | words, lines, paragraphs, lists, barcodes | **Yes** | No | Not documented | `supportedRecognitionLanguages` | On device, **iOS 26+** | Free (OS API) | Apple SDK | Native Swift module needed |
| Tesseract 5 | hOCR, ALTO, PAGE, TSV (page/block/par/line/word + boxes) | No | No | Poor ("won't work very well") | 100+ | On device / server | Free | Apache-2.0 | [unverified] community wrappers only |
| PaddleOCR 3.x / PP-StructureV3 / PaddleOCR-VL | Layout regions, reading order, headings, table cells with coordinates; JSON/Markdown | **Yes** | No | PaddleOCR-VL says it handles handwriting | 100+ (VL: 111) | Server; only PP-OCR text models are documented on mobile | Free (self-host) | Apache-2.0 | Android demo via Paddle-Lite; Flutter wrapper is third-party |
| Google Document AI Enterprise OCR | blocks, paragraphs, lines, tokens, boxes, reading order | No (use Layout/Form Parser) | **Yes** (add-on: size, weight, bold, italic, underline, colour) | Yes (48 of 60 languages) | 60 in table | Cloud | $1.50/1k pages (first 1k free); add-ons $6/1k [unit assumed] | Commercial | REST from a backend |
| Google Document AI Layout Parser | paragraph, title, heading, header/footer, table, figure; tree | **Yes** | No | same list as OCR | 60 | Cloud | $10/1k [unit assumed] | Commercial | REST from a backend |
| Azure Document Intelligence prebuilt-layout | paragraphs with roles (title, sectionHeading, pageHeader/Footer…), sections, tables, figures, selection marks, **Markdown output**, reading order | **Yes** | **Yes** (add-on) | Yes, 12 languages | ~300 printed | Cloud (also disconnected containers) | $10/1k pages (S0) | Commercial | REST / SDK from a backend |
| AWS Textract AnalyzeDocument LAYOUT+TABLES | LAYOUT_TITLE/HEADER/FOOTER/SECTION_HEADER/TEXT/LIST/TABLE/FIGURE/KEY_VALUE/PAGE_NUMBER, reading order incl. columns | **Yes** | No | English only | 40+ | Cloud | Tables $0.015 (Layout free with Tables) | Commercial | REST / SDK from a backend |
| Vision LLM (Claude, Gemini) | Whatever you ask for: HTML/Markdown/JSON; boxes are approximate | Yes (prompted) | Prompted, not measured | Yes [unverified: no official accuracy figures] | Broad | Cloud | Claude: ~⌈w/28⌉×⌈h/28⌉ tokens × model price; Gemini: ~560 tokens/page default | Commercial | REST from a backend |

## Details per engine

### Google ML Kit Text Recognition v2 (on device)
- Splits text into blocks, lines, elements and symbols. Each one has a bounding box, corner points, rotation, confidence and recognised language. https://developers.google.com/ml-kit/vision/text-recognition/v2
- Scripts: Chinese, Devanagari, Japanese, Korean, Latin. Same link.
- The docs say nothing about handwriting. Recognising handwriting from a photo is not documented (Digital Ink is a separate stroke-based API).
- Processing "fully happens on-device"; data is not sent to Google. https://developers.google.com/ml-kit/terms
- Model size: unbundled via Play services about 260 KB; bundled about 4 MB per script per architecture. Text needs at least 16×16 px per character; a letter-size page may need 720×1280. https://developers.google.com/ml-kit/vision/text-recognition/v2/android
- Price: no price page found; assumed free **[unverified]**.
- Flutter: `google_mlkit_text_recognition` 1.0.3, not maintained by Google. On iOS, line `confidence`/`angle` are null, and only Latin works on iOS. iOS 15+ minimum. https://pub.dev/packages/google_mlkit_text_recognition
- React Native: `react-native-ml-kit` (MIT) has a text-recognition module for Android and iOS. The docs say nothing about Expo support **[unverified: needs an Expo dev build]**. https://github.com/a7medev/react-native-ml-kit
- For layout: no headings, tables or reading order. We would have to infer columns and tables from the boxes ourselves.

### Apple Vision
- `VNRecognizeTextRequest` (iOS 13+) returns `VNRecognizedTextObservation` results. It has fast/accurate recognition levels, language correction, automatic language detection, custom words and `supportedRecognitionLanguages()`. https://developer.apple.com/documentation/vision/vnrecognizetextrequest.md
- `RecognizeDocumentsRequest` (iOS/iPadOS/macOS 26.0+) "scan[s] an image of a document and provide[s] information about its structure". It returns `DocumentObservation`, grouped by words, lines or paragraphs, with tables and lists. https://developer.apple.com/documentation/vision/recognizedocumentsrequest.md
- Each `DocumentObservation.Container` holds text, lists, barcodes and tables. https://developer.apple.com/documentation/vision/documentobservation.md. Apple also has a guide for reading tables: https://developer.apple.com/documentation/vision/recognize-tables-within-a-document.md (WWDC25 session 272: https://developer.apple.com/videos/play/wwdc2025/272/)
- Neither API's docs mention handwriting or font style **[unverified]**.
- It is a Swift-only API, so React Native/Flutter would need a custom native module. iOS only.

### Tesseract 5
- Apache-2.0. Outputs plain text, hOCR, PDF, text-only PDF, TSV, ALTO and PAGE. Supports 100+ languages. https://github.com/tesseract-ocr/tesseract
- Handwriting: "it won't work very well, as Tesseract is designed for printed text." https://tesseract-ocr.github.io/tessdoc/FAQ.html
- hOCR/ALTO give page/area/paragraph/line/word boxes **[unverified in this pass; that is the format's known structure]**. No tables, no headings.
- Mobile wrappers for RN/Flutter are community projects **[unverified]**. Accuracy on phone photos depends heavily on preprocessing (same FAQ).

### PaddleOCR / PP-StructureV3 / PaddleOCR-VL
- Apache-2.0. PP-StructureV3 and PaddleOCR-VL turn images and PDFs into JSON/Markdown. They give layout regions (PP-DocLayoutV4), reading order, hierarchical headings, cross-page table merging and table-cell coordinates. 100+ languages (VL-1.5: 111). PaddleOCR-VL says it handles handwriting. https://github.com/PaddlePaddle/PaddleOCR
- On device: the documented mobile path covers the PP-OCR text models (v3/v4/v5 mobile, CPU) through Paddle-Lite on Android. https://paddlepaddle.github.io/PaddleX/3.0/en/pipeline_deploy/on_device_deployment.html and the legacy Android demo https://paddlepaddle.github.io/PaddleOCR/main/en/infer_deploy/android_demo.html. I found no official mobile path for PP-Structure/VL **[unverified]**. In practice these would be self-hosted on a server (needs a GPU box).
- Third-party Flutter wrapper (PP-OCRv2/v3, arm64 devices only): https://pub.dev/documentation/flutter_paddle_ocr/latest/

### Google Document AI
- **Enterprise Document OCR**: blocks, paragraphs, lines, words, optional symbols, normalised boxes, reading order, detected languages. Handwriting detected by default. Add-ons: **font style** (per-word size, weight, bold, italic, underline, handwritten flag, text and background colour), math OCR (LaTeX), checkboxes. Accepts PDF, GIF, TIFF, JPEG, PNG, BMP, WebP. https://docs.cloud.google.com/document-ai/docs/enterprise-document-ocr
- **Layout Parser**: for PDF it returns paragraph, table, title, heading, page header/footer and figure, as a `DocumentLayout` tree. Online limit: 20 MB, 15 pages. The docs don't say whether it returns bounding boxes **[unverified]**. https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk. JPEG/PNG are listed Document AI file types https://docs.cloud.google.com/document-ai/docs/file-types. Whether Layout Parser accepts images directly is not stated **[unverified; may need to wrap the photo in a PDF]**.
- Languages: the table lists 60 (the heading says "200+"). Handwriting works for 48; not for Hebrew, Thai, Tamil and others. Layout Parser uses the same list. https://docs.cloud.google.com/document-ai/docs/languages
- Pricing: Enterprise OCR is free for the first 1,000 pages, then $1.50 per 1,000 (to 5M); OCR add-ons $6; Layout Parser $10; Form Parser $30 per 1,000. The unit for add-ons and Layout Parser is not printed on the page **[assumed per 1,000 pages]**. https://cloud.google.com/document-ai/pricing

### Azure AI Document Intelligence — prebuilt-layout (v4.0 GA)
- Returns text, tables, selection marks, figures and paragraphs with roles (`title`, `sectionHeading`, `pageHeader`, `pageFooter`, …). It nests sections and subsections. `outputContentFormat=markdown` gives Markdown directly. `readingOrder=natural` is Latin-only. https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout
- Flags handwritten lines (`styles.isHandwritten`). The font/style add-on adds font properties. Same link.
- Limits: 500 MB (S0) / 4 MB (F0); free tier only processes the first 2 pages. Same link.
- Languages: about 300 printed languages; handwriting in English, Chinese Simplified, French, German, Italian, Japanese, Korean, Portuguese, Spanish, Russian, Thai, Arabic. https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/language-support/ocr
- Pricing (US East retail API): Read $1.50 per 1,000 pages ($0.60 after the tier minimum); Layout/prebuilt $10 per 1,000 pages. The public pricing page would not show numbers. https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Foundry%20Tools%27%20and%20armRegionName%20eq%20%27eastus%27%20and%20contains(productName,%27Document%27). F0 free tier exists (https://azure.microsoft.com/en-us/pricing/details/ai-document-intelligence/). Price of the font add-on not checked **[unverified]**.

### AWS Textract — AnalyzeDocument (LAYOUT, TABLES)
- Layout block types: `LAYOUT_TITLE`, `LAYOUT_HEADER`, `LAYOUT_FOOTER`, `LAYOUT_SECTION_HEADER`, `LAYOUT_PAGE_NUMBER`, `LAYOUT_LIST`, `LAYOUT_FIGURE`, `LAYOUT_TABLE`, `LAYOUT_KEY_VALUE`, `LAYOUT_TEXT`. Each has a box and links to its child LINEs. Results come in reading order, column by column. https://docs.aws.amazon.com/textract/latest/dg/layoutresponse.html
- Accepts JPEG, PNG, PDF, TIFF; sync 10 MB / 1 page. 40+ languages; **handwriting English only**; text must be at least 15 px tall. https://docs.aws.amazon.com/textract/latest/dg/limits-document.html
- Pricing (US West Oregon, first 1M pages): DetectDocumentText $0.0015; Tables $0.015; Forms $0.05; "Layout is available for free when used with the Tables feature." Free tier: 3 months, 100 AnalyzeDocument pages a month. Price of Layout alone is not printed **[unverified]**. https://aws.amazon.com/textract/pricing/
- No font-style output.

### Vision LLMs (Claude, Gemini)
- Claude: an image costs ⌈w/28⌉×⌈h/28⌉ visual tokens. Max is 2,576 px long edge / 4,784 tokens on 4.7+ models and 1,568 px on others. Max 8000×8000 px and 10 MB. Example: 1,000 images at 1000×1000 px cost about $1.30 on Haiku 4.5, or $5.18 on Opus 5.6. "Coordinate and localization outputs are approximate." https://platform.claude.com/docs/en/build-with-claude/vision
- Gemini: ~280/560/1,120 tokens per page (low/medium/high) on Gemini 3/4. Can "transcribe documents to formats like HTML while preserving layout"; structured output is supported. https://aistudio.google.com/docs/document-processing
- Good for: writing DOCX/HTML/XLSX-shaped output directly, messy tables, mixed handwriting. Risks: may invent text that isn't there, output varies between runs, and no per-word confidence. No official accuracy figures against OCR benchmarks **[unverified]**.

## Recommendation

- **Export path (PDF/DOCX/Excel): cloud, behind our own backend** (keeps API keys off the phone).
  - First choice: **Azure prebuilt-layout** at $0.01/page. It returns heading roles, tables and Markdown in one call, handwriting in 12 languages, and an optional font/style add-on. This maps most directly onto DOCX paragraphs/headings and Excel cells.
  - Alternative: **Google Enterprise OCR + font-style add-on** (~$0.0075/page [unit assumed]) if keeping fonts and colours matters more than headings/tables. Add Layout Parser for structure.
  - Textract is a good fit for tables/Excel but has English-only handwriting and no font info.
- **On-device: ML Kit v2** (works on both platforms, free, offline) for live preview, auto-crop checks and an offline "text only" export. On iOS 26+, `RecognizeDocumentsRequest` could later give offline tables.
- **Fallback experiment: vision LLM** for pages where the layout API does badly (complex tables, handwriting). Compare on the same test set.
- Skip Tesseract and self-hosted PaddleOCR for v1. Tesseract has weak layout and handwriting; PaddleOCR needs us to run GPU servers. Revisit PaddleOCR-VL if cloud costs or privacy become a problem.

## Open questions

1. Does Google Layout Parser accept a JPEG/PNG directly, and does it return bounding boxes? (Docs unclear.)
2. Price of Azure's font/style add-on, and whether it works on phone photos as well as on PDFs.
3. Is ML Kit Text Recognition free for commercial use at scale? No official price statement found.
4. Which languages and how much handwriting do our users need? That decides Textract (English-only handwriting) vs Azure/Google.
5. Privacy: is sending document photos to a cloud provider acceptable to users, or do we need an offline-only mode?
6. Accuracy on *phone photos* (skew, shadows) has not been benchmarked. We need a test set of 20–50 real photos run through Azure, Google, Textract and one LLM.
7. Expo: does `react-native-ml-kit` work in an Expo dev build without ejecting?
