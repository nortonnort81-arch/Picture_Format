# 06 — Tesseract vs PaddleOCR for the free "basic processing" path

Research date: 2027-01-01. Primary sources only (official repos, docs, registries, benchmark repos). **[unverified]** marks claims no primary source confirmed; **[inference]** marks my own arithmetic or reading. Nothing here has been run. This file goes deeper than [02](02-ocr-layout.md), [03](03-tables-excel.md) and [05](05-web-app.md), and does not repeat them. Premium stays on Azure.

## Summary

1. **Layout:** Tesseract returns a block → paragraph → line → word tree with boxes and confidences, but no headings, no tables and no semantic labels. PaddleOCR's text pipeline (PP-OCR) returns **lines only** (word boxes are opt-in). Its PP-StructureV3 adds labelled regions (`doc_title`, `paragraph_title`, `text`, `table`, header and footer), reading order, and HTML tables with spans. It exports JSON, Markdown, HTML, xlsx and DOCX.
2. **Accuracy (only independent numbers found):** on OmniDocBench block-level text OCR for English, the edit distance is **PaddleOCR 0.071 vs Tesseract 0.096** (lower is better). On rotated text Tesseract fails (0.969 vs 0.285). These are clean PDF pages, not photos, and the PaddleOCR version tested is the old 2.9.1.
3. **Photos:** on Real5-OmniDocBench (the same pages re-captured as photos), PP-StructureV3 drops from **84.7 on scans to 38.0 on skewed photos** and 59.3 on warped ones. PaddleOCR-VL-1.8 averages 94.7, but it needs an NVIDIA GPU. Cropping and deskewing before OCR (jscanify, see 05) is required for either engine.
4. **Browser:** both engines now have an official browser SDK. Tesseract.js 7 is WASM and Apache-2.0, but its last release was 2025-12-15 and it bundles a Tesseract based on 5.3.1. **PaddleOCR.js** (`@paddleocr/paddleocr-js` 0.4.2, 2026-06-11) runs PP-OCRv5/v6 on ONNX Runtime Web (WASM or WebGPU). It gives lines only, with no layout or tables.
5. **Recommendation:** keep **Tesseract.js in the browser** as the free path, and spike PaddleOCR.js PP-OCRv6 against it first. Server PaddleOCR (PP-StructureV3) is only worth running if free users must get Excel/tables. Its inference costs about $0.3–1.7 per 1,000 pages **[inference]**, but the VM costs $125–500 a month whether or not anyone uses it.

## Head to head

| | Tesseract 5 (native) | Tesseract.js 7 | PaddleOCR 3.8: PP-OCRv6 (text) | PaddleOCR 3.8: PP-StructureV3 | PaddleOCR-VL-1.8 |
|---|---|---|---|---|---|
| Hierarchy | page → `ocr_carea` (block) → `ocr_par` → `ocr_line` → `ocrx_word`, bbox and word confidence ([CLI docs](https://github.com/tesseract-ocr/tessdoc/blob/main/Command-Line-Usage.md)) | Same tree as `blocks` JSON ([api.md](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)) | Text lines: polygon, text, score. `return_word_box` opt-in ([OCR pipeline](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/OCR.en.md)) | Regions with `block_label`, `block_order` (reading order), bbox, plus all OCR lines ([PP-StructureV3](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/PP-StructureV3.en.md)) | Regions (PP-DocLayoutV4, quadrilateral boxes), reading order, cross-page table merge, heading re-levelling ([VL-1.8](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.en.md)) |
| Headings / columns | No labels. PSM 3 segments columns into blocks; order is Tesseract's block order **[unverified: not documented as reading order]** | Same. **Default PSM is `SINGLE_BLOCK`**, so set it to auto ([api.md](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)) | No | `doc_title`, `paragraph_title`, header/footer, multi-column reading order | Yes |
| Tables | **No.** The docs say Tesseract "has a problem" with tables without custom segmentation ([ImproveQuality](https://github.com/tesseract-ocr/tessdoc/blob/main/ImproveQuality.md#tables-recognition)) | No | No | Yes: `pred_html` with spans, wired/wireless models (details in 03) | Yes (TEDS 92.08 on Wild-OmniDocBench) |
| Output formats | txt, hOCR, searchable PDF, TSV, ALTO, PAGE ([CLI docs](https://github.com/tesseract-ocr/tessdoc/blob/main/Command-Line-Usage.md), [repo](https://github.com/tesseract-ocr/tesseract)) | text, blocks, layoutBlocks, hOCR, TSV, box, UNLV, OSD, **pdf**, binarised images; all but text are off by default since v6 ([index.d.ts](https://github.com/naptha/tesseract.js/blob/master/src/index.d.ts), [v6 notes](https://github.com/naptha/tesseract.js/releases/tag/v6.0.0)) | JSON, image | JSON, Markdown, HTML, **xlsx**, **DOCX** (`save_to_*`) ([PP-StructureV3](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/PP-StructureV3.en.md), [3.5.0 notes](https://github.com/PaddlePaddle/PaddleOCR#-recent-updates)) | Markdown, JSON, DOCX |
| Where it runs | CPU (Linux/Win/Mac) | Browser (Web Worker + WASM), Node | CPU/GPU Python; **browser via PaddleOCR.js** | CPU or GPU (GPU "recommended") | **VLM server needs an NVIDIA GPU**; the CPU image runs only the pipeline around it ([VL-1.8](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.en.md)) |
| Code licence | Apache-2.0 | Apache-2.0 | Apache-2.0 | Apache-2.0 | Apache-2.0 |
| Model licence | tessdata_best / fast: Apache-2.0 ([GitHub API](https://github.com/tesseract-ocr/tessdata_best)) | same | Apache-2.0 ([HF](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec)) | Apache-2.0 | Apache-2.0 ([HF](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)) |
| Last release | **5.5.6, 2026-12-19**; 5.5.4 and 5.5.5 in Oct/Nov ([releases](https://github.com/tesseract-ocr/tesseract/releases)) | **v7.0.0, 2025-12-15**; last commit 2026-05-17 ([releases](https://github.com/naptha/tesseract.js/releases)) | PaddleOCR **v3.8.0, 2026-12-03** ([releases](https://github.com/PaddlePaddle/PaddleOCR/releases)) | same | VL-1.8 released 2026-12-03 |

## Accuracy: what the published numbers measure

- **OmniDocBench, block-level text OCR** (independent, CVPR 2025; 1,651 **PDF pages**, not photos). Models tested: Tesseract 5.5 and PaddleOCR 2.9.1. The metric is normalised edit distance per text block (lower is better). Source: [OmniDocBench README](https://github.com/opendatalab/OmniDocBench#text-ocr-evaluation).

  | | EN | ZH | Rotate90 | Rotate270 | Horizontal |
  |---|---|---|---|---|---|
  | PaddleOCR 2.9.1 | **0.071** | 0.055 | 0.015 | 0.285 | 0.021 |
  | Tesseract 5.5 | 0.096 | 0.551 | 0.117 | 0.969 | 0.984 |

  The column labels are as published. I could not tell from the README how "Horizontal" differs from the "Normal" column **[unverified]**. For our English-only, deskewed pages the gap that matters is the EN column: about 26% fewer edit errors for Paddle. That version of Paddle predates v5 and v6.
- **OmniDocBench table recognition:** PaddleOCR scores 76.8 overall (TEDS) in the same README. Tesseract is not listed, because it has no table output.
- **PP-OCRv6 (vendor, in-house benchmark):** Print-EN recognition accuracy is medium 94.1%, small 93.3%, tiny 88.4%, against v5_server 85.1% and v5_mobile 86.0%. Print-EN detection Hmean is 93.7 / 93.6 / 92.3. The dataset is Baidu's own 15–16 categories, and the doc does not say whether they are photos or scans ([PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PP-OCRv6/PP-OCRv6.en.md)). No Tesseract comparison is included.
- **PP-StructureV3 (vendor, OmniDocBench v1.0 PDFs):** EN overall edit 0.145, text 0.058, table 0.159, reading order 0.069 ([algorithm doc](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PP-StructureV3/PP-StructureV3.en.md)). The pipeline doc warns that the default recogniser is Chinese-English and "has limited accuracy for purely English texts", so set an English rec model ([pipeline doc](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/pipeline_usage/PP-StructureV3.en.md)).
- **Tesseract (official):** the only official accuracy pages are the 1995 UNLV tests on 300-dpi bitonal scans (~98% character accuracy; [UNLV page](https://github.com/tesseract-ocr/tessdoc/blob/main/UNLV-Testing-of-Tesseract.md)) and the 2016 LSTM slides linked from [4.0 Accuracy](https://github.com/tesseract-ocr/tessdoc/blob/main/tess4/4.0-Accuracy-and-Performance.md). **No official photo benchmark exists.**

## Photo robustness

- **Real5-OmniDocBench** (Baidu-published, Apache-2.0) has 1,355 pages × 5 capture conditions = 6,775 images. Overall score (higher is better) ([dataset card](https://huggingface.co/datasets/PaddlePaddle/Real5-OmniDocBench)):

  | | Scanning | Warping | Screen photo | Illumination | Skew | Overall |
  |---|---|---|---|---|---|---|
  | PP-StructureV3 | 84.68 | 59.34 | 66.89 | 73.38 | **37.98** | 64.45 |
  | PaddleOCR-VL-1.8 (per its [usage doc](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.en.md); not yet on the card) | — | — | — | — | — | 94.67 avg |
| PaddleOCR-VL-1.6 (card) | 94.74 | 92.48 | 92.78 | 93.28 | 92.66 | 93.19 |

  Skewed pages give PP-StructureV3 a text edit distance of 0.557 and table TEDS of 44.4. The card does not say whether its orientation/unwarping modules were on **[unverified]**. Tesseract is not in this benchmark.
- **Tesseract:** the docs ask for ≥300 DPI, dark text on a light background, deskewed lines ("quality … reduces significantly if a page is too skewed"), and cropped borders. Tesseract binarises internally with Otsu, and since 5.0 also with Adaptive Otsu and Sauvola ([ImproveQuality](https://github.com/tesseract-ocr/tessdoc/blob/main/ImproveQuality.md)). Tesseract.js advises upscaling low-resolution images. OSD (orientation) needs the legacy core and language data (`legacyCore`, `legacyLang`), which are off by default ([api.md](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)). It cannot fix curvature.
- **PaddleOCR** has built-in optional pre-steps: `PP-LCNet_x1_0_doc_ori` (0/90/180/270°, 99.06% top-1, 7 MB, ~3 ms CPU) ([module](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/module_usage/doc_img_orientation_classification.en.md)) and `UVDoc` unwarping (30 MB, ~870 ms CPU in high-performance mode, CER 0.179 on DocUNet) ([module](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/module_usage/text_image_unwarping.en.md)). Both are off in the quick-start examples. PaddleOCR.js has neither.

## Where it runs, speed, weight

| Option | Download / install | Documented speed | Memory | Source |
|---|---|---|---|---|
| Tesseract.js 7 (browser) | ~15 MB "code and data" on first use, then cached; `tesseract.js-core` npm unpacked 45 MB (4 WASM variants plus a new relaxed-SIMD build; the browser picks one) | No official per-page time. v7 is "~15-35%" faster than v6 | "each … worker uses a high amount of memory"; no figure | [performance.md](https://github.com/naptha/tesseract.js/blob/master/docs/performance.md), [v7 notes](https://github.com/naptha/tesseract.js/releases/tag/v7.0.0), [npm](https://registry.npmjs.org/tesseract.js-core/7.0.0) |
| PaddleOCR.js 0.4.2 (browser) | npm unpacked 23.8 MB. Pulls onnxruntime-web and OpenCV.js (~11–13 MB, see 05). PP-OCRv6 ONNX: tiny 1.8 + 4.5 MB, small 9.9 + 21.2 MB, medium 62 + 77 MB (det + rec) | Returns `detMs/recMs/totalMs`; no published browser timings. Native ONNX Runtime on an Apple M4: v6 tiny 0.35 s, small 1.29 s per image | Not documented. Threaded WASM/WebGPU need COOP/COEP headers | [browser doc](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/inference_deployment/cross_platform/browser.en.md), [npm](https://registry.npmjs.org/@paddleocr/paddleocr-js), [v6 support commit 2026-06-11](https://github.com/PaddlePaddle/PaddleOCR/commits/main/paddleocr-js), [HF ONNX](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx) |
| Tesseract 5 (server) | Distro package. `eng` model: best 15.4 MB, fast 4.1 MB. **No official Docker image** (tessdoc lists only third-party Tesseract 4 images) | One test image on an i7-10750H, 5.0.1: best 6.2 s single-thread / 3.5 s with OpenMP; fast 2.1 s | Not documented | [Benchmarks](https://github.com/tesseract-ocr/tessdoc/blob/main/Benchmarks.md), [Docker page](https://github.com/tesseract-ocr/tessdoc/blob/main/Docker-Containers.md) |
| PP-OCRv6 (server) | `paddlepaddle` 3.3.1 CPU wheel 195 MB + `paddleocr` 3.8.0 / `paddlex` | End to end, including I/O, on a Xeon 8350C: small 0.59 s (OpenVINO), tiny 0.20 s, medium 1.40 s; A100 0.13–0.29 s | Not documented | [PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PP-OCRv6/PP-OCRv6.en.md), [PyPI](https://pypi.org/project/paddlepaddle/) |
| PP-StructureV3 (server, CPU) | as above | "lightweight" config: **3.74 s/page** on a Xeon 8350C; no-formula config 8.83 s | **Peak host RAM 13.0 GB** (lightweight) / 15.5 GB; ~970% CPU, so ~10 cores busy | [algorithm doc, pipeline benchmark](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PP-StructureV3/PP-StructureV3.en.md) |
| PP-StructureV3 (server, GPU) | Docker images from Baidu's registry; `paddlex/hps:paddlex3.8-cpu/gpu` for Triton serving | No-formula: T4 2.02 s, A10 1.03 s per page; default T4 3.70 s | T4 peak VRAM 14.3 GB (of 16) | same, [serving](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/inference_deployment/serving/serving.en.md) |
| PaddleOCR-VL-1.8 | vLLM 0.19 Docker image, NVIDIA GPU; verified on a 32 GB V100 and an A100 | Not collected here **[unverified]** | — | [VL-1.8](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.en.md) |

**Note on Tesseract.js's engine:** the `third_party/tesseract` submodule in `tesseract.js-core` v7.0.0 points at commit `2a9c1c4`. GitHub compare shows it as Tesseract **5.3.1 plus 31 WASM patches**. It lacks the 5.5.x fixes for crashes and endless loops on crafted images **[inference from git compare](https://github.com/tesseract-ocr/tesseract/compare/5.3.1...2a9c1c49c360462733c386d2a44fcd22c4e21411)**. In the browser this only hurts the user's own tab. On a server, use native 5.5.6 instead.

## Rough self-host cost per 1,000 pages **[inference]**

No vendor publishes a cost per page. Below: documented seconds per page × Azure East US Linux pay-as-you-go prices ([Azure retail prices API](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Virtual%20Machines%27%20and%20armRegionName%20eq%20%27eastus%27%20and%20armSkuName%20eq%20%27Standard_D16as_v5%27)): D4as_v5 $0.172/h, D8as_v5 $0.344/h, D16as_v5 $0.688/h, NC4as_T4_v3 $0.526/h. The benchmark CPUs are Intel Xeons, not the AMD CPUs in Dasv5, so treat these as orders of magnitude only.

| Engine | Assumed VM | Compute per 1,000 pages | VM always-on / month |
|---|---|---|---|
| Tesseract.js (browser) | user's phone | **$0** (plus CDN traffic for ~15 MB per new user) | $0 |
| Tesseract 5 server, best model, 1 page per core | D4as_v5 | 6.2 s × 1,000 / 4 cores → 0.43 h → **≈ $0.07** | ≈ $126 |
| PP-OCRv6 small server | D8as_v5 | 0.59 s × 1,000 → 0.16 h → **≈ $0.06** | ≈ $251 |
| PP-StructureV3 lightweight, CPU | D16as_v5 (needs ≥13 GB RAM) | 3.74 s × 1,000 → 1.04 h → **≈ $0.71** | ≈ $502 |
| PP-StructureV3 no-formula, T4 | NC4as_T4_v3 | 2.02 s × 1,000 → 0.56 h → **≈ $0.30** | ≈ $384 |
| Azure prebuilt-layout (Premium, for scale) | — | $10 (see 02) | $0 |

At low volume the always-on VM dominates. 1,000 free pages a month on a D16as_v5 costs about $0.50 per page.

## Recommendation for the free path

1. **Default: Tesseract.js in the browser.** It costs nothing per page, the photo stays on the phone, and it is already planned in 05. Its block → paragraph → word tree is what the DOCX "editable" mode needs. Of the browser options it is the only one that groups lines into paragraphs. Set PSM to auto, run after the jscanify crop/deskew, and upscale to ~300 DPI equivalent.
2. **Challenger: PaddleOCR.js with PP-OCRv6 tiny/small**, same place, same zero cost. It is probably more accurate on English print (OmniDocBench EN 0.071 vs 0.096 for the old Paddle, and v6 claims large gains). But it returns lines only, so we would have to group lines into paragraphs ourselves, and it is a young SDK (0.x, first release 2026-04). Choose it only if the spike shows a clear accuracy win at acceptable speed.
3. **Server Tesseract:** no real advantage over the browser version except a newer engine. Use it only as a fallback if low-end phones are too slow or run out of memory.
4. **Server PaddleOCR (PP-StructureV3 lightweight):** run it only if the product decides free users get **Excel/tables**. Budget about $0.3–0.7 of compute per 1,000 pages plus a $400–500/month box, or scale to zero. Always enable orientation and unwarping, or deskew first, given its Real5 skew score of 38. PaddleOCR-VL is a GPU-only Premium-class option, not a free-tier one.

## What a 1-day spike should measure

Use 30 real Android photos of printed English pages (10 plain text, 10 two-column or with headings, 10 with tables). Hand-type the ground truth for 10 of them. Run everything after the jscanify crop.

1. **Accuracy:** CER and WER per engine: Tesseract.js (`eng` best_int, PSM 3 vs 1); PaddleOCR.js v6 tiny / small with `lang` set for English; native Tesseract 5.5.6 as a check on the old bundled engine.
2. **Structure:** the fraction of paragraphs and column breaks reconstructed correctly from Tesseract blocks vs from Paddle lines plus our own grouping.
3. **Phone cost:** first-load download (MB, cold cache), warm time per page, peak tab memory, and whether the tab crashes on a ~4 GB RAM Android phone in Chrome. Test PaddleOCR.js on both WASM and WebGPU backends.
4. **Server table path** (only if free Excel is still in question): PP-StructureV3 lightweight on a D16as_v5. Measure seconds per page, peak RAM, and whether merged cells and headers come out right on the 10 table photos, with orientation/unwarping on vs off.
5. **Decision rule** (to agree before the spike): pick PaddleOCR.js only if WER is at least ~30% lower and warm time per page is under ~5 s on the test phone. Otherwise keep Tesseract.js.

## Open questions

- Is PaddleOCR.js's English accuracy with v6 as good in the browser as in the native benchmarks (the same ONNX models, but different pre- and post-processing)?
- Was Real5's PP-StructureV3 run with unwarping on? That decides how much our own deskew would recover.
- PaddleOCR-VL-1.8 speed and VRAM per page were not collected. They are needed only if a self-hosted Premium path is ever considered.
