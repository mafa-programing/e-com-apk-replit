# E-Commerce APK Builder

Converts your web app ZIP into a downloadable Android APK using GitHub Actions + Capacitor.

## How to use

1. **Export your Replit project as a ZIP**
   - In Replit: click the three-dot menu → Download as ZIP

2. **Rename the file to `app.zip`** and upload it to this repository (drag & drop on GitHub or commit it)

3. **GitHub Actions automatically runs** and builds your APK

4. **Download your APK** from one of two places:
   - **GitHub Releases** (on the right sidebar of this repo) — direct `.apk` download link
   - **Actions tab** → click the latest workflow run → download the `ecommerce-app-apk` artifact

5. **Install on Android**: open the APK on your device. If prompted, enable _Install from unknown sources_ in your Android settings.

## Notes

- Only the **frontend files** (HTML, CSS, JS, images) get bundled into the APK — any server-side code won't run inside the app
- The APK is a **debug build** suitable for personal use and testing; it can be installed on any Android device
- Each new `app.zip` upload triggers a fresh build
