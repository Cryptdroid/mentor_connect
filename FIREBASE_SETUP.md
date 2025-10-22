# Firebase Setup Guide - Quick Start

## Quick Firebase Setup Steps

### 1. Create Firebase Project (5 minutes)

1. Visit https://console.firebase.google.com/
2. Click "Add Project"
3. Name it `mentorship-app` → Continue
4. Disable Google Analytics (or enable if you want) → Create Project

### 2. Enable Firebase Services (10 minutes)

#### Enable Authentication

1. In Firebase Console, click **Authentication** → **Get Started**
2. Select **Sign-in method** tab
3. Enable **Email/Password** → Save

#### Enable Firestore

1. Click **Firestore Database** → **Create Database**
2. Select **Start in test mode** → Next
3. Choose location (closest to you) → Enable

#### ~~Enable Storage~~ → SKIP THIS! Using ImgBB Instead 📸

**⚠️ Firebase Storage Now Requires Paid Plan**

**NEW SOLUTION:** We're using **ImgBB** for FREE unlimited image hosting!

**What to do:**

1. **SKIP** enabling Firebase Storage completely
2. **Follow** [IMGBB_SETUP.md](IMGBB_SETUP.md) instead (only 2 minutes!)
3. Get your FREE ImgBB API key from https://api.imgbb.com/
4. Add it to `lib/services/image_upload_service.dart` (line 13)

**Why ImgBB?**

- ✅ Completely FREE forever
- ✅ Unlimited image uploads
- ✅ 32MB per image
- ✅ No credit card required
- ✅ Perfect for college projects!

**See detailed setup: [IMGBB_SETUP.md](IMGBB_SETUP.md)**

#### Enable Cloud Messaging

1. Click **Cloud Messaging** → Follow setup

### 3. Add Android App (10 minutes)

1. In Firebase Console, click the **Android icon** to add Android app
2. Fill in:
   - **Package name**: `com.example.mentorship_app`
   - **App nickname**: Mentorship App
   - Skip SHA-1 for now
3. Click **Register app**
4. Download `google-services.json`
5. Place it 
in: `android/app/google-services.json`

### 4. Configure Android (5 minutes)

Edit `android/app/build.gradle`:

```gradle
android {
    compileSdkVersion 33

    defaultConfig {
        applicationId "com.example.mentorship_app"
        minSdkVersion 21     // Important!
        targetSdkVersion 33
        multiDexEnabled true  // Important!
    }
}

dependencies {
    // Add at the end
    implementation platform('com.google.firebase:firebase-bom:32.0.0')
    implementation 'com.google.firebase:firebase-analytics'
}
```

Edit `android/build.gradle`:

```gradle
buildscript {
    dependencies {
        classpath 'com.android.tools.build:gradle:7.3.0'
        classpath 'com.google.gms:google-services:4.3.15'  // Add this
    }
}
```

At the **bottom** of `android/app/build.gradle`, add:

```gradle
apply plugin: 'com.google.gms.google-services'
```

### 5. Update Firebase Options (5 minutes)

Open `android/app/google-services.json` and find these values:

```json
{
  "project_info": {
    "project_number": "YOUR_SENDER_ID", // This is messagingSenderId
    "project_id": "YOUR_PROJECT_ID"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "YOUR_APP_ID" // This is appId
      },
      "api_key": [
        {
          "current_key": "YOUR_API_KEY" // This is apiKey
        }
      ]
    }
  ]
}
```

Edit `lib/firebase_options.dart`:

```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_API_KEY',              // From google-services.json
  appId: 'YOUR_APP_ID',                // From google-services.json
  messagingSenderId: 'YOUR_SENDER_ID', // From google-services.json
  projectId: 'YOUR_PROJECT_ID',        // From google-services.json
  storageBucket: 'YOUR_PROJECT_ID.appspot.com',
);
```

### 6. Setup Firestore Security Rules

In Firebase Console → **Firestore Database** → **Rules**:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Click **Publish**

### 7. Setup Storage Rules

In Firebase Console → **Storage** → **Rules**:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Click **Publish**

### 8. Run the App!

```bash
# Get dependencies
flutter pub get

# Run on device/emulator
flutter run
```

## Common Issues & Solutions

### Issue: "google-services.json not found"

**Solution**: Make sure the file is at `android/app/google-services.json`, NOT `android/google-services.json`

### Issue: "Execution failed for task ':app:processDebugGoogleServices'"

**Solution**:

1. Verify package name in `google-services.json` matches `android/app/build.gradle`
2. Run `flutter clean` then `flutter pub get`

### Issue: "Firebase not initialized"

**Solution**: Check `lib/firebase_options.dart` has correct values from your `google-services.json`

### Issue: Build errors

**Solution**:

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

### Issue: Email verification not working

**Solution**:

1. Go to Firebase Console → Authentication → Templates
2. Customize email templates if needed
3. Ensure SMTP is configured

### Issue: Firebase Storage asking to upgrade to Blaze plan

**Solution A - Use Free Tier** (Best for college projects):

1. Firebase Storage IS available on free Spark plan
2. Limits: 5GB storage, 1GB/day downloads, 20k uploads/day
3. When prompted, click "Remind me later" or look for option to continue with Spark
4. These limits are MORE than enough for a college project!

**Solution B - Disable Storage Temporarily**:

1. Comment out storage imports in `pubspec.yaml`:

```yaml
# firebase_storage: ^11.5.6
# file_picker: ^6.1.1
# image_picker: ^1.0.5
```

2. Remove storage features from code (chat file uploads, resource files)
3. Use text-only chat and URL-based resources

**Solution C - Use Alternative Storage**:

- Use free tier of Cloudinary (https://cloudinary.com) - 25GB free
- Use ImgBB (https://imgbb.com) for images
- Store URLs in Firestore instead of files in Storage
- For college demo, this works perfectly!

**Recommended**: Use Solution A - The free tier is sufficient!

## Testing the App

### Create Test Accounts

1. **Run the app**
2. **Click "Sign Up"**
3. **Choose "Student" or "Mentor"**
4. **Fill in details**:
   - Name: Test User
   - Email: test@example.com
   - Password: Test123
5. **Check your email for verification**
6. **Click the verification link**
7. **Sign in to the app**

### Test Features

✅ Authentication (Login/Register)
✅ Email Verification
✅ Role Selection (Mentor/Student)
✅ Dashboard Navigation

## Next Steps

After setup, you can:

1. **Implement Dashboard Features** - Edit the stub screens in `lib/screens/`
2. **Add Real Data** - Use Firestore services already created
3. **Customize UI** - Modify `lib/config/theme.dart`
4. **Test Features** - Create mentor/student accounts and test flows

## Project Structure Overview

```
lib/
├── main.dart                 # App entry point
├── firebase_options.dart     # Firebase config (UPDATE THIS!)
├── config/
│   ├── routes.dart          # All app routes
│   └── theme.dart           # App theme & colors
├── models/                   # Data models (9 models)
├── services/                 # Firebase services (4 services)
├── providers/                # State management (3 providers)
├── screens/                  # UI screens (25+ screens)
└── widgets/                  # Reusable widgets
```

## Database Schema Already Implemented

✅ Users (mentor/student profiles)
✅ Mentorship Forms
✅ Form Submissions
✅ Chats & Messages
✅ Meetings
✅ Notifications
✅ Resources
✅ Reviews

All models, services, and providers are already created and ready to use!

## Support

If you encounter issues:

1. Check Firebase Console for errors
2. Run `flutter doctor` to check setup
3. Review logs: `flutter logs`
4. Verify all configuration files are correct

---

**You're ready to build! 🚀**

The foundation is complete. Just setup Firebase, and you'll have a fully functional mentorship app structure ready for development.
