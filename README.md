# Nexus — A Quieter Browser

Nexus is a privacy-first mobile browser for Android. It opens ordinary websites
in a full-screen WebView with no feed, no account, and no analytics. History,
trails, collections, notes, downloads, search choice, and theme stay on the
device.

## Features

**Reading**

- **Discovery** — A daily editorial shelf with a website of the day, an article,
  and a developer pick, plus a ten-day archive
- **Trails** — Pages visited within ~25 minutes group into a resumable trail with
  a dot row on the home screen
- **Reader mode** — Extracts article text and strips ads, sidebars, and cookie
  banners
- **AI summary** — TL;DR and key takeaways generated on-device with TextRank and
  MMR; no article text ever leaves the phone
- **Continue reading** — Picks up where you stopped, per page

**Finding things**

- **Smart Search** — Web, AI, images, news, and video categories, each routed to
  its own provider from the catalog
- **Your web** — A grid of shortcuts to the sites you actually use
- **Search your way** — Private presets (DuckDuckGo, Brave, Startpage, Mojeek,
  Qwant, Kagi) or any custom HTTPS engine
- **Voice search and QR scanner** — Speak a query or scan a link with the camera

**Keeping things**

- **Collections and bookmarks** — Five default collections, plus JSON and HTML
  import/export
- **Web notes** — Attach a note to any page
- **Downloads** — Files land in the app sandbox, so no broad storage permission
  is needed
- **Explore tools** — Calculator, unit converter, word counter, focus timer, and
  clipboard utilities

**Browsing**

- **Five tabs** — Five pages stay warm; the sixth evicts the least-recently-used
  one
- **Private tabs** — No history, no community lookup, no ads, no cache, and
  screen capture is blocked while any private tab exists
- **Public discussions** — Optional Hacker News and Lobsters threads for the
  current article, in a native sheet
- **Share intake and deep links** — Open links and text from any app, or via
  `nexus://open?url=`
- **Android widget** — A resizable home-screen widget with Today's page and
  shortcuts
- **Privacy dashboard** — Every permission the app declares, what it is for, and
  its live status
- **One quiet banner** — A single home-screen AdMob banner, never in the browser,
  sheets, or private tabs

## Tech stack

Expo SDK 58, React Native 0.88, React 19, TypeScript, and Expo Router. Native
modules: `react-native-webview`, `react-native-google-mobile-ads`,
`expo-screen-capture`, `expo-share-intent`, `expo-file-system`, `expo-camera`,
`expo-speech-recognition`, `expo-sharing`, `expo-font`, and `react-native-svg`.

## Project structure

```
src/          App source (Expo Router, components, lib, widgets, theme)
admin/        Next.js catalog desk (search, Today, discovery, ads)
catalog/      Canonical defaults for engines, pages, and ads
plugins/      Expo config plugins for Android manifest hardening
tests/        node:test unit suites
```

## Requirements

- Node 20+
- Android Studio / Android SDK for local native builds, or EAS for cloud builds
- A physical Android device for share intake, widget, camera, and screen-capture
  testing

## Getting started

```bash
npm install
npx expo start
```

Expo Go is enough for core browsing. Share intake, the widget, private-tab screen
capture, camera tools, and AdMob need a development build:

```bash
npx expo run:android
```

## Quality gates

```bash
npm run typecheck       # TypeScript
npm run lint            # ESLint
npm test                # Unit tests
npm run admin:typecheck # Catalog desk
npx expo-doctor         # Dependency and config diagnostics
```

## Release

Push a `v*` tag and GitHub Actions builds the signed Android App Bundle:

```bash
git tag v1.2.0
git push origin v1.2.0
```

The `.aab` attaches to the GitHub Release for Play Console upload. Only the AAB
is produced; signing secrets live in repository settings.

## Privacy

No account, no feed, no analytics, no server-side profile. The only outbound
calls are the pages you open, the public catalog feed, ad requests, and the
optional discussion lookup. Global Privacy Platform consent is requested before
any ad loads, and the discussion lookup can be turned off.

## License

Private project. Fonts are licensed under the SIL Open Font License via
`@expo-google-fonts`. Brand assets are original.
