NEON SHINOBI - ANDROID APK STARTER

This package wraps the supplied HTML game in Capacitor and builds a debug APK using GitHub Actions.

FILES:
- www/index.html: your game
- package.json: Capacitor dependencies
- capacitor.config.json: Android app identity and web folder
- .github/workflows/build-apk.yml: cloud APK build workflow

PHONE-ONLY GITHUB STEPS:
1. Create a new GitHub repository (for example: neon-shinobi-android).
2. In the repository, use Add file -> Upload files and upload www/index.html.
   IMPORTANT: create the www folder first using Add file -> Create new file, name it www/.gitkeep, and commit it. Then upload index.html into www/.
3. Create package.json in the repository root and paste the contents from this package's package.json.
4. Create capacitor.config.json in the root and paste its contents.
5. Create .github/workflows/build-apk.yml and paste its contents. GitHub will create the folders in the path.
6. Commit the files. Open the Actions tab, choose Build Neon Shinobi APK, and run workflow if it did not start automatically.
7. When the run finishes successfully, open the run and download the artifact named neon-shinobi-debug-apk. Extract the ZIP to get app-debug.apk.
8. Open the APK on your Android phone and allow installation from that source if Android asks.

NOTES:
- This is a DEBUG APK for testing, not a Play Store release build.
- Your HTML loads Three.js and Google Fonts from the internet, so keep internet access available during play. For a fully offline game, those assets should later be bundled locally.
- Before public release, set a permanent app ID, app icon, privacy policy, signing key, versioning, and produce a signed Android App Bundle (AAB).
- Keep your GitHub repository private if you do not want the game source to be public.
Neon Shinobi Android Build v2
