# Firebase Firestore Rules - Check and Fix

## 🚨 Possible Issue: Firestore Security Rules

Your empty Firestore database might be due to security rules blocking writes.

## How to Check Firestore Rules:

1. In Firebase Console
2. Click **Firestore Database** (left sidebar)
3. Click the **"Rules"** tab at the top (next to "Data")
4. Check what rules are set

## ✅ Correct Rules for Development:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow authenticated users to read and write their own data
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }

    // Allow authenticated users to access all documents (for MVP)
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## ❌ Wrong Rules (TOO RESTRICTIVE):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;  // ← BLOCKS EVERYTHING!
    }
  }
}
```

## 🔧 How to Fix:

1. Go to **Firestore Database** → **Rules** tab
2. Replace with the correct rules above
3. Click **"Publish"**
4. Wait a few seconds for rules to update
5. Try registering a new user in the app

---

## Next Steps:

1. **Check Authentication first** (see if users exist there)
2. **Check Firestore Rules** (see if writes are blocked)
3. **Re-register** a test account to see if Firestore document gets created

Please:

1. Click **"Authentication"** in left sidebar → Share screenshot
2. Click **Firestore Database** → **"Rules"** tab → Share what you see
