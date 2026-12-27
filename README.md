# DISHA Dashboard Android App

Minimal Kotlin WebView app for `https://dcrs.allahabadhighcourt.in/disha/dashboard`.

## Features
- Pull-to-refresh (`SwipeRefreshLayout`)
- Native file upload picker (`WebChromeClient.onShowFileChooser`)
- Authenticated file downloads to the Android Downloads folder (`DownloadManager`)
- Persistent login cookies across sessions
- Hardware/gesture back navigation inside the portal
- Preserves page/form state on screen rotation
- Automated APK builds via GitHub Actions

## Build the APK in the Cloud (No Android Studio Needed)
1. Create a new **Private** repository on GitHub (e.g., `disha-dashboard-app`).
2. Extract this ZIP and upload all files (including the hidden `.github/workflows/build-apk.yml` file) to the repository root.
3. Open the **Actions** tab in GitHub.
4. Click **Build DISHA Dashboard APK** -> wait ~2–3 minutes for the green checkmark.
5. Scroll to **Artifacts** and download **DISHA-Dashboard-APK** (contains `DISHA-Dashboard-debug.apk`).
6. Transfer/open the `.apk` on your Android phone and allow "Install unknown apps" if prompted.

## Build Locally in Android Studio
1. Extract this ZIP and open the folder in Android Studio.
2. Wait for Gradle Sync to finish.
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
4. Output location: `app/build/outputs/apk/debug/app-debug.apk`.
