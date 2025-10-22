# MentorConnect - Quick Start Guide

## 🚀 Get Started in 5 Steps

### Step 1: Install Flutter

```bash
# Check if Flutter is installed
flutter doctor

# If not, download from: https://flutter.dev/docs/get-started/install
```

### Step 2: Get Dependencies

```bash
cd mentorship_app
flutter pub get
```

### Step 3: Setup Firebase

Follow the detailed guide in **[FIREBASE_SETUP.md](FIREBASE_SETUP.md)** (takes ~30 minutes)

**Quick Firebase Checklist:**

- [ ] Create Firebase project
- [ ] Enable Authentication (Email/Password)
- [ ] Enable Firestore Database
- [ ] ~~Enable Storage~~ → **SKIP! Use ImgBB instead** (see [IMGBB_SETUP.md](IMGBB_SETUP.md))
- [ ] Download `google-services.json`
- [ ] Update `firebase_options.dart`
- [ ] Add Firestore security rules

**📸 For Image Uploads:**

- [ ] Setup ImgBB (2 min) - See [IMGBB_SETUP.md](IMGBB_SETUP.md)
  - Get FREE API key from https://api.imgbb.com/
  - Add to `lib/services/image_upload_service.dart` line 13
  - Unlimited FREE image hosting!

> 💡 **Firebase Storage now requires paid plan** → We're using ImgBB instead (100% free, unlimited!).

### Step 4: Run the App

```bash
# For Android
flutter run

# For iOS
flutter run -d ios

# Build APK
flutter build apk
```

### Step 5: Test the App

1. **Register as Mentor**:

   - Launch app → Sign Up → Choose "Mentor"
   - Email: mentor@test.com
   - Password: Test@123
   - Verify email

2. **Register as Student**:

   - Sign Up → Choose "Student"
   - Email: student@test.com
   - Password: Test@123
   - Verify email

3. **Test Features**:
   - Browse mentors (as student)
   - Create forms (as mentor)
   - Send messages
   - Schedule meetings

## 📱 App Features

### ✅ Implemented & Ready

- Complete authentication system with email verification
- Role-based access (Mentor/Student)
- Comprehensive database schema (9 collections)
- Real-time services (Chat, Notifications, Firestore)
- State management with Provider
- Beautiful Material Design UI
- 25+ screen templates
- Firebase integration
- Error handling
- Form validation

### 🚧 To Be Completed (Stub Screens)

The following screens have placeholder templates ready for implementation:

- Student/Mentor Dashboards (functional UI needed)
- Browse Mentors Screen
- Form creation and submission
- Chat interface
- Meeting scheduler
- Resource management
- Reviews and ratings

## 📂 Project Structure

```
mentorship_app/
├── lib/
│   ├── main.dart                  ✅ Complete
│   ├── firebase_options.dart      ⚠️  Needs your Firebase config
│   ├── config/
│   │   ├── routes.dart           ✅ Complete
│   │   └── theme.dart            ✅ Complete
│   ├── models/                    ✅ All 9 models complete
│   ├── services/                  ✅ All 4 services complete
│   ├── providers/                 ✅ All 3 providers complete
│   ├── screens/                   🚧 Stubs created, needs implementation
│   └── widgets/                   ✅ Core widgets complete
├── android/
│   └── app/
│       ├── build.gradle          ⚠️  Needs Firebase plugin
│       └── google-services.json  ⚠️  Download from Firebase
├── README.md                      ✅ Complete documentation
├── FIREBASE_SETUP.md             ✅ Step-by-step guide
└── pubspec.yaml                  ✅ All dependencies added
```

## 🔥 Firebase Collections

All database schemas are implemented:

1. **users** - User profiles (mentor/student)
2. **mentorship_forms** - Customizable forms
3. **form_submissions** - Student applications
4. **chats** - One-to-one conversations
5. **messages** - Chat messages
6. **meetings** - Scheduled meetings
7. **notifications** - Push notifications
8. **resources** - Shared materials
9. **reviews** - Mentor ratings

## 💡 Development Tips

### Running on Android

```bash
# List devices
flutter devices

# Run on specific device
flutter run -d <device_id>

# Hot reload: Press 'r' in terminal
# Full restart: Press 'R'
```

### Debugging

```bash
# View logs
flutter logs

# Clear cache
flutter clean

# Check for issues
flutter doctor -v
```

### Building for Production

```bash
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS
flutter build ios --release
```

## 🐛 Common Issues

### Dependencies not found

```bash
flutter clean
flutter pub get
```

### Gradle issues (Android)

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

### Firebase errors

1. Check `google-services.json` is in `android/app/`
2. Verify `firebase_options.dart` has correct credentials
3. Ensure Firebase services are enabled in console

### Firebase Storage asking to upgrade

**Don't panic!** The free tier is sufficient for college projects.

- See **[STORAGE_WORKAROUND.md](STORAGE_WORKAROUND.md)** for complete solutions
- Quick fix: Look for "Remind me later" or "Continue with Spark plan"
- Free tier: 5GB storage + 1GB/day downloads (more than enough!)

3. Ensure Firebase services are enabled in console

## 📖 Documentation

- **[README.md](README.md)** - Complete project documentation
- **[FIREBASE_SETUP.md](FIREBASE_SETUP.md)** - Firebase setup guide
- **Database Schema** - See README.md section

## 🎯 Next Steps

### For Development:

1. ✅ Complete Firebase setup
2. 🚧 Implement dashboard screens
3. 🚧 Build mentor browsing UI
4. 🚧 Create form builder
5. 🚧 Implement chat UI
6. 🚧 Add meeting calendar
7. 🚧 Build resource sharing
8. 🚧 Add review system

### For Testing:

1. Create test mentor and student accounts
2. Test authentication flow
3. Verify email verification
4. Test role-based navigation
5. Check Firebase data storage

## 📞 Need Help?

### Resources:

- [Flutter Documentation](https://flutter.dev/docs)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Provider Package](https://pub.dev/packages/provider)

### Check These:

1. Flutter version: `flutter --version`
2. Doctor status: `flutter doctor`
3. Firebase Console: Check for errors
4. Logs: `flutter logs`

## ✨ Features Breakdown

### Authentication (✅ Complete)

- Email/Password login
- Registration with role selection
- Email verification
- Password reset
- Auto-routing based on role

### Database (✅ Complete)

- 9 Firestore collections
- Complete data models
- CRUD operations
- Real-time listeners

### Services (✅ Complete)

- AuthService
- FirestoreService
- ChatService
- NotificationService

### State Management (✅ Complete)

- AuthProvider
- UserProvider
- ChatProvider

### UI (🚧 Stubs Ready)

- 25+ screens created
- Theme configured
- Reusable widgets
- Loading states
- Error handling

---

**Ready to build!** 🚀

All infrastructure is in place. Just add Firebase credentials and start implementing the feature screens!
