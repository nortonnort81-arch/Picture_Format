# 07 — Capacitor: turning the web app into the v2 Android app

Researched 2027-01-01. Sources are the Capacitor docs source repo (`ionic-team/capacitor-docs`, which builds capacitorjs.com/docs), npm, GitHub, Ionic's blog and Chrome/Android docs. capacitorjs.com itself could not be fetched by the tool, so doc claims are cited to the same page's Markdown source on GitHub. Nothing was built or run.

## Summary

1. **Capacitor is not a GitHub tool.** It is an MIT-licensed, open-source runtime from Ionic that wraps a built web app in a native Android/iOS app (a WebView plus a JS↔native bridge and plugins). Its code lives on GitHub, like most open-source projects; that is the only link. [repo](https://github.com/ionic-team/capacitor), [npm `@capacitor/core`](https://www.npmjs.com/package/@capacitor/core)
2. **Android builds can run in GitHub Actions or any CI**, because a Capacitor Android app is an ordinary Gradle project, and `npx cap build android` produces a signed AAB/APK. Ionic's own hosted CI, **Appflow, stopped selling in Feb 2025 and ends on 31 Dec 2027**, so do not plan on it.
3. **Current version is 9.2.1** (9.0.0 released 2026-11-30; a new major roughly yearly). Capacitor 9 needs Node 24+. Android 8+ (API 26+).
4. **Fit for us is good:** Next.js works via `output: 'export'` (static files only, no server-rendered pages inside the app). An ML Kit Document Scanner plugin exists for Capacitor 9 (Android only). Camera, Filesystem and Share plugins are official. Play Billing is available through third-party plugins.
5. **Recommendation for v2:** Capacitor over React Native (RN means rewriting the UI) and over a TWA (a TWA cannot call ML Kit's native scanner). Keep v1's scanner and export flow **client-side and statically exportable** so the same code ships in the app.

## 1. What Capacitor is

- Capacitor is the Ionic team's successor to Cordova. "Both manage a Web View and provide a structured way of exposing native functionality to your web code." [Cordova and PhoneGap](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/cordova/index.md)
- It works with **any** web app; Ionic Framework (the UI kit) is not required. [FAQs](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/getting-started/faqs.md)
- Requirements for an existing app: a `package.json`, a separate folder of built web assets, and an `index.html` at its root with a `<head>` tag. `npx cap sync` copies that folder (`webDir`) into the native project. [Installation](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/getting-started/installation.md)
- Platforms: iOS 16+, Android 8+ (needs WebView/Chrome 60+), and the web. [FAQs](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/getting-started/faqs.md), [Android](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/android/index.md)

### How it compares

| Option | What ships to Play | Native APIs (e.g. ML Kit scanner) | Reuses our Next.js code |
|---|---|---|---|
| **Capacitor** | Native app; our web build bundled inside, rendered by the system WebView | Yes, via plugins or our own Kotlin code | Yes, as a static export |
| **Cordova** | Same idea, older (2008) | Yes, via Cordova plugins | Yes. Capacitor can also use most Cordova plugins. [Cordova](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/cordova/index.md), [FAQs](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/getting-started/faqs.md) |
| **React Native** | Native app whose UI is built from native components, not HTML | Yes (e.g. `react-native-document-scanner-plugin`, see README) | Only logic; the UI (React DOM/HTML/CSS) must be rewritten in RN components. [RN docs](https://github.com/facebook/react-native-website/blob/main/docs/intro-react-native-components.md) |
| **PWA** | Nothing in Play by itself; installed from the browser | Only web APIs | Yes, it *is* the web app |
| **TWA (Bubblewrap)** | Thin Android shell that opens our **live website** full-screen in the user's Chrome | No. The app "doesn't have direct access to web content"; each screen is either fully web or a native activity | Yes, with zero changes; site must pass PWA install criteria and Digital Asset Links. [TWA overview](https://developer.chrome.com/docs/android/trusted-web-activity), [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) (`@bubblewrap/cli` 1.28.1, Apache-2.0) |

Differences from Cordova worth knowing: the `android/` project is a source file you commit and edit in Android Studio (permissions go straight into `AndroidManifest.xml`), and plugins install via Gradle. [Cordova](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/cordova/index.md)

## 2. Its real relationship to GitHub

- **Open source on GitHub:** `ionic-team/capacitor`, MIT, ~17.4k stars, last push 2026-12-30 (via `gh api`). [repo](https://github.com/ionic-team/capacitor)
- **It is not a GitHub build service.** The likely mix-up is with CI: Capacitor's CI/CD guide says the web part is "commonly" built with "GitHub Actions, CircleCI, Jenkins", and that the native side needs a mobile build step. [CI/CD](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/guides/ci-cd.md)
- **Android in GitHub Actions:** the docs have no GitHub Actions recipe. But `npx cap build android` "will build the native project to create a signed AAB, APK" with keystore options on the command line, and "Capacitor can integrate with [any CI service] as Capacitor apps are just native apps". [cap build](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/cli/commands/build.md), [CI/CD](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/guides/ci-cd.md). Running it on a GitHub-hosted Ubuntu runner with the Android SDK is **unverified** here, though it is a standard Gradle build.
- **Appflow (Ionic's hosted mobile CI, live updates, store publishing)** is being shut down. Ionic, 2025-02-11: "we have discontinued new customer sales for all Ionic commercial products and services—including Ionic Appflow"; existing users keep access "through December 31, 2027". Capacitor itself "will remain free and open source". [Ionic blog](https://ionic.io/blog/important-announcement-the-future-of-ionics-commercial-products). The Capacitor docs still point to Appflow; ignore that. Third-party replacements (Capawesome Cloud, Capgo) exist; not evaluated.

## 3. Fit for this project

### Next.js

- Capacitor's docs have no official Next.js guide; they link a community template and a Capgo article. [templates](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/getting-started/templates.md), [community guides](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/guides/community.md)
- Because Capacitor bundles a folder of files, Next.js must use **static export** (`output: 'export'` → `out/`, set as `webDir`). Inference from the installation requirements above; Capgo's guide says the same (third party). [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports)
- Static export **cannot** use: Server Actions, Route Handlers that read the Request, cookies, rewrites/redirects/headers, middleware (Proxy), ISR, dynamic routes without `generateStaticParams()`, or `next/image` with the default loader. [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports)
- Pointing the app at our hosted site instead (`server.url`) is documented as "intended for use with live-reload servers. **This is not intended for use in production.**" [config reference](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/reference/config.md)
- So: the app calls our backend (cloud OCR, billing) over HTTPS as a normal API. That backend can still be Next.js route handlers deployed on the web, just not inside the app bundle.
- Reported routing caveat with exported Next.js routes in Capacitor (extensionless paths fall back to `index.html`): third-party (Capgo), **unverified**.

### Camera and document scanning

- `@capacitor/camera` 9.0.2 (MIT, official): take a photo or pick from the gallery; uses the Android Photo Picker. [Camera](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/apis/camera.md), [npm](https://www.npmjs.com/package/@capacitor/camera)
- **`@capacitor-mlkit/document-scanner` exists**: 9.0.0, Apache-2.0, by Capawesome (unofficial), "Capacitor plugin for ML Kit Document Scanner on **Android**". Plugin 9.x = Capacitor 9, "Active support". It returns scanned JPEGs and/or a PDF, with page limit and gallery import options. The ML Kit module is downloaded by Google Play services, with an API to check and install it. On Android the app may be killed while the scanner is open; the result then arrives via `@capacitor/app`'s `appRestoredResult` event, which we must handle. [README](https://github.com/capawesome-team/capacitor-mlkit/tree/main/packages/document-scanner), [npm](https://www.npmjs.com/package/@capacitor-mlkit/document-scanner)
- Same repo has `@capacitor-mlkit/text-recognition` 9.0.0 (Android and iOS), useful for the on-device fallback OCR. [npm](https://www.npmjs.com/package/@capacitor-mlkit/text-recognition)

### Saving and sharing PDF/DOCX/XLSX

- `@capacitor/filesystem` 9.0.0 (write files to the device), `@capacitor/share` 9.0.3 (share sheet; accepts `files` as paths), `@capacitor/file-viewer` 3.0.0 (open/preview files; "Not available on web"). All MIT, official. [Share](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/apis/share.md), [npm filesystem](https://www.npmjs.com/package/@capacitor/filesystem), [npm file-viewer](https://www.npmjs.com/package/@capacitor/file-viewer)
- Browser download code (`<a download>`, Blob URLs) from v1 will need a small native branch in v2: write with Filesystem, then Share or open. That the WebView ignores `<a download>` is **unverified**.

### Billing

- "Apps on Google Play that sell digital goods or subscriptions must use Google Play Billing." [Chrome docs: Play Billing in TWA](https://developer.chrome.com/docs/android/trusted-web-activity/receive-payments-play-billing). Our cloud upgrade is a digital subscription, so the Android app cannot reuse v1's Stripe checkout. (Whether Play's user-choice/alternative billing programmes apply to us is **unverified**.)
- No official Capacitor billing plugin. Options on npm: `@revenuecat/purchases-capacitor` 15.5.2 (MIT; RevenueCat is a paid SaaS above a free tier, pricing not checked), `@capgo/native-purchases` 9.0.2 (MPL-2.0), `cordova-plugin-purchase` 13.20.1 (MIT, works through Capacitor's Cordova support). [npm](https://www.npmjs.com/package/@revenuecat/purchases-capacitor), [npm](https://www.npmjs.com/package/@capgo/native-purchases), [npm](https://www.npmjs.com/package/cordova-plugin-purchase)
- The server must treat Stripe (web) and Play (Android) subscriptions as the same entitlement. The Play side needs backend purchase verification and acknowledgement within three days, or Google refunds it (stated in the TWA billing doc; it is a Play Billing rule). [Chrome docs](https://developer.chrome.com/docs/android/trusted-web-activity/receive-payments-play-billing)

### Licence, cost, maintenance

- Capacitor core and official plugins: MIT, free. [npm](https://www.npmjs.com/package/@capacitor/core). Ionic says it stays free and open source. [Ionic blog](https://ionic.io/blog/important-announcement-the-future-of-ionics-commercial-products)
- Costs come from elsewhere: Google Play developer account, optional RevenueCat, optional live-update service. Appflow is not an option after 2027.
- Release cadence (npm): 5.0 2023-05, 6.0 2024-04, 7.0 2025-01, 8.0 2025-12, **9.0 2026-11-30**, latest **9.2.1** (2027-01-01). A yearly major with a `npx cap migrate` upgrade path. [npm](https://www.npmjs.com/package/@capacitor/core?activeTab=versions), [Updating to 9.0](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/updating/9-0.md)
- Capacitor 9 requires Node 24+; Cordova runtime is now only bundled if a Cordova plugin is installed. [Updating to 9.0](https://github.com/ionic-team/capacitor-docs/blob/main/docs/main/updating/9-0.md)

## 4. Recommendation

**v2 Android: Capacitor.**
- vs **React Native:** RN gives a more native UI, but we would rewrite every screen. The scanner, the only hard native need, is covered by `@capacitor-mlkit/document-scanner`.
- vs **TWA:** cheapest to ship, but it only shows our website in Chrome. No ML Kit scanner, no on-device OCR, no offline use. It could be a stop-gap Play listing before v2, with billing via the Digital Goods API.
- Build Android in GitHub Actions ourselves (Gradle / `npx cap build android`), not Appflow.

**v1 web choices that keep Capacitor open:**
1. Build the scan → review → export flow as **client components** that run in the browser, with no Server Actions, cookies-based auth or `next/image` optimisation in those pages. Check it with `output: 'export'` in CI from the start, even if the public site is deployed with a server.
2. Talk to the backend only via a **plain HTTPS API** (route handlers on a separate origin or path), with token auth that works from a WebView (not only same-site cookies). CORS must allow the app's origin (`https://localhost` by default on Android; inferred from the `androidScheme` default `https`, **unverified**).
3. Put **capture** and **file save/share** behind small interfaces (`getPageImages()`, `saveFile(blob, name)`). Web uses `<input capture>` / download. Capacitor swaps in the ML Kit scanner and Filesystem+Share.
4. Keep **entitlement checks on the server**, keyed by user, not by Stripe, so a Play subscription can grant the same access.
5. Run export libraries (`docx`, ExcelJS, pdf-lib) in the browser, as 05-web-app.md already allows. They then run unchanged in the WebView.

## Open questions

- Does the Next.js App Router export run cleanly under Capacitor (routing, client navigation)? Needs a spike.
- Play billing route and RevenueCat cost vs a self-built plugin integration.
- The Capacitor docs site itself was not fetched; its pages should match the GitHub source cited.
