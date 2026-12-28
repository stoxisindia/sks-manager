# SKS MANAGER — GitHub APK build (offline prototype)

This repository wraps the existing SKS MANAGER HTML prototype in an Android app using Capacitor.
GitHub Actions generates a **debug APK** automatically.

## Files
- `www/index.html` — app UI and current prototype code
- `package.json` — Capacitor dependencies
- `capacitor.config.json` — Android app ID/name
- `.github/workflows/build-apk.yml` — GitHub Actions build workflow

## Exact GitHub setup

1. Sign in to GitHub and create a **New repository**.
2. Repository name: `sks-manager`.
3. Set it to **Private** (recommended), then create it.
4. On the repository page choose **Add file → Upload files**.
5. Extract this ZIP on your computer. Upload the *contents* of the extracted folder, including the hidden `.github` folder. Do not upload the ZIP itself.
6. Commit the files to the `main` branch.
7. Open the repository's **Actions** tab. If GitHub asks to enable workflows, enable them.
8. Select **Build SKS MANAGER APK** from the left.
9. Click **Run workflow** → **Run workflow**.
10. Wait for the workflow to finish with a green check.
11. Open that workflow run. At the bottom, under **Artifacts**, download `SKS-MANAGER-debug-apk`.
12. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
13. Transfer `app-debug.apk` to your Android phone and install it. Android may ask you to allow installing unknown apps for the browser/file manager you used.

## Future builds
Every push/commit to `main` automatically starts a new APK build. You can also run it manually from Actions.

## Important notes
- This is a **debug APK for testing**, not a Play Store release APK.
- This wraps the current offline prototype. App records remain on that device/browser installation; there is no cloud account or sync.
- Do not uninstall the app or clear its app data while testing records you want to keep.
- The current prototype should be tested with sample records first. Do not treat it as the only official shop ledger.
- Package ID is `com.sksmanager.app`. Keep it unchanged for future updates, or Android will treat the app as a different app.
- The build workflow generates the Android project during CI; you do not need Android Studio on your computer.
- GitHub-hosted Actions has usage limits. Public repositories generally have free standard runner minutes; private repository allowances depend on the GitHub plan.

## If the Actions build fails
Open the failed workflow run, expand the first red step, and copy the error log. Share it so the build can be corrected. Do not randomly change Gradle or Android SDK versions.
