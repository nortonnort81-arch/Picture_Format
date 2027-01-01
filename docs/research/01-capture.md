# 01 — Capture: edge detection, dewarp, crop, cleanup

Researched 2027-01-01. Primary sources only. Claims marked **unverified** could not be confirmed from a primary source.

## Summary

1. Both platforms ship a free, on-device, system-provided scanner UI: **ML Kit Document Scanner** on Android and **VisionKit `VNDocumentCameraViewController`** on iOS. Each handles edge detection, perspective correction and cropping for you.
2. ML Kit can return **JPEG pages and a PDF**. VisionKit returns **page images only**, so on iOS you have to build the PDF yourself.
3. Every cross-platform wrapper (React Native/Expo and Flutter) is a thin bridge over those two native scanners. None of them runs in Expo Go; Expo needs a development build.
4. **OpenCV** (Apache-2.0) is the do-it-yourself route for a custom camera UI, custom binarization/shadow removal or a fallback. It's more work, and it's the only option that gives full control over cleanup.
5. Recommendation: start with a native-scanner wrapper (`react-native-document-scanner-plugin` for Expo, or `flutter_doc_scanner`/`cunning_document_scanner` for Flutter). Add OpenCV post-processing only if OCR quality needs it.

## Options table

| Option | Platforms | Offline | Licence / cost | Output | Maturity |
|---|---|---|---|---|---|
| ML Kit Document Scanner | Android API 21+, ≥1.7 GB RAM | Yes, on-device (models delivered by Play services) | Google ML Kit terms; no pricing published (cost **unverified**, no fee found) | JPEG per page and/or PDF | GA artifact `play-services-mlkit-document-scanner:16.0.0` |
| VisionKit `VNDocumentCameraViewController` | iOS/iPadOS 13+, Mac Catalyst 13.1, visionOS 1 | Yes, on-device (**partly unverified**, see details) | Part of the OS, free | Page images (`VNDocumentCameraScan`); no PDF | System framework since iOS 13 |
| Vision `VNDetectDocumentSegmentationRequest` / `DetectDocumentSegmentationRequest` | iOS 15+ / iOS 18+ (Swift API) | Yes | OS, free | 4 corner points and a mask; **no** rectification | System framework |
| OpenCV (DIY) | All | Yes | Apache-2.0 | Whatever you build | Very mature |
| `react-native-document-scanner-plugin` (RN/Expo) | iOS + Android | Yes | MIT | Image paths or base64; no PDF | v2.0.4, 470★, last push 2026-01-02 |
| `@dariyd/react-native-document-scanner` (RN) | iOS 13+, Android 21+ | Yes | Apache-2.0 per LICENSE (README says MIT) | Images; PDF on Android only | 43★, push 2026-10-27 |
| `expo-document-scanner` (Nitro) | iOS 13+, Android 24+ | Yes | MIT | Images; PDF on Android only | v1.0.0 (2026-10-27), 8★, new |
| `@infinitered/react-native-mlkit-document-scanner` (Expo module) | **Android only** | Yes | MIT (npm) | ML Kit JPEG/PDF | v5.0.0, monorepo 456★ |
| `react-native-fast-opencv` | iOS + Android (New Arch) | Yes | MIT | OpenCV primitives | V1 (Jul 2026), 259★ |
| `google_mlkit_document_scanner` (Flutter) | **Android only** (beta) | Yes | MIT | JPEG/PDF | v0.7.2 |
| `flutter_doc_scanner` (Flutter) | iOS + Android | Yes | MIT | JPEG and PDF | v0.0.21, 167 likes |
| `cunning_document_scanner` (Flutter) | iOS 13+, Android 24+ | Yes | MIT | Images and/or PDF | v3.1.0, 275 likes |
| `opencv_dart` (Flutter) | Android, iOS, desktop | Yes | Apache-2.0 | OpenCV primitives (FFI) | v2.3.3, 139 likes |

## Details per option

### Google ML Kit Document Scanner (Android)
- "The entire document scanner flow operates on-device." Google Play services supplies the UI, models and logic, so the app grows by only about 300 KB. Users may have to wait for that download before the first scan. — https://developers.google.com/ml-kit/vision/doc-scanner, https://developers.google.com/ml-kit/vision/doc-scanner/android
- Features: automatic capture, edge detection for cropping, auto-rotation, crop/reorder/rotate, filters (grayscale, auto-enhance), shadow and stain removal, and ML removal of fingers (full mode). — https://developers.google.com/ml-kit/vision/doc-scanner
- Modes: `SCANNER_MODE_BASE`, `SCANNER_MODE_BASE_WITH_FILTER`, `SCANNER_MODE_FULL` (the default). Result formats: `RESULT_FORMAT_JPEG` (the default) and `RESULT_FORMAT_PDF`. Other options: `setPageLimit`, and `setGalleryImportAllowed` (default true). — https://developers.google.com/android/reference/com/google/mlkit/vision/documentscanner/GmsDocumentScannerOptions.Builder
- Requirements: API 21+ and at least 1.7 GB RAM. Below that the scanner throws `MlKitException` `UNSUPPORTED`. — https://developers.google.com/ml-kit/vision/doc-scanner/android
- The app needs no camera permission, because the scanner uses the one Play services holds. — https://developers.google.com/ml-kit/vision/doc-scanner
- Data: "ML Kit does not send that data and the resultant outputs to Google servers", although it does send usage and performance metrics. — https://developers.google.com/ml-kit/terms
- It depends on Google Play services, so it won't work on devices without Google services (e.g. Huawei). `cunning_document_scanner` claims a built-in fallback for that case. — https://pub.dev/packages/cunning_document_scanner
- **Unverified:** an explicit "free" statement. The terms page publishes no pricing.
- iOS: ML Kit has no document scanner for iOS. — https://docs.infinite.red/react-native-mlkit/document-scanner, https://pub.dev/packages/google_mlkit_document_scanner

### Apple VisionKit `VNDocumentCameraViewController` (iOS)
- "Presents UI for a camera pass-through that helps people scan physical documents." Available on iOS/iPadOS 13.0, Mac Catalyst 13.1 and visionOS 1.0. The scan "includes images, by page number", and the docs suggest your app can export those pages to PDF, which means you build the PDF yourself. — https://developer.apple.com/tutorials/data/documentation/visionkit/vndocumentcameraviewcontroller.json
- Returned images are already cropped and perspective-corrected. Every wrapper below passes them through as final page images; this is confirmed in the wrapper source `DocScanner.swift` of https://github.com/WebsiteBeaver/ios-document-scanner.
- **Unverified from Apple's docs:** an explicit statement that processing is on-device, and the exact built-in filter set (colour, grayscale, B&W). The HTML docs render client-side and the JSON summary doesn't cover either point.

### Apple Vision document segmentation (iOS, DIY pipeline)
- `VNDetectDocumentSegmentationRequest` (iOS 15+, macOS 12+) returns `[VNRectangleObservation]`, the four corner points of the document quadrilateral, plus a saliency mask. — https://developer.apple.com/tutorials/data/documentation/vision/vndetectdocumentsegmentationrequest.json
- The Swift-native `DetectDocumentSegmentationRequest` (iOS 18+, macOS 15+) returns `DetectedDocumentObservation`. — https://developer.apple.com/tutorials/data/documentation/vision/detectdocumentsegmentationrequest.json
- It only detects the document. You would do the perspective correction yourself, e.g. with Core Image `CIPerspectiveCorrection` (**unverified:** I could not fetch the Core Image doc). Use this only if you want your own camera UI on iOS.

### OpenCV (DIY, both platforms)
- Licence: Apache-2.0. — https://github.com/opencv/opencv/blob/4.x/LICENSE
- The classic pipeline: grayscale, blur, Canny, `findContours`, approximate the largest quadrilateral, `getPerspectiveTransform` and `warpPerspective`, then `adaptiveThreshold` for binarization, or background division for shadow removal. (**Unverified here:** the docs.opencv.org pages returned 403. These are standard `imgproc` functions.)
- React Native: `react-native-fast-opencv` is a JSI port that runs in VisionCamera frame processors. It supports the New Architecture only and exposes only selected functions. MIT licence, 259★, last push 2026-12-14. — https://github.com/lukaszkurantdev/react-native-fast-opencv
- Flutter: `opencv_dart` provides dart:ffi bindings with prebuilt binaries for Android and iOS. It needs Dart 3.10 / Flutter 3.38+, and you can cut binary size with module include/exclude. Apache-2.0. — https://pub.dev/packages/opencv_dart
- Cost: you own edge cases such as glare, curved pages, low contrast and the capture UX. Only worth it if the native scanners' cleanup isn't good enough for OCR.

### React Native / Expo wrappers
- **`react-native-document-scanner-plugin`**: Android (ML Kit `play-services-mlkit-document-scanner:16.0.0`, per `android/build.gradle`) and iOS (VisionKit, via the submodule https://github.com/WebsiteBeaver/ios-document-scanner). It has an Expo config plugin, and the README says "This plugin doesn't run in Expo Go". Options: `croppedImageQuality`, `maxNumDocuments` (Android), `responseType` (path or base64). It doesn't mention PDF or scanner mode. MIT, v2.0.4, 470★, 49 open issues, last push 2026-01-02. — https://github.com/websitebeaver/react-native-document-scanner-plugin
- **`@dariyd/react-native-document-scanner`**: VisionKit and ML Kit. Exposes the ML Kit modes `base`, `base_with_filter` and `full`. `includePdf` works on Android only. Requires RN 0.77.3+. The licence conflicts (LICENSE says Apache-2.0, README says MIT), and the README doesn't mention Expo. — https://github.com/dariyd/react-native-document-scanner
- **`expo-document-scanner`**: a Nitro module (New Architecture only, `react-native-nitro-modules` ^0.37). Uses VisionKit and ML Kit. Requires iOS 13 and Android 24, with PDF on Android only. MIT, v1.0.0 published 2026-10-27, 8★, so it's very new. — https://registry.npmjs.org/expo-document-scanner, https://github.com/DineshKachhot/expo-document-scanner
- **`@infinitered/react-native-mlkit-document-scanner`**: an Expo module that wraps ML Kit (page limit, gallery, result formats). **Android only.** MIT on npm, v5.0.0; the repo has no LICENSE detected by GitHub. — https://docs.infinite.red/react-native-mlkit/document-scanner, https://registry.npmjs.org/@infinitered/react-native-mlkit-document-scanner/latest
- Expo Go can't load custom native code, so a development build is required. — https://docs.expo.dev/develop/development-builds/introduction/

### Flutter wrappers
- **`flutter_doc_scanner`**: ML Kit on Android and VisionKit on iOS. Returns PDF and JPEG, with a page limit. MIT, v0.0.21, 167 likes, verified publisher. **Unverified:** whether PDF output works on iOS or is generated only by ML Kit. — https://pub.dev/packages/flutter_doc_scanner
- **`cunning_document_scanner`**: ML Kit with a fallback when Play services is missing, plus Vision and VisionKit on iOS. Outputs images, a PDF, or both. Requires Android 24 / iOS 13. MIT, v3.1.0, 275 likes. — https://pub.dev/packages/cunning_document_scanner
- **`google_mlkit_document_scanner`**: **Android only**, beta. Modes full/filter/base, JPEG/PDF. MIT, v0.7.2. — https://pub.dev/packages/google_mlkit_document_scanner

## Recommendation

**Expo / React Native:** use **`react-native-document-scanner-plugin`** in an Expo development build. It's the most adopted wrapper (470★), has an Expo config plugin, MIT licence, and covers both platforms with the native scanners. It returns images, which suits us: OCR and layout analysis run on the images, and we generate PDF/DOCX/XLSX from those results anyway, so we don't need the scanner's own PDF. Two drawbacks: there's no ML Kit mode option and no activity since 2026-01. If we need the ML Kit `full` mode or filters, switch to `@dariyd/react-native-document-scanner`. If we need extra cleanup before OCR (binarization, shadow removal), add `react-native-fast-opencv` as a post-processing step.

**Flutter:** `cunning_document_scanner` is the most liked and includes a fallback for devices without Play services. `flutter_doc_scanner` is the alternative. Add `opencv_dart` for custom cleanup.

Neither stack has an advantage at the capture step, because both wrap the same two native scanners. Choose the framework on other grounds (OCR, DOCX/XLSX generation, team skills).

## Open questions
- Does VisionKit's built-in enhancement (and ML Kit `full` mode) give OCR good enough to preserve the layout, or do we need our own binarization? This needs testing on real photos.
- Should we reduce quality by using the ML Kit `base_with_filter` mode? Is the ML-based "clean" ever destructive to content such as stamps or signatures?
- Which devices lack Google Play services (e.g. Huawei) or have less than 1.7 GB RAM in our target market? Do we need an OpenCV fallback for them?
- Is ML Kit free at any volume? No pricing was found, so confirm with Google.
- Does any wrapper expose the iOS VisionKit filter choice, or the raw uncropped image for re-cropping?
- Should gallery import of existing photos go through the scanner (ML Kit allows it; VisionKit doesn't **unverified**) or through an OpenCV path?
