# 🚀 Deployment Guide - Release APK Build

## Quick Build Steps (15 minutes)

### Step 1: Create Keystore for Signing (5 min)

```powershell
# In your project directory
keytool -genkey -v -keystore d:\mentorship_app\upload-keystore.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias upload

# You'll be asked:
# - Enter keystore password: (remember this!)
# - Re-enter password
# - Your name
# - Organization, etc. (you can skip by pressing Enter)
# - Is this correct? yes
```

### Step 2: Configure key.properties

Create `android/key.properties`:

```properties
storePassword=YOUR_KEYSTORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=upload
storeFile=d:\\mentorship_app\\upload-keystore.jks
```

### Step 3: Update android/app/build.gradle

Add before `android {` block:

```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}
```

Update the android block to include signing config:

```gradle
android {
    ...

    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
        }
    }
}
```

### Step 4: Build Release APK

```powershell
flutter build apk --release
```

The APK will be at:

```
build\app\outputs\flutter-apk\app-release.apk
```

### Step 5: Test on Device

```powershell
flutter install --release
```

## Quick Build (If Keystore Already Exists)

If you've already created the keystore:

```powershell
# Just build
flutter build apk --release

# APK location
build\app\outputs\flutter-apk\app-release.apk
```

## Troubleshooting

### Error: "Keystore file not found"

- Check the path in `key.properties`
- Use double backslashes: `d:\\mentorship_app\\upload-keystore.jks`

### Error: "Incorrect keystore password"

- Verify password in `key.properties`
- Make sure storePassword and keyPassword match what you set

### Build Too Large

- Already configured with `minifyEnabled` and `shrinkResources`
- Should be under 50MB

## Testing Checklist

- [ ] App installs successfully
- [ ] Login/Register works
- [ ] Student Dashboard loads
- [ ] Mentor Dashboard loads
- [ ] Browse mentors works
- [ ] Chat opens without crash
- [ ] Profile screen works
- [ ] Logout works

## Important Notes

✅ Firebase is configured and connected
✅ ImgBB API key is already set up for image uploads
✅ All main dashboards are functional
✅ Chat system is implemented
✅ Authentication flow is complete

## File Size Optimization

Current APK should be around 30-40MB with:

- ProGuard enabled (minifyEnabled)
- Resource shrinking enabled
- Unused code removed

## What's Implemented

### ✅ Complete Features:

1. **Authentication**

   - Email/Password login & registration
   - Email verification
   - Role selection (Student/Mentor)
   - Password reset

2. **Dashboards**

   - Student Dashboard with tabs (Home, Browse, Chats, Profile)
   - Mentor Dashboard with tabs (Home, Mentees, Chats, Profile)
   - Quick actions and stats
   - Navigation drawer

3. **Browse Mentors**

   - List all mentors
   - Search by name/expertise
   - View ratings and reviews
   - Filter functionality

4. **Chat System**

   - Chat list with unread counts
   - Real-time messaging
   - Message timestamps
   - Read receipts
   - Chat bubbles

5. **Profile**

   - View user profile
   - Display role, bio, expertise/interests
   - Ratings (for mentors)
   - Member since date

6. **Settings**
   - Basic settings screen
   - Logout functionality
   - Links to profile editing

### 🚧 Stub Screens (Basic UI Only):

- Form creation/submission
- Meetings scheduling
- Resources management
- Reviews/ratings
- Notifications
- Edit profile
- About screen

These screens won't crash but show "Coming soon" or placeholder messages.

## Future Enhancements

For post-submission updates:

1. Implement form creation and submission
2. Add meeting scheduling
3. Complete resources upload/download
4. Implement review system
5. Add push notifications
6. Add file attachments in chat

## Support

If build fails, check:

1. `flutter doctor` - all checks pass
2. `flutter clean` then rebuild
3. Check Firebase configuration
4. Verify keystore exists

---

**Good luck with your submission! 🎉**
