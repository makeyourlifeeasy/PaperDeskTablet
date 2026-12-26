# PaperDesk Android Tablet App

A full-color, always-on Android Tablet dashboard generated with your live PaperDesk configuration (San Francisco, forest palette, bento clock theme).

Includes all 16 clock faces, 5 color palettes, 11 dashboard panels, and a complete 8-tab on-tablet Settings menu (Themes, Weather, Printers, Agenda, Home Assistant, Desk/Tasks/Habits/Focus/Quote/Sticky Sign, Panels & Alerts/Wellness, Display/Night/Battery Saver/Art Frame).

## Option A: Build APK Automatically on GitHub Actions (No Android Studio Needed)
1. Upload all files from this folder — **including the hidden `.github/workflows/build-apk.yml`** — to your GitHub repository.
2. Open the **Actions** tab on GitHub — **Build PaperDesk Tablet APK** starts automatically (~2 minutes).
3. Open the completed run → scroll to **Artifacts** → download **PaperDesk-Tablet-APK**.
4. Unzip it on your Android tablet and tap `app-debug.apk` to install (or install directly over your previous version).

## Option B: Build APK in Android Studio
1. Extract this ZIP and open the `PaperDeskTablet` folder in Android Studio.
2. Wait for Gradle sync to finish.
3. Connect your Android tablet via USB (with USB Debugging enabled) and click **Run**, or use **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Launches in immersive full-screen mode with keep-screen-on enabled and real battery status.

## Option C: Instant Install Without Building an APK
Open your PaperDesk web app URL in **Chrome** on your Android tablet, tap **⋮ → Install app**, and launch PaperDesk fullscreen directly from your home screen with offline caching.

Local pairing port configured: `8088`
