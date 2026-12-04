# Mall1 Tandoori — Android APK Cloud Builder

This Android WebView app wraps the live **Mall1 Tandoori Laravel + MySQL Command Center** with full native support for:
- WhatsApp (`wa.me`) & Phone Call intents
- GPS Live Location Share
- File Uploads (Employee Photos, CNIC, Backup JSON Restore)
- Excel & PDF Downloads
- Pull-to-Refresh & Dark Obsidian Status Bar
- Offline Retry Screen

## 3 Steps to Get Your `Mall1Tandoori-base.apk` (No Android Studio Needed!)

1. Create a new repository on GitHub (e.g., `mall1-tandoori-apk`).
2. Push this `android-app` folder to GitHub:
   ```bash
   cd D:\laragon\www\mall1tandori\android-app
   git init
   git add .
   git commit -m "Mall1 Tandoori Android APK"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/mall1-tandoori-apk.git
   git push -u origin main
   ```
3. Open **GitHub → Actions → Build Mall1 Tandoori Android APK** and download **`Mall1Tandoori-APK`** (`Mall1Tandoori-base.apk`)!

### Changing to Your Live Domain Later
In GitHub → **Actions → Build Mall1 Tandoori Android APK → Run workflow**, simply type your live Laravel URL (e.g., `https://app.mall1tandoori.com`) into `server_url` and click **Run workflow** — GitHub builds your production `.apk` in ~2 minutes!
