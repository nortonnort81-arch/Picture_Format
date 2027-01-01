# One page model feeds every soft copy

Both processing modes write their result into one internal page model: blocks, lines, words and tables, each with a bounding box and a confidence score. The PDF, Word and Excel exporters read only from that model. We never convert one soft copy into another, such as PDF to DOCX. This keeps the recognizer swappable (Azure, Textract, Tesseract, PaddleOCR or a vision LLM) without touching the exporters. It also means a conversion step between formats can never lose layout. See `docs/research/04-pdf-docx-output.md` and `03-tables-excel.md`.
