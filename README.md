# Build instructions
1. Create a new GitHub repo and upload everything in this folder (keep the .github folder).
2. Go to the repo's Actions tab, pick "Build APK and Desktop app", click Run workflow.
3. After ~5-10 minutes, download from the run's Artifacts:
   - android-apk -> app-debug.apk (install on phone, allow "unknown sources")
   - windows-exe -> portable .exe for PC

Local build (optional): `npm install`, then `npm start` to run the desktop app,
`npm run dist:win` for the exe. The APK needs Android Studio: `npx cap add android && npx cap open android`.
