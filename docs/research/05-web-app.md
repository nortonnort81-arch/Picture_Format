# 05 — Web app first: capture, basic processing, export, billing

Research date: 2027-01-01. Primary sources only (official docs, repos, npm registry). **[unverified]** marks anything I could not confirm in an official source. Nothing here has been tested on a device. This file fills the gap left by 01–04, which assumed a native mobile app; read [02-ocr-layout.md](02-ocr-layout.md) for the engine comparison (Azure, Textract and others are not repeated here).

## Summary

1. **Capture:** a plain `<input type="file" accept="image/*" capture="environment">` opens the rear camera on Android Chrome and iOS Safari, and falls back to a file picker on desktop. That is enough for v1. A live `getUserMedia` viewfinder is only needed for live edge overlay.
2. **Edge detection / perspective correction** runs in the browser with jscanify (MIT, on OpenCV.js). The cost is a ~11–13 MB OpenCV.js download. Running the same code on the server with Node is the alternative.
3. **Basic (free) path, cheapest option:** Tesseract.js in the browser gives text with block/paragraph/line/word boxes and hOCR/TSV, at zero server cost. It does **no tables**.
4. **Basic path with tables:** self-hosted PaddleOCR PP-StructureV3 on our server returns layout regions, reading order and tables as HTML. It runs on CPU, but layout and table models are 10–20× slower than on a GPU. No official cost per page exists.
5. **Export libraries** `docx`, ExcelJS and pdf-lib all state browser **and** Node support. **Billing:** Stripe Checkout supports no-card free trials. A trial that starts "on first scan" must be started by our own code, so the web app needs sign-in.

## Capture options

| Option | What it gives | Android Chrome | iOS Safari | Desktop | Licence / size | Notes |
|---|---|---|---|---|---|---|
| `<input type="file" accept="image/*" capture="environment">` | Opens the camera app; returns a full-resolution photo file | Supported since Chrome Android 25 | Supported since iOS 10 | Not supported; "you'll likely get a typical file picker" | Platform feature, 0 KB | Simplest path; the user also gets a gallery upload for free. No live overlay. Sources: [MDN capture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture), [MDN browser-compat-data input.json](https://raw.githubusercontent.com/mdn/browser-compat-data/main/html/elements/input.json) |
| `getUserMedia({video:{facingMode:"environment"}})` + `<video>`/canvas | Live viewfinder; frames can be grabbed for live edge overlay | Supported | Supported in Safari; installed home-screen PWAs have a history of bugs (permission re-prompts, frozen stream, rotation on iPadOS 26) **[bug reports, not official docs]** | Webcam | Platform feature | HTTPS (secure context) required; `navigator.mediaDevices` is `undefined` otherwise. Needs a permission prompt. Sources: [MDN getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia), [WebKit bug 185448](https://bugs.webkit.org/show_bug.cgi?id=185448), [WebKit bug 273938](https://bugs.webkit.org/show_bug.cgi?id=273938) |
| **jscanify** (in browser) | Paper detection and highlighting, perspective ("distortion") correction, glare suppression (v1.3.0+) | Yes (canvas) | Yes (canvas) | Yes | MIT; v1.4.3 published 2026-07-20; needs OpenCV.js (~11 MB from docs.opencv.org, uncompressed) | ~1.8k stars. Also runs in Node (deps: `jsdom`, `canvas`), so the same code can run on the server. Sources: [repo](https://github.com/puffinsoft/jscanify), [npm registry](https://registry.npmjs.org/jscanify) |
| OpenCV.js directly (`@techstark/opencv-js`) | Full OpenCV: contours, `getPerspectiveTransform`, `warpPerspective`, thresholding | Yes (WASM) | Yes (WASM) | Yes | Apache-2.0; 5.0.0-release.1 published 2026-06-24; `opencv.js` 13.3 MB uncompressed | Use it if jscanify's detection is not good enough on our photos. API list from OpenCV docs not fetched (docs.opencv.org returned 403) **[unverified]**. Sources: [npm registry](https://registry.npmjs.org/@techstark/opencv-js), file size measured from jsDelivr |
| Server-side crop (Node + jscanify, or Python + OpenCV) | Same result; the phone uploads the raw photo | — | — | — | Same as above | No ~11 MB client download, but every photo must go to our server, including free users' photos. Uses server CPU. |

Sizes above are `Content-Length` of the uncompressed file; gzip/brotli transfer will be smaller **[not measured]**.

## Basic-processing options (free path after the trial)

"Fidelity" is about what each option can rebuild, not measured accuracy. No option below returns font size, bold or colour.

| Option | Where it runs | Layout returned | Tables | Cost to us | Download / hardware | Licence | Sources |
|---|---|---|---|---|---|---|---|
| **Tesseract.js 7** | User's browser (Web Worker + WASM); also Node | `text` by default. Opt-in `blocks` (JSON), `hocr`, `tsv`; v6 turned non-text outputs off by default. Tesseract's hierarchy is block → paragraph → line → word with boxes (see 02). Default PSM in Tesseract.js is `SINGLE_BLOCK`, so set auto segmentation for multi-block pages | **No** | 0 per page (runs on the user's phone) | Core WASM ~3.9 MB + `eng` model ~2–3 MB (best_int 2.95 MB gz); cached after first load. No official per-page timing; the docs advise one reused worker because "each Tesseract.js worker uses a high amount of memory" | Apache-2.0 | [repo](https://github.com/naptha/tesseract.js), [api.md](https://raw.githubusercontent.com/naptha/tesseract.js/master/docs/api.md), [performance.md](https://github.com/naptha/tesseract.js/blob/master/docs/performance.md), [npm](https://registry.npmjs.org/tesseract.js) |
| **@gutenye/ocr-browser** (PaddleOCR PP-OCRv4/v5 via ONNX Runtime Web) | User's browser; also Node, RN | Lines only: `text`, `score`, box (`top/left/width/height`) | **No** | 0 per page | Browser build ships no models; the example uses PP-OCRv4 because v5 server models are ~85 MB each | Code MIT; models Apache-2.0 | [repo](https://github.com/gutenye/ocr), [npm](https://registry.npmjs.org/@gutenye/ocr-browser) (v1.4.9, 2026-09-19) |
| ONNX Runtime Web (run our own exported models, e.g. a layout model) | Browser: `wasm` (all ops), `webgpu`/`webgl`/`webnn` (subset of ops) | Whatever the model gives | Only if we port a table model | 0 per page | ORT docs suggest running models that are too large on the server instead | MIT | [ORT web docs](https://onnxruntime.ai/docs/tutorials/web/). No maintained browser port of PP-StructureV3 or a table model found **[unverified: absence]** |
| **Tesseract 5 (native)** on our server | Server CPU | hOCR / ALTO / TSV, block → word boxes (see 02) | **No** | VM cost only; no official per-page timing **[unverified]** | CPU only | Apache-2.0 | see [02-ocr-layout.md](02-ocr-layout.md) |
| **PaddleOCR PP-StructureV3** on our server | Server, CPU or GPU (`device` defaults to GPU 0, else CPU; `cpu_threads` 10; MKL-DNN on) | Layout regions, reading order, headings; JSON and Markdown; `save_to_word()` exists | **Yes**: `table_res_list[].pred_html` (HTML table), wired/wireless table models | VM cost only. No official cost per page or end-to-end time **[unverified]** | Per-module times on a Xeon 6271C (8 threads) vs a T4 GPU: PP-DocLayout-L 503 ms vs 34 ms; OCRv5 server det 383 ms vs 90 ms; wired table cell det 403 ms vs 33 ms (model time only, excluding pre/post-processing). Lighter models (PP-DocLayout-S 18.5 ms, OCRv5 mobile det 58 ms on CPU) exist | Apache-2.0 | [PP-StructureV3 docs](https://raw.githubusercontent.com/PaddlePaddle/PaddleOCR/main/docs/version3.x/pipeline_usage/PP-StructureV3.en.md) |
| **docTR** on our server | Server; PyTorch; GPU Docker images need CUDA ≥12.2; CPU not described | Page → block → line → word with boxes; JSON and Markdown export | **Yes** (`detect_tables=True`, `to_grid()`), per README **[not tested]** | VM cost only **[unverified]** | — | Apache-2.0 | [repo](https://github.com/mindee/doctr) |

A very rough reading of the PP-StructureV3 CPU figures: the model time for the default models adds up to about 1–1.5 s per page on 8 Xeon threads before pre- and post-processing. That is an inference from per-module numbers, **not** a documented figure, so a spike must measure it.

## Export libraries: browser and Node

| Library | Latest (npm) | Licence | Browser | Node | Notes |
|---|---|---|---|---|---|
| `docx` | 9.24.0 (2026-12-31) | MIT | Yes: "Works for Node and on the Browser"; `Packer.toBlob(doc)` | Yes (`engines: node >=16`) | Actively released. [README](https://raw.githubusercontent.com/dolanmiu/docx/master/README.md), [npm](https://registry.npmjs.org/docx) |
| ExcelJS | 4.4.0 (**2023-10-19**) | MIT | Yes: two browserified bundles in `dist/` (one with core-js polyfills, one `exceljs.bare.js`) | Yes | No release for 3+ years; pin it. [README](https://raw.githubusercontent.com/exceljs/exceljs/master/README.md), [npm](https://registry.npmjs.org/exceljs) |
| pdf-lib | 1.17.1 (**2021-11-06**) | MIT | Yes: "Tested in Node, Browser, Deno, and React Native" | Yes | `embedJpg`/`embedPng` confirmed. The README does not document invisible text (render mode 3) for the OCR text layer **[unverified; needs a spike]**. [README](https://raw.githubusercontent.com/Hopding/pdf-lib/master/README.md), [npm](https://registry.npmjs.org/pdf-lib) |

This resolves the "do they run under Hermes" risk in the README for v1: in a web app all three run in the browser, so free-tier export can happen on the client with no server cost.

## Billing and accounts

- **Two trial mechanisms.** Stripe now recommends the **Trial Offer API** (API version `2026-09-30.endive`+, `billing_mode=flexible`). It does **not** work with Checkout Sessions (outside a private preview), pricing tables or Payment Links. The legacy `trial_period_days`/`trial_end` path is marked "Legacy" but works with Checkout. [Trial offers](https://docs.stripe.com/billing/subscriptions/trials), [legacy free trials](https://docs.stripe.com/billing/subscriptions/trials/free-trials)
- **No-card trial via Checkout:** `mode=subscription`, `subscription_data[trial_period_days]`, `payment_method_collection=if_required`, and `subscription_data[trial_settings][end_behavior][missing_payment_method]=cancel|pause`. The maximum trial is 730 days. [legacy free trials](https://docs.stripe.com/billing/subscriptions/trials/free-trials)
- **Events to handle:** `customer.subscription.trial_will_end` (3 days before by default), `customer.subscription.deleted` (cancel at trial end), `customer.subscription.paused`, and `customer.subscription.updated`. [Trial offers](https://docs.stripe.com/billing/subscriptions/trials)
- **Sign-in is needed.** A Stripe trial starts when the subscription is created, not on first scan. To start the trial "when the user scans their first image", our backend has to record that first scan against a user, then create the trial subscription (or track the trial in our own database). That needs an account. Stripe itself warns that no-card trials invite abuse and suggests the flow "require customers to create a user account and complete a captcha". [legacy free trials](https://docs.stripe.com/billing/subscriptions/trials/free-trials)
- The Premium gate (Azure calls) must be checked on the server, because anything done only in the browser can be bypassed. This is general practice, not from a cited source.

## Recommendation

1. **Capture:** use `<input type="file" accept="image/*" capture="environment">` plus jscanify for crop and deskew in the browser, with a manual corner-drag fallback. Load OpenCV.js lazily after the photo is taken. Add a `getUserMedia` live viewfinder later only if users need it.
2. **Premium / trial:** upload the cropped image to our backend, which calls Azure prebuilt-layout (as in README and 02).
3. **Free (basic):** run Tesseract.js in the browser. Output is a searchable PDF (photo plus text layer) and a DOCX of paragraphs. Server cost is zero and the photo never leaves the phone.
4. **Excel on the free tier:** in-browser options have no table recognition. Either make Excel a Premium-only export, or run PP-StructureV3 on a CPU server for free users. Choosing the server option needs a cost spike first.
5. **Export:** one page model, exported in the browser with `docx`, ExcelJS and pdf-lib. The same code can also run in Node if export moves to the server. Pin ExcelJS and pdf-lib.
6. **Accounts and billing:** sign-in first. Stripe Checkout with the legacy `trial_period_days` and `payment_method_collection=if_required`, started by our backend on the first scan. Enforce entitlement on the server.

## Open questions

- Does a free user get Excel? If yes, who pays for the table recognition (a server-side PP-StructureV3 cost spike)?
- What do Tesseract.js speed and memory look like on a real mid-range Android phone (e.g. 4 GB RAM) for one A4 photo? There are no official figures; measure it.
- What does PP-StructureV3 cost per page end to end on a cheap CPU VM? No official figure exists.
- Can pdf-lib write invisible text (render mode 3), or do we need raw content-stream operators?
- How long is the trial (days or number of scans)? What happens to documents already scanned when it ends?
- Will we ever ship PWA install on iOS? If so, re-check the home-screen `getUserMedia` bugs, or stay with `capture`. Android is the v1 target, so this can wait.
