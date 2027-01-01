# 04 — Generating layout-faithful PDF and DOCX from OCR results

Researched 2027-01-01. Primary sources only. Claims I could not confirm in a primary source are marked **[unverified]**.

## Summary

1. **PDF:** the industry-standard way to keep the look is a *searchable PDF*: the page photo stays as the visible layer and OCR text goes on top as an invisible layer (Tesseract `pdf` output, OCRmyPDF). Visually this matches the original perfectly, because the original *is* the image.
2. We can do this on-device in JS with **pdf-lib** (`drawImage` + `setTextRenderingMode(Invisible)`), driven by the word bounding boxes the OCR engine returns.
3. **DOCX:** there's no single "faithful + editable" output. Products offer a choice: ABBYY offers *Exact copy / Editable copy / Formatted text / Plain text*, and Acrobat offers *Retain Page Layout* (text boxes) vs *Retain Flowing Text*.
4. **docx** (npm, MIT, actively released) supports both ends: flowing paragraphs, styles and tables, plus absolutely positioned frames (`frame.type: "absolute"`, twips) and floating images (EMU offsets). So one JS library covers both modes.
5. **Recommendation:** PDF = image + invisible text (pdf-lib). DOCX = default "Editable" (flowing paragraphs + real tables, inferred from layout blocks), with an optional "Exact" mode (absolute frames over the page). Don't use PDF→DOCX converters (pdf2docx, LibreOffice) as the pipeline.

## PDF options

| Option | What it is | Visual fidelity | Text selectable/searchable | Editable | Source |
|---|---|---|---|---|---|
| **Searchable PDF (image + invisible text)** | Page image is visible. OCR text is drawn invisibly at each word's bounding box. | Exact (it's the photo) | Yes | No (as a PDF) | Tesseract: "creates a pdf with the image and a separate searchable text layer" — https://tesseract-ocr.github.io/tessdoc/Command-Line-Usage.html |
| OCRmyPDF's approach | Rasterizes the page, OCRs it, then "a text-only layer is rendered and sandwiched (overlaid)" on the original or rasterized page. Default renderer is `fpdf2` (supports RTL). `sandwich` uses Tesseract's text-only PDF. Default output is PDF/A-2b. | Exact | Yes | No | https://ocrmypdf.readthedocs.io/en/latest/advanced.html , https://ocrmypdf.readthedocs.io/en/latest/introduction.html |
| Note on bounding boxes | Tesseract "only provides the text and its bounding box", so the text layer is positioned by box, not by font metrics | — | — | — | https://ocrmypdf.readthedocs.io/en/latest/introduction.html |
| **Reconstructed vector PDF** | Re-typeset the text in real fonts at the detected positions, with no photo (optionally keeping cropped images/figures) | Approximate. Fonts, colours and stamps differ from the original. | Yes | Better | No primary source describes this as a product mode. It's our inference. **[unverified as common practice]** |
| HTML → PDF (expo-print) | Build HTML, then call `printToFileAsync` | Only as good as the HTML/CSS we generate | Yes | No | https://docs.expo.dev/versions/latest/sdk/print/ |

Takeaway: a searchable PDF is cheap and gives perfect fidelity. A reconstructed PDF costs more and looks worse. Skip it unless the user wants a "clean" re-typeset copy.

## DOCX strategy comparison (fidelity vs editability)

| Strategy | Fidelity | Editability | How products name it | Source |
|---|---|---|---|---|
| **Absolute positioning** (each text block in a frame/text box at its x/y, optionally over a background image) | High | Low. Text doesn't reflow, and editing is fiddly. | ABBYY **Exact copy**: "Preserves the formatting of the original document", with limited editing. Acrobat **Retain Page Layout**: "may split the text into different text box groups to retain the original design". | http://help.abbyy.com/en-us/finereader/16/user_guide/docx_settings/ , https://www.adobe.com/learn/acrobat/web/convert-pdf-retain-page-layout |
| **Flowing paragraphs + styles + real tables** (reading order, headings/bold/size, columns, tables as Word tables) | Medium. Looks close, not identical. | High | ABBYY **Editable copy**: "formatting may differ slightly from that of the original". Acrobat **Retain Flowing Text**: "prioritizes the ability for text to wrap and flow". Microsoft Lens: text, formatting and layout "are fully editable". | same as above + https://support.microsoft.com/en-us/lens/microsoft-lens-for-ios |
| **Paragraphs only** (keep font styles, drop positions/spacing) | Low | High | ABBYY **Formatted text**: "Retains paragraphs but does not retain the exact positions of objects on the page and line spacing" | http://help.abbyy.com/en-us/finereader/16/user_guide/docx_settings/ |
| **Plain text** | None | High | ABBYY **Plain text**: "Discards most formatting" | same |
| **Tables used for layout** (invisible-border grid to place blocks) | Medium | Medium | No primary product doc describes this. **[unverified]** It's a common web-era trick. Word tables can't float inline (docx docs), so it's brittle. | https://raw.githubusercontent.com/dolanmiu/docx/master/docs/usage/tables.md |

Note: Microsoft Lens, the best-known mobile reference, was retired on iOS/Android starting 9 Jan 2026. Microsoft points users to OneDrive's scanner instead (https://support.microsoft.com/en-us/lens/microsoft-lens-for-ios , https://support.microsoft.com/en-us/office/microsoft-lens-for-android-ec124207-0049-4201-afaf-b5874a8e6f2b).

## Library table

| Library | Runs where | Use for | Key facts | Source |
|---|---|---|---|---|
| **pdf-lib** | JS: Node, browser, Deno, React Native | Searchable PDF on-device | `embedJpg/embedPng` + `drawImage`. `TextRenderingMode.Invisible = 3` and exported `setTextRenderingMode` operator. Custom fonts need `@pdf-lib/fontkit`. **Risk:** last npm release 1.17.1 on 2021-11-06 (checked via registry.npmjs.org), i.e. unmaintained. | https://pdf-lib.js.org/ , https://pdf-lib.js.org/docs/api/enums/textrenderingmode , https://raw.githubusercontent.com/Hopding/pdf-lib/master/src/api/operators.ts , https://github.com/Hopding/pdf-lib |
| expo-print | Expo (iOS/Android/Web) | HTML → PDF | `printToFileAsync` writes the PDF to the cache dir. On iOS, images must be inlined as base64. Default page is Letter, 612×792. | https://docs.expo.dev/versions/latest/sdk/print/ |
| PDFKit (JS) | Node, browser | PDF generation alternative | Custom TTF/OTF/WOFF fonts and text opacity. No documented invisible render mode. **[unverified]** whether it runs in RN. | https://pdfkit.org/docs/text.html |
| Android `PdfDocument` | Native Android (API 19+) | Native PDF | Draw on each page's Canvas. It's a native module, not usable from Expo Go. | https://developer.android.com/reference/android/graphics/pdf/PdfDocument |
| iOS `UIGraphicsPDFRenderer` / PDFKit | Native iOS | Native PDF | Apple's page didn't render for the fetcher. **[unverified here]** | https://developer.apple.com/documentation/uikit/uigraphicspdfrenderer |
| OCRmyPDF | Python backend (needs Tesseract) | Server-side searchable PDF / PDF/A | fpdf2 renderer, PDF/A-2b by default | https://ocrmypdf.readthedocs.io/en/latest/advanced.html |
| ReportLab | Python backend | PDF generation | `setTextRenderMode` exists. Mode 3 (invisible) isn't shown in the user guide, though it's standard PDF. **[unverified in docs]** | https://docs.reportlab.com/reportlab/userguide/ch2_graphics/ |
| **docx** (dolanmiu) | JS: Node + browser | DOCX generation on-device | MIT. Latest 9.24.0 on 2026-12-31 (npm registry). Paragraphs, styles, tables (grid widths, rowSpan/columnSpan, borders). Text frames with `frame: {type:"absolute", position:{x,y}}` in twips, anchored to page/margin/text. Floating `ImageRun` with EMU offsets and `behindDocument`. `ShapeRun` for Word-style text boxes. **[unverified]** whether it runs in React Native without polyfills. | https://github.com/dolanmiu/docx , https://raw.githubusercontent.com/dolanmiu/docx/master/docs/usage/text-frames.md , https://raw.githubusercontent.com/dolanmiu/docx/master/docs/usage/images.md , https://raw.githubusercontent.com/dolanmiu/docx/master/docs/usage/tables.md |
| python-docx | Python backend | DOCX | Only inline pictures are supported. No floating shapes, so it's weak for Exact mode. | https://python-docx.readthedocs.io/en/latest/user/shapes.html |
| docx4j | Java backend | Full OOXML (docx/pptx/xlsx) | Apache 2.0. "if the file format supports it, you can do it". Latest 17.3.9 (21 Dec 2026). | https://www.docx4java.org/trac/docx4j |
| Pandoc | CLI backend | Markdown/HTML → DOCX | Keeps "structural elements... but not formatting details such as margin size". `--reference-doc` supplies styles. Not suited to positional fidelity. | https://pandoc.org/MANUAL.html |
| LibreOffice headless | CLI backend | HTML → DOCX | Filters exist: `HTML (StarWriter)` in, `MS Word 2007 XML` out. PDF import opens in Draw (`draw_pdf_import`), which has **no DOCX export**, so it can't do PDF→DOCX. | https://help.libreoffice.org/latest/en-US/text/shared/guide/convertfilters.html |
| pdf2docx | Python backend | PDF → DOCX | MIT. PyMuPDF + python-docx. Has section/column/table modules. **No longer actively maintained by Artifex.** Docs don't say it handles scanned/image-only PDFs. **[unverified]**, and presumably it needs a text layer first. | https://github.com/ArtifexSoftware/pdf2docx , https://pdf2docx.readthedocs.io/en/latest/ |

## Recommendation

- **One intermediate model:** pages → blocks (text/table/image) → lines → words, each with a bbox and font hints. This comes from the OCR/layout step (see the other research notes), and both exporters consume it. Don't convert PDF→DOCX.
- **PDF:** use pdf-lib on-device. Per page: `drawImage(photo)` at full page size, then draw each OCR word with `setTextRenderingMode(Invisible)`, scaled to its bbox. This is the same technique as Tesseract and OCRmyPDF. Because pdf-lib is unmaintained, pin the version. It's small and stable, but if it breaks, the backend fallback is OCRmyPDF.
- **DOCX:** use `docx` (npm) on-device.
  - **Editable (default):** paragraphs in reading order, heading/bold/size from detected styles, and detected tables as real Word tables. This matches ABBYY "Editable copy" and Acrobat "Flowing Text".
  - **Exact (optional toggle):** each block as an absolute frame at its bbox, with optional cropped images floated in place. This matches ABBYY "Exact copy" and Acrobat "Page Layout".
- Build Editable first, since it's what "soft copy" users edit. Exact is the same data emitted with positions.

## Open questions

1. Does `docx` (npm) run inside React Native/Hermes without Node polyfills (Buffer, JSZip)? Needs a spike. If it doesn't, generate on a backend.
2. Does pdf-lib's invisible text give correct selection/search in iOS Files, Android viewers and Acrobat when words are scaled by bbox width? Needs a test.
3. Fonts: do we need to embed a Unicode font for non-Latin OCR text in the invisible layer (pdf-lib standard fonts are WinAnsi only **[unverified]**)?
4. Do we want PDF/A output (archival), as OCRmyPDF does by default?
5. Is a backend allowed at all (privacy, offline)? This decides between on-device JS and OCRmyPDF/docx4j.
6. How good must font-size/bold detection be for Editable mode? That depends on the OCR engine chosen (see the OCR research notes).
