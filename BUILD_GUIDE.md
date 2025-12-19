# FamiNet Android App - Build Guide

This will turn your FamiNet web app into a real Android APK!

## 🎯 What You're Building

A native Android app that wraps your Railway-hosted FamiNet website. It will:
- Open like a real app (no browser)
- Have a FamiNet icon on the home screen
- Work offline with caching
- Feel completely native

## 📋 Prerequisites

You need:
1. **Node.js** installed (you already have this from the server setup)
2. **Android Studio** (free) - Download from: https://developer.android.com/studio
3. **Your Railway URL** (e.g., `https://faminet-production.up.railway.app`)

## 🚀 Method 1: Using Android Studio (RECOMMENDED)

### Step 1: Update Configuration

Open `capacitor.config.json` and replace `YOUR_RAILWAY_URL_HERE` with your actual Railway URL:

```json
{
  "appId": "com.family.faminet",
  "appName": "FamiNet",
  "webDir": "www",
  "server": {
    "url": "https://your-actual-railway-url.up.railway.app",
    "cleartext": true
  },
  "android": {
    "allowMixedContent": true
  }
}
```

### Step 2: Install Dependencies

Open terminal/command prompt in this folder and run:

```bash
npm install
```

Wait for it to finish (~1-2 minutes).

### Step 3: Initialize Android Platform

```bash
npx cap add android
```

This creates the Android project files. Takes ~30 seconds.

### Step 4: Open in Android Studio

```bash
npx cap open android
```

This launches Android Studio with your project.

**First time?** Android Studio might need to:
- Download SDK tools (5-10 minutes)
- Sync Gradle files (2-3 minutes)

Just let it finish! ☕

### Step 5: Build the APK

In Android Studio:

1. Click **Build** menu at the top
2. Select **Build Bundle(s) / APK(s)**
3. Click **Build APK(s)**
4. Wait 1-2 minutes
5. Click **locate** when it says "APK(s) generated successfully"

**Your APK is here:**
`android/app/build/outputs/apk/debug/app-debug.apk`

### Step 6: Install on Phone

**Option A: USB Cable**
1. Enable Developer Mode on Android phone:
   - Settings → About Phone
   - Tap "Build Number" 7 times
   - Go back → Developer Options → Enable USB Debugging
2. Connect phone via USB
3. In Android Studio, click the green ▶️ play button
4. Select your device
5. App installs automatically!

**Option B: Share APK File**
1. Copy `app-debug.apk` to Google Drive, Dropbox, etc.
2. Share link with family
3. They download and install
4. May need to enable "Install from Unknown Sources" in Settings

---

## 🔧 Method 2: Command Line Only (NO Android Studio)

If you don't want to install Android Studio, you can build from command line:

### Step 1: Install Java JDK 17

**Windows:**
Download from: https://adoptium.net/

**Mac:**
```bash
brew install openjdk@17
```

**Linux:**
```bash
sudo apt install openjdk-17-jdk
```

### Step 2: Install Android SDK Command Line Tools

Download from: https://developer.android.com/studio#command-tools

Extract to a folder (e.g., `C:\Android\cmdline-tools`)

### Step 3: Set Environment Variables

**Windows:**
```
ANDROID_HOME=C:\Android
JAVA_HOME=C:\Program Files\Java\jdk-17
```

**Mac/Linux:**
```bash
export ANDROID_HOME=~/Android/Sdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```

### Step 4: Install SDK Platform

```bash
cd $ANDROID_HOME/cmdline-tools/bin
./sdkmanager "platform-tools" "platforms;android-33" "build-tools;33.0.0"
```

### Step 5: Build APK

```bash
cd android
./gradlew assembleDebug
```

APK will be at: `android/app/build/outputs/apk/debug/app-debug.apk`

---

## 🎨 Customization (Optional)

### Change App Icon

Replace these files in `android/app/src/main/res/`:
- `mipmap-hdpi/ic_launcher.png` (72x72)
- `mipmap-mdpi/ic_launcher.png` (48x48)
- `mipmap-xhdpi/ic_launcher.png` (96x96)
- `mipmap-xxhdpi/ic_launcher.png` (144x144)
- `mipmap-xxxhdpi/ic_launcher.png` (192x192)

Or use this tool to generate all sizes: https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html

### Change App Name

Edit `android/app/src/main/res/values/strings.xml`:
```xml
<string name="app_name">FamiNet</string>
```

### Change Package Name

Edit `capacitor.config.json`:
```json
"appId": "com.yourfamily.faminet"
```

Then run: `npx cap sync android`

---

## 📱 Installing on Family Phones

### Via Google Drive (Easiest):

1. Upload `app-debug.apk` to Google Drive
2. Share link with family
3. They open link on Android phone
4. Tap download
5. Tap the downloaded file
6. Tap "Install" (may need to allow unknown sources)
7. Done!

### Via Direct Transfer:

1. Send APK via WhatsApp, email, etc.
2. Recipient taps the file
3. Installs directly

### Important: "Unknown Sources" Warning

Android will warn about installing from unknown sources. This is normal! Just:
1. Tap "Settings" when prompted
2. Enable "Install from this source"
3. Go back and install

This is safe - it's YOUR app!

---

## 🔄 Updating the App

When you update your Railway server:
- **Good news**: App automatically gets updates! (It loads from Railway URL)
- **If you change the app itself**: Rebuild APK and redistribute

---

## 🐛 Troubleshooting

**"Failed to install app"**
- Enable USB Debugging on phone
- Try different USB cable
- Allow file transfers (not just charging)

**"Gradle build failed"**
- Run: `cd android && ./gradlew clean`
- Try again

**"SDK not found"**
- Make sure Android Studio finished downloading SDK
- Check ANDROID_HOME environment variable

**App won't connect to server**
- Double-check Railway URL in `capacitor.config.json`
- Make sure it starts with `https://`
- Rebuild: `npx cap sync android`

**"White screen" in app**
- Your Railway server might be asleep
- Wait 10 seconds and reload
- Check if Railway URL works in browser

---

## 📦 What Gets Built

**Development APK (`app-debug.apk`):**
- Quick to build
- Larger file size (~7-10 MB)
- Good for testing and family use
- No signing needed

**Production APK (optional):**
- Requires signing key
- Smaller file size
- Needed for Google Play Store
- Takes more setup

For family use, the debug APK is perfectly fine!

---

## 🎉 You're Done!

Your FamiNet app should now be installable on any Android phone! Everyone in the family can have it on their home screen like a real app.

**Questions?** Check the troubleshooting section above or let me know!

---

## 📚 Additional Resources

- Capacitor Docs: https://capacitorjs.com/docs
- Android Studio Guide: https://developer.android.com/studio/intro
- Building APKs: https://developer.android.com/studio/build
