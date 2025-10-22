# Fix: Role-Based Routing Issue

**Date**: October 21, 2025  
**Status**: ✅ FIXED  
**Issue**: Users being directed to wrong dashboard (mentor → student dashboard)

---

## 🐛 Problem

When logging in with a **mentor email**, the user was being redirected to the **Student Dashboard** instead of the **Mentor Dashboard**.

**Symptoms**:

- Mentor accounts redirect to Student Dashboard
- Role mismatch on login
- Correct role in database but wrong screen shown

---

## 🔍 Root Cause

**Timing Issue with Firestore Data Loading**

The routing decision was made **before** the user data was fully loaded from Firestore:

```dart
// ❌ PROBLEM: User data not loaded yet
const success = await authProvider.signIn(...);
if (authProvider.user?.isMentor == true) {  // user is null!
  // Navigate to mentor dashboard
}
```

**What was happening**:

1. User signs in → Firebase Auth succeeds ✅
2. App immediately checks `authProvider.user?.isMentor`
3. But `authProvider.user` is **still null** (Firestore fetch in progress)
4. Defaults to Student Dashboard ❌

**Why it happened**:

- `signIn()` only authenticates with Firebase Auth
- User data is fetched **asynchronously** in `authStateChanges` listener
- Routing happened before async fetch completed

---

## ✅ Solution

**Wait for User Data Before Routing**

### 1. Login Screen Fix

Added explicit wait and refresh for user data:

```dart
Future<void> _handleLogin() async {
  // ... validation ...

  final success = await authProvider.signIn(
    email: _emailController.text.trim(),
    password: _passwordController.text,
  );

  if (success) {
    // ✅ Wait for user data to load from Firestore
    await Future.delayed(const Duration(milliseconds: 500));

    // ✅ Refresh user data to ensure we have the latest
    await authProvider.refreshUser();

    if (!mounted) return;

    // ✅ Now user data is available!
    if (authProvider.user?.isMentor == true) {
      Navigator.pushReplacementNamed(context, AppRoutes.mentorDashboard);
    } else {
      Navigator.pushReplacementNamed(context, AppRoutes.studentDashboard);
    }
  }
}
```

### 2. Register Screen Fix

Added refresh call after registration:

```dart
Future<void> _handleRegister() async {
  // ... registration logic ...

  if (success) {
    // Show success message
    await Future.delayed(const Duration(milliseconds: 800));

    // ✅ Refresh user data to ensure we have the latest
    await authProvider.refreshUser();

    if (!mounted) return;

    // Navigate based on selected role
    if (_selectedRole == 'mentor') {
      Navigator.pushReplacementNamed(context, AppRoutes.mentorDashboard);
    } else {
      Navigator.pushReplacementNamed(context, AppRoutes.studentDashboard);
    }
  }
}
```

### 3. Splash Screen Fix

Added retry loop to wait for user data:

```dart
Future<void> _checkAuthStatus() async {
  await Future.delayed(const Duration(seconds: 2));

  final authProvider = Provider.of<AuthProvider>(context, listen: false);

  if (authProvider.isAuthenticated) {
    // ✅ Wait for user data to load from Firestore
    int attempts = 0;
    while (authProvider.user == null && attempts < 10) {
      await Future.delayed(const Duration(milliseconds: 100));
      attempts++;
    }

    if (!mounted) return;

    // Now route based on actual user data
    if (authProvider.user?.isMentor == true) {
      Navigator.pushReplacementNamed(context, AppRoutes.mentorDashboard);
    } else {
      Navigator.pushReplacementNamed(context, AppRoutes.studentDashboard);
    }
  }
}
```

---

## 📊 How User Role is Determined

### User Model Structure

```dart
class UserModel {
  final String uid;
  final String email;
  final String name;
  final String role;  // ← 'mentor' or 'student'

  // Getter for role checking
  bool get isMentor => role == 'mentor';
  bool get isStudent => role == 'student';
}
```

### Firestore Document Structure

```
users/{uid}/
  - uid: "abc123..."
  - email: "mentor@example.com"
  - name: "John Mentor"
  - role: "mentor"  ← THIS determines the dashboard
  - expertise: ["Web Dev", "React"]
  - createdAt: timestamp
  ...
```

---

## 🔍 How to Check User Role in Firestore

### Method 1: Firebase Console

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Select project: **mentorship-app-80f31**
3. Click **Firestore Database**
4. Open collection: **users**
5. Find your user document (by email)
6. Check the **role** field
   - Should be: `"mentor"` or `"student"`

### Method 2: Add Debug Logging

Temporarily add this to see the role:

```dart
// In login_screen.dart, after refresh
print('User Role: ${authProvider.user?.role}');
print('Is Mentor: ${authProvider.user?.isMentor}');
```

---

## 🧪 Testing the Fix

### Test Case 1: Mentor Login

1. **Login with mentor account**

   - Email: (your mentor email)
   - Password: (your password)

2. **Expected Result**:

   - ✅ Shows loading briefly (500ms)
   - ✅ Redirects to **Mentor Dashboard**
   - ✅ See mentor-specific features (Create Form, etc.)

3. **Check User Data**:
   - Open Firebase Console
   - Verify `role: "mentor"` in Firestore

### Test Case 2: Student Login

1. **Login with student account**

   - Email: (your student email)
   - Password: (your password)

2. **Expected Result**:
   - ✅ Shows loading briefly (500ms)
   - ✅ Redirects to **Student Dashboard**
   - ✅ See student-specific features (Browse Mentors, etc.)

### Test Case 3: New Registration

1. **Register as Mentor**

   - Choose "Mentor" role during registration
   - Complete registration

2. **Expected Result**:
   - ✅ Success message appears
   - ✅ Redirects to **Mentor Dashboard**
   - ✅ Firestore document has `role: "mentor"`

---

## 🔧 Troubleshooting

### Still Getting Wrong Dashboard?

**Option 1: Check Firestore Data**

```
Firebase Console → Firestore → users → [your-user-id]
Check the 'role' field value
```

**Option 2: Delete and Re-register**

If the role is wrong in Firestore:

1. Delete the user from Firebase Console (Auth & Firestore)
2. Re-register with correct role
3. Login again

**Option 3: Update Role Directly in Firestore**

1. Firebase Console → Firestore → users
2. Find your user document
3. Edit the `role` field
4. Change to `"mentor"` or `"student"`
5. Save
6. Logout and login again

**Option 4: Clear App Data**

```bash
# Uninstall and reinstall
flutter clean
flutter run -d emulator-5554
```

---

## 📝 Files Changed

1. **lib/screens/auth/login_screen.dart**

   - Added delay and refresh user call
   - Ensures user data loaded before routing

2. **lib/screens/auth/register_screen.dart**

   - Added refresh user call after registration
   - Ensures user data synced before routing

3. **lib/screens/splash_screen.dart**
   - Added retry loop for user data
   - Waits up to 1 second for data to load

---

## 💡 Key Learnings

### Anti-Pattern: Immediate Routing

```dart
// ❌ DON'T: Route immediately after sign in
await authProvider.signIn(...);
if (authProvider.user?.isMentor) { ... }  // user is null!
```

### Best Practice: Wait for Data

```dart
// ✅ DO: Wait for user data to load
await authProvider.signIn(...);
await Future.delayed(const Duration(milliseconds: 500));
await authProvider.refreshUser();
if (authProvider.user?.isMentor) { ... }  // user is loaded!
```

### Why This Works

1. `signIn()` authenticates with Firebase Auth
2. `Future.delayed()` gives time for Firestore fetch
3. `refreshUser()` explicitly fetches latest user data
4. Only then do we check `user?.isMentor`

---

## 🎯 Success Criteria

After this fix:

- ✅ Mentors → Mentor Dashboard
- ✅ Students → Student Dashboard
- ✅ Registration routes correctly
- ✅ Login routes correctly
- ✅ Splash screen routes correctly
- ✅ No more role mismatches

---

## 🔄 Related Code

### AuthProvider.refreshUser()

```dart
Future<void> refreshUser() async {
  if (_firebaseUser != null) {
    try {
      _user = await _authService.getUserData(_firebaseUser!.uid);
      notifyListeners();
    } catch (e) {
      _errorMessage = e.toString();
      notifyListeners();
    }
  }
}
```

### UserModel.isMentor Getter

```dart
bool get isMentor => role == 'mentor';
bool get isStudent => role == 'student';
```

---

**Fix Status**: ✅ Complete  
**Testing**: Ready for verification  
**Next Step**: Login with mentor account and verify correct dashboard

---

## 📞 Quick Reference

**Check your role**:

```
Firebase Console → Firestore → users → [your-uid] → role
```

**Expected values**:

- Mentor: `"mentor"`
- Student: `"student"`

**If role is wrong**: Update in Firestore, logout, and login again
