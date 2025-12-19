# FamiNet Android - QUICK START

## For People Who Just Want It To Work 😄

### What You Need:
1. This folder of files
2. Android Studio (free download)
3. Your Railway URL

### 5 Simple Steps:

**1. Edit `capacitor.config.json`**
- Open it
- Change `YOUR_RAILWAY_URL_HERE` to your actual Railway URL
- Save

**2. Open Terminal/Command Prompt in this folder**
```bash
npm install
```
Wait for it to finish.

**3. Create Android Project**
```bash
npx cap add android
```
Wait for it to finish.

**4. Open in Android Studio**
```bash
npx cap open android
```
Wait for Android Studio to open and finish loading (2-5 minutes first time).

**5. Build the APK**
- In Android Studio: **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**
- Wait ~2 minutes
- Click "locate" when done

**Your APK file is ready!** It's at:
`android/app/build/outputs/apk/debug/app-debug.apk`

### Share It:
- Upload to Google Drive
- Share link with family
- They download and install
- Done! 🎉

### If Stuck:
Read the full `BUILD_GUIDE.md` for detailed help.
