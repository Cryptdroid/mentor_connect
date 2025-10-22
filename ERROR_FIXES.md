# 🔧 Common Errors & Fixes Reference

## ✅ **ERRORS FIXED**

### **Error 1: PigeonUserDetails type cast error during signup**

```
An error occurred during sign in: type 'List<Object?>' is not a subtype of type 'PigeonUserDetails?' in type cast
```

**Cause:** Firebase Auth plugin bug when sending email verification immediately after creating user

**Fix Applied:**

1. Moved Firestore user creation BEFORE sending email verification
2. Changed email verification to send asynchronously (non-blocking) with error handling
3. Added delay before navigation to allow Firebase Auth to complete

**Files Changed:**

- `lib/services/auth_service.dart`: Reordered operations, made sendEmailVerification() non-awaited
- `lib/screens/auth/register_screen.dart`: Added success message and delay before navigation

---

### **Error 2: flutter_local_notifications compilation error**

```
error: reference to bigLargeIcon is ambiguous
bigPictureStyle.bigLargeIcon(null);
```

**Cause:** Incompatibility between `flutter_local_notifications` v16.3.0 and Android SDK 35

**Fix Applied:**

1. Downgraded `compileSdk` from 35 to 34 in `android/app/build.gradle`
2. Updated `flutter_local_notifications` to v17.2.3 in `pubspec.yaml`

**Files Changed:**

- `android/app/build.gradle`: `compileSdk = 34`
- `pubspec.yaml`: `flutter_local_notifications: ^17.2.3`

---

### **Error 2: Chat/ChatModel naming mismatch**

```
Undefined class 'Chat'
```

**Cause:** Code was using `Chat` but the actual model is named `ChatModel`

**Fix Applied:**

- Replaced all `Chat.fromMap` with `ChatModel.fromMap`
- Updated function signatures to use `ChatModel`

**Files Changed:**

- `lib/screens/chat/chat_list_screen.dart`

---

### **Error 3: Message/MessageModel naming mismatch**

```
Undefined class 'Message'
```

**Cause:** Code was using `Message` but the actual model is named `MessageModel`

**Fix Applied:**

- Replaced all `Message(` with `MessageModel(`
- Updated function signatures

**Files Changed:**

- `lib/screens/chat/chat_detail_screen.dart`

---

### **Error 4: Property name mismatch (profilePictureUrl vs profileImage)**

```
The getter 'profilePictureUrl' isn't defined for the type 'UserModel'
```

**Cause:** UserModel has `profileImage` property, not `profilePictureUrl`

**Fix Applied:**

- Replaced all `profilePictureUrl` with `profileImage`

**Files Changed:**

- `lib/screens/student/student_dashboard.dart`
- `lib/screens/mentor/mentor_dashboard.dart`
- `lib/screens/student/browse_mentors_screen.dart`

---

## 🚨 **POTENTIAL ERRORS YOU MIGHT ENCOUNTER**

### **Error: google-services.json not found**

```
File google-services.json is missing
```

**Cause:** Firebase configuration file not in correct location

**Fix:**

```powershell
# Ensure file is at:
android/app/google-services.json
# NOT at:
android/google-services.json
```

---

### **Error: Firebase not initialized**

```
[core/no-app] No Firebase App '[DEFAULT]' has been created
```

**Cause:** Firebase not properly initialized or wrong credentials

**Fix:**

1. Check `lib/firebase_options.dart` has correct values
2. Verify `google-services.json` matches your Firebase project
3. Ensure `await Firebase.initializeApp()` is in `main.dart`

**Current Status:** ✅ Already configured correctly

---

### **Error: Firestore permission denied**

```
[cloud_firestore/permission-denied] The caller does not have permission
```

**Cause:** Firestore security rules are too restrictive or user not authenticated

**Fix:**

1. Go to Firebase Console → Firestore → Rules
2. Use these test rules:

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

**Current Status:** ✅ Should be in test mode

---

### **Error: Build fails with "Execution failed for task :app:processDebugGoogleServices"**

```
Execution failed for task ':app:processDebugGoogleServices'
```

**Cause:** Package name mismatch between `google-services.json` and `build.gradle`

**Fix:**

1. Verify package name in `google-services.json`: `"package_name": "com.example.mentorship_app"`
2. Verify in `android/app/build.gradle`: `applicationId = "com.example.mentorship_app"`
3. They MUST match exactly

**Current Status:** ✅ Already matching

---

### **Error: Gradle sync failed**

```
Could not resolve all files for configuration
```

**Cause:** Network issues or Gradle cache corruption

**Fix:**

```powershell
cd android
.\gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

---

### **Error: App crashes on startup**

```
E/AndroidRuntime: FATAL EXCEPTION: main
```

**Possible Causes & Fixes:**

**1. Firebase initialization error:**

- Check logcat for Firebase errors
- Verify `google-services.json` is correct

**2. Missing permissions:**

- Add to `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

**3. Provider not initialized:**

- Check `main.dart` has all providers in `MultiProvider`

**Current Status:** ✅ All providers configured

---

### **Error: "MissingPluginException"**

```
MissingPluginException(No implementation found for method...)
```

**Cause:** Flutter plugins not registered

**Fix:**

```powershell
flutter clean
flutter pub get
cd android
.\gradlew clean
cd ..
flutter run
```

---

### **Error: "The method 'loadUser' isn't defined"**

```
The method 'loadUser' isn't defined for the type 'UserProvider'
```

**Cause:** Provider missing methods

**Fix:**
✅ Already fixed - `loadUser()` method added to UserProvider

---

### **Error: Chat messages not appearing**

```
No data in Firestore
```

**Possible Causes:**

1. **Firestore rules blocking access**

   - Fix: Set to test mode (see above)

2. **Collection names mismatch**

   - Verify: `messages` collection exists
   - Verify: `chats` collection exists

3. **User not authenticated**
   - Check: `FirebaseAuth.instance.currentUser` is not null

**Debug:**

```dart
print('Current user: ${FirebaseAuth.instance.currentUser?.uid}');
print('Chat ID: $chatId');
```

---

### **Error: Images not uploading**

```
ImgBB upload failed: 403
```

**Cause:** Invalid or missing ImgBB API key

**Fix:**

1. Get free API key: https://api.imgbb.com/
2. Update in `lib/services/image_upload_service.dart`:

```dart
static const String _apiKey = 'YOUR_ACTUAL_KEY';
```

**Current Status:** ✅ Demo key already set (may have limits)

---

### **Error: Email verification not working**

```
Email not being sent
```

**Possible Causes:**

1. **Firebase email templates not configured**

   - Go to Firebase Console → Authentication → Templates
   - Customize email verification template

2. **Email in spam folder**

   - Check spam/junk folder

3. **Email provider blocking**
   - Use Gmail for testing

---

## 🛠️ **QUICK FIX COMMANDS**

### When app won't build:

```powershell
flutter clean
flutter pub get
flutter run
```

### When Gradle fails:

```powershell
cd android
.\gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

### When dependencies are messed up:

```powershell
flutter pub cache repair
flutter clean
flutter pub get
```

### Check for errors:

```powershell
flutter doctor
flutter doctor -v
```

### View detailed logs:

```powershell
flutter run --verbose
```

---

## 📊 **ERROR PREVENTION CHECKLIST**

Before building release APK:

- [ ] Run `flutter doctor` - all checks pass
- [ ] Firebase `google-services.json` is in correct location
- [ ] `firebase_options.dart` has correct credentials
- [ ] Package name matches everywhere
- [ ] All imports are correct (no unused imports)
- [ ] Firestore rules allow authenticated access
- [ ] Test on emulator first
- [ ] Clean build: `flutter clean && flutter pub get`

---

## 🔍 **HOW TO DEBUG ERRORS**

### 1. Read the Error Message

- Look for the FIRST error, not the last
- Errors cascade - fix the root cause

### 2. Check File Paths

```
error: cannot find symbol
  symbol: variable Chat
```

- This means `Chat` is not imported or doesn't exist
- Check: imports, class names, spelling

### 3. Check the Stack Trace

```
#0  ChatListScreen.build
#1  StatelessWidget.build
```

- Shows WHERE the error occurred
- Start debugging from the top of the stack

### 4. Use Print Statements

```dart
print('User ID: $userId');
print('Data: ${snapshot.data}');
```

### 5. Check Firebase Console

- Authentication tab: Are users being created?
- Firestore tab: Is data being written?
- Logs tab: Any errors?

---

## ⚡ **MOST COMMON MISTAKES**

1. ❌ Wrong import path

   ```dart
   import '../models/user.dart';  // Wrong
   import '../../models/user_model.dart';  // Correct
   ```

2. ❌ Class name mismatch

   ```dart
   Chat chat;  // Wrong (model is ChatModel)
   ChatModel chat;  // Correct
   ```

3. ❌ Property name wrong

   ```dart
   user.profilePictureUrl  // Wrong
   user.profileImage  // Correct
   ```

4. ❌ Firestore field name wrong

   ```dart
   .orderBy('lastMessageTimestamp')  // Wrong
   .orderBy('lastMessageTime')  // Correct
   ```

5. ❌ Null safety issues
   ```dart
   user.name  // Might crash if user is null
   user?.name ?? 'Unknown'  // Safe
   ```

---

## 📞 **IF ALL ELSE FAILS**

1. **Nuclear Option:**

```powershell
# Delete everything and start fresh
flutter clean
cd android
Remove-Item -Recurse -Force .gradle
Remove-Item -Recurse -Force build
cd ..
Remove-Item -Recurse -Force build
flutter pub get
flutter run
```

2. **Check Flutter/Dart versions:**

```powershell
flutter --version
dart --version
flutter upgrade  # If needed
```

3. **Reinstall dependencies:**

```powershell
flutter pub cache clean
flutter pub get
```

---

## ✅ **CURRENT BUILD STATUS**

All major errors have been fixed:

- ✅ SDK compatibility (downgraded to 34)
- ✅ flutter_local_notifications updated
- ✅ Chat/ChatModel naming fixed
- ✅ Message/MessageModel naming fixed
- ✅ Property names corrected
- ✅ Firebase configured
- ✅ All providers working

**App should build successfully now!**

---

**Last Updated:** After fixing build errors - October 21, 2025
