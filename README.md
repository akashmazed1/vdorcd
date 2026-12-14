# mrdigital Cam — AI Background Blur & Upscaled Video Recorder

## 1. GitHub Pages (Free Web App + Android Web APK)
1. Create a new repository on GitHub.
2. Upload everything inside the `github-pages/` folder (`index.html`, `manifest.json`, `sw.js`) to the root of your repository.
3. Go to **Settings > Pages**, select `main` branch (`/root`), and click **Save**.
4. Open the GitHub Pages URL on Android Chrome and tap **Add to Home Screen / Install App** to use it as a Web APK.

## 2. Auto-Build Real Android APK on GitHub
1. Upload the `android-app/` contents (including `.github/workflows/build-apk.yml`) to a GitHub repository.
2. GitHub Actions will automatically build `app-debug.apk`, which you can download from the **Actions** tab.
