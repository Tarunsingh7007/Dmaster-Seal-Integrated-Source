# Dmaster Mobile (Android)

An Android companion to the **Dmaster** Chrome extension featuring a **hovering floating Dmaster logo** over Instagram, thumbnail + **Video + Audio** quality ladder (**Highest → Lowest**), lossless MP4 muxing via Android's built-in `MediaMuxer`, HLS/M3U8 support, and **One-Tap Highest Quality Download**.

## Key Features

- **Hovering Dmaster Logo (`OverlayService`)** — Draggable floating bubble that snaps to screen edges with a drag-to-close target at the bottom.
- **Optional Auto-Show Over Instagram (`AppVisibilityService`)** — Privacy-safe `AccessibilityService` (`canRetrieveWindowContent="false"`) that only checks the foreground package name so the logo automatically appears over Instagram and hides outside it.
- **One-Tap Highest Quality Download (Settings toggle)** —
  - **ON:** Shows an amber lightning bolt badge on the hovering logo. Tapping the logo **once** immediately starts downloading the video in the **highest available quality** (combined `Video + Audio`).
  - **OFF:** Tapping the logo opens the full **Dmaster overlay sheet** (Detected / Downloads / Settings) with thumbnail previews and all qualities sorted **Highest → Lowest**.
- **Video + Audio Combined** — Uses Android's built-in `MediaExtractor` + `MediaMuxer` to combine DASH video and audio tracks losslessly into a playable `.mp4` saved to `Movies/Dmaster/` via `MediaStore` (so Gallery shows a thumbnail immediately).
- **HLS / M3U8 Support** — Concurrent segment downloads, `AES-128` decryption for non-DRM streams, and live stream recording with **Stop & Save**.
- **Share Sheet & Built-in Browser** — Use **Share → Dmaster** from any app, **Share → Copy Link** + tap the hovering logo, or browse public video pages inside **Dmaster Browser**.

## Important Platform Notes

- **Android Only:** iOS does not allow apps to draw floating overlay bubbles over other apps.
- **How Instagram detection works on Android:** Modern Android prevents overlay apps from reading private app memory or video URLs directly out of Instagram. Simply tap **Share → Copy Link** (then tap the hovering **Dmaster** logo once) or **Share → Dmaster**.
- **Access controls:** Only publicly accessible, DRM-free videos are supported. Private/login-gated accounts, DRM (`SAMPLE-AES`/Widevine), and YouTube are not bypassed or supported.

## How to Build the APK

This machine currently has Java installed, without the Android SDK / Gradle CLI. To build and install on your phone:

1. Open **Android Studio** (or install Android SDK + Gradle).
2. Click **Open** and select `C:\Users\lenovo\.gemini\antigravity\scratch\dmaster-mobile`.
3. Let Gradle sync (downloads AndroidX, Material 3, and Coroutines dependencies).
4. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)** (or Run directly on a USB-connected phone).
5. Install `app/build/outputs/apk/debug/app-debug.apk` on your Android phone.

## First-Time Setup on Phone

1. Open **Dmaster** and tap **Start Floating Logo** → allow **Display over other apps** and **Notifications**.
2. *(Optional)* Tap **Auto-Show IG** → enable **Dmaster** in Accessibility Settings so the hovering logo appears only when Instagram is open.
3. Toggle **One-Tap Highest Quality** ON in Settings whenever you want a single tap on the hovering logo to immediately start downloading the best available quality.


## Seal / yt-dlp integration

This Dmaster build includes the yt-dlp Android engine used by Seal (GPL-3.0),
plus its FFmpeg and aria2c Android components. The existing Dmaster MP4/HLS
resolver remains the first path. When it cannot inspect a URL entered on the
main screen, Dmaster falls back to yt-dlp and attempts a best-quality download.

- Supported public sites depend on the installed yt-dlp extractor version.
- FFmpeg is initialized for post-processing / format merging.
- aria2c is initialized as an available external downloader component; the
  current fallback does not yet expose Seal's aria2c settings in the UI.
- Fallback downloads are stored in the app-specific folder
  `Android/data/com.dmaster.mobile/files/Movies/Dmaster/`.
- The fallback currently downloads one best-quality video and is not yet a
  complete port of Seal's playlist, subtitle, cookie-management, custom-command,
  queue, or download-settings UI.

Seal is licensed under GNU GPL version 3. See `SEAL-LICENSE`. If you distribute
a binary containing the integrated Seal-derived components, comply with GPL-3.0,
including providing the corresponding source and license notices.
