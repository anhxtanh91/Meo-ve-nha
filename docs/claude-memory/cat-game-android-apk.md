---
name: cat-game-android-apk
description: How the Android APK of the cat game "Home" works (auto-updating WebView of GitHub Pages), how it is built without the Google SDK, and where the kit + signing key live
metadata:
  type: project
  modified: 2026-12-03T14:06:09.417Z
---

- 2026-12-03 v1: Home-v8.27.apk = bundled offline copy (file://). Superseded the same day.
- 2026-12-03 current (user chose auto-update): /mnt/project-files/game/Home-tu-cap-nhat.apk, versionCode 1000. WebView loads https://anhxtanh91.github.io/Meo-ve-nha/ ; shouldInterceptRequest downloads each site file itself, saves it to filesDir/site, and offline serves the saved copy, else the copy bundled in assets. So game updates reach the app by merging to main; NO new APK is needed for game changes. sw.js is stubbed out; Google Fonts VT323 css is served from assets (__apk/fonts). The boot.js and android.js glue are injected into index.html at serve time.
- Save migration: the first launch opens file:///android_asset/migrate.html, which copies the old file:// localStorage into prefs; boot.js writes it into the site origin (it never overwrites existing keys).
- Package com.anhxtanh.home, minSdk 24, targetSdk 34, sensorLandscape, immersive, v2 signature only. ALWAYS sign with the same key (home.p12, [password redacted — see the private project memory], in the kit) so updates install over the old app.
- dl.google.com / maven.google.com / github.io are blocked in cloud sessions. Toolchain comes from Maven Central + npm: aapt2 + android-framework.jar from org.apktool:apktool-lib:3.0.3 prebuilt/, android stubs com.google.android:android:4.1.1.4, dx com.jakewharton.android.repackaged:dalvik-dx:16.0.1, apksig com.android.tools.build:apksig:2.3.0 (needs --add-exports sun.security.*), font npm @fontsource/vt323.
- Kit: /mnt/project-files/game/android-build/apk-build-kit.tgz (build.sh, proj/, home.p12). To rebuild, unpack to /home/user/android, re-download the jars and run build.sh.
- Back button (android.js): clicks a visible "Quay lại", else resumes from the pause menu, else exits on the title screen, else sends Escape. window.close() exits the app.
- iOS (2026-12-03, v8.29, PR #376): no .ipa possible without a Mac and an Apple Developer account. Instead, play it as a Safari "Add to Home Screen" web app. v8.29 hides the ⛶ button where fullscreen can't work (html.nofs), pauses the game when the phone is turned upright, and unlocks audio on touchend.
