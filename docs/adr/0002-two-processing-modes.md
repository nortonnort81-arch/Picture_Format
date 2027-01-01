# Two processing modes: cloud (Azure) and basic (Tesseract in the browser)

A page can be read by **cloud processing** (Azure Document Intelligence `prebuilt-layout`) or by **basic processing** (Tesseract.js running in the browser), and the user chooses on the scan screen. Cloud processing returns real structure (headings, reading order, tables with merged cells) but costs money per page and sends the photo off the device. Basic processing is free, and the photo never leaves the device, but it returns only words, lines and paragraphs with their boxes, and no tables. We keep both because the future paid tier (Premium) is the gap between them, and the prototype has to show how big that gap is. Excel export needs cloud processing. See `docs/research/02-ocr-layout.md`, `05-web-app.md` and `06-tesseract-vs-paddle.md`.

## Consequences

- The Azure key lives only on our API server, never in the browser. Every analyze result is deleted from Azure right after it is read.
- The prototype uses the Azure free tier only. When Azure refuses a page, the app offers basic processing instead.

## Considered Options

- **Self-hosted PaddleOCR PP-StructureV3:** it has tables, but needs about 13 GB of RAM per worker on CPU and an always-on server.
- **PaddleOCR.js in the browser:** returns lines only, with no paragraphs. Worth re-testing against Tesseract.js in a spike.
