# Privacy HQ — Android (Capacitor + GitHub Actions)

## How to Build the Android App on GitHub

1. **Create a new repository** on GitHub (e.g., `privacy-hq-android`).
2. **Extract this ZIP** and upload all files/folders (`www/`, `.github/`, `package.json`, `capacitor.config.json`, `README.md`) to the `main` branch.
3. Open the **Actions** tab in your GitHub repository.
4. Click the **Build Privacy HQ Android App** workflow run (or click **Run workflow**).
5. Once complete (~3 minutes), scroll to **Artifacts** at the bottom of the workflow summary and download:
   - `PrivacyHQ-debug-apk` (`app-debug.apk` for direct installation on Android devices)
   - `PrivacyHQ-release-aab` (`app-release.aab` for Google Play Console)

## Leaderboard Backend Note
Ensure `https://datagovernance.africa/privacy-hq/leaderboard.php` returns CORS headers (`Access-Control-Allow-Origin: *`) so the Android WebView (`https://localhost`) can submit and fetch live scores.
