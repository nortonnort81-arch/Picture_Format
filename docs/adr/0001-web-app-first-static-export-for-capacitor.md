# Web app first, built as a static export so Capacitor can wrap it later

The first version is a web app (Next.js + TypeScript), and the Android app comes in v2. We build the web app as a static export. Scanning, processing in the browser and exporting all run client-side. The server is a plain HTTPS API that holds secrets such as the Azure key. Capacitor can then wrap the same code as the v2 Android app instead of rewriting it in React Native or Kotlin. This rules out Next.js server-only features (Server Actions, middleware, cookie-based pages) in the app. See `docs/research/05-web-app.md` and `07-capacitor.md`.

## Considered Options

- **React Native or native Kotlin first:** we planned for Android first, then chose the web to reach testers sooner.
- **Full server-rendered Next.js:** blocks Capacitor, which needs a folder of static files.
- **Trusted Web Activity for v2:** cannot use the native ML Kit scanner.
