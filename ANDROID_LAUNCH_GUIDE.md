# Amour Android Play Store Launch Guide

This guide outlines the exact, end-to-end framework to package, compile, sign, and submit your **Amour - Relationship Vault** application to the **Google Play Store** as a fully native Android APK or App Bundle (`.aab`). 

We have already pre-installed **Capacitor Core**, **Capacitor CLI**, and the **Android platform wrapper** into your `package.json`, and generated `capacitor.config.ts`.

---

## Step 1: Initialize the Android Platform Wrapper

To generate the native Android Studio project wrapper, execute the following commands in your development terminal:

```bash
# 1. Build your production web assets
npm run build

# 2. Add the Android platform runtime layout to your project
npx cap add android
```

This will create an `/android` directory in your project containing a complete, native Gradle-based Android application.

---

## Step 2: Sync Web Assets to Android

Whenever you make updates to your React code or styles, sync them over to the native Android compiler:

```bash
# Force compile and synchronize your React files with the Android asset container
npm run build
npx cap sync
```

---

## Step 3: Run and Preview in Android Emulator

To open your Android project in **Android Studio** and run it on a virtual smartphone device:

```bash
# Boot up your Android Studio workspace pre-loaded with this app
npx cap open android
```

1. Once Android Studio opens, let Gradle synchronize and indexes build (usually takes 1–2 minutes).
2. Connected a physical phone via USB (with Developer Mode and USB Debugging enabled) or select a Virtual Device (Emulator).
3. Click the green **Run (Play)** button in the top toolbar to launch Amour directly onto your smartphone.

---

## Step 4: Configure App Customizing (Play Store Compliancy)

Before submitting, customize your bundle values inside Android Studio:

### 1. Set App Launcher Icons
In Android Studio:
* Right-click the `app` folder -> select **New** -> **Image Asset**.
* Choose your foreground vector or image (like your gorgeous heart logo) to generate adaptive icons matching standard Android templates automatically.

### 2. Configure Firebase in Native Android Build (`build.gradle.kts`)
Following your Firebase Android setup guidelines, configure the Google Services plugin to compile your `google-services.json` securely:

#### A. Project-level Gradle file (`<project>/build.gradle.kts`):
Open the root-level Gradle file and load the Google Services plugin dependency:
```kotlin
plugins {
    // ... other active plugins

    // Add the dependency for the Google services Gradle plugin (Image 1 reference)
    id("com.google.gms.google-services") version "4.4.4" apply false
}
```

#### B. App-level Gradle file (`<project>/app/build.gradle.kts`):
Open your module-level Gradle file and apply the plugin along with your active Firebase SDK libraries:
```kotlin
plugins {
    id("com.android.application")
    // Add the Google services Gradle plugin (Image 2 reference)
    id("com.google.gms.google-services")
    // ... other active plugins
}

dependencies {
    // Import the Firebase BoM (Bill of Materials) (Image 2 reference)
    implementation(platform("com.google.firebase:firebase-bom:34.13.0"))

    // Add the dependencies for Firebase products you want to use
    // When using the BoM, don't specify versions in Firebase dependencies
    implementation("com.google.firebase:firebase-analytics")

    // Add the core firestore & auth dependencies if you are using native wrappers
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")
}
```

### 3. Place Google Services Config File
Copy the generated `/google-services.json` file from the root of your project and paste it directly into your Android project module directory:
* **Destination Path:** `android/app/google-services.json`

### 4. Update Android Manifest Permissions
Your `AndroidManifest.xml` resides under `app/src/main/AndroidManifest.xml`. Ensure standard network permissions are requested:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Permissions requested automatically by your browser or app wrappers -->
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```

---

## Step 5: Build a Signed App Bundle (`.aab`)

For submission to the Google Play Store, Google mandates the modern **Android App Bundle (.aab)** format instead of standard APKs.

1. Inside Android Studio, go to the top navbar and click **Build** -> **Generate Signed Bundle / APK...**
2. Select **Android App Bundle** and click **Next**.
3. Create a **Keystore Key** if you don't have one:
   * Click **Create new...**
   * Enter a password and fill out your certificate credentials. Keep this file (`.jks`) extremely safe; you will need it for all future application updates.
4. Set destination build parameters to **Release** and select your signature versions.
5. Click **Finish**. Android Studio will compile and output your secure `.aab` package ready for submission.

---

## Step 6: Upload to Google Play Developer Console

Once you have your compiled `.aab` file:

1. Sign up for a developer membership at the [Google Play Console](https://play.google.com/console/signup) (one-time $25 registration fee).
2. Click **Create app** and complete the application details screen (Name, Default Language, App or Game).
3. Go to **Setup** -> **App Content** to complete the standard safety declarations (Privacy Policy, target age group (must match appropriate content guides), ads status).
4. Go to **Testing** -> **Closed Testing** or **Production** on the side menu.
5. Create a **New Release**, drag and drop your generated `.aab` bundle file, fill in the Release Notes detailing your update features, and click **Save**.
6. Submit the release for review. Google Play's standard verification typically takes between 1–3 business days.

---

## Pro-Tip: Zero-Knowledge Password Vault on Mobile

* When deploying onto mobile web views, Capacitor mounts the application on `androidScheme: 'https'` mapping `http://localhost`.
* Your new database environment automatically routes dynamic background queries to your secure deployed Cloud Run server, protecting your server-side **Gemini API Key** from public visibility or memory decompilation.
* Multi-user setups and journals will synchronize safely with your live cloud Firestore instance, allowing lovers to login and sync access keys seamlessly, regardless of what device they are using.
