# How to Check User Role in Firebase

Follow these steps to verify what role is actually stored for your account:

## 🔍 Method 1: Firebase Console (Recommended)

### Step 1: Open Firebase Console

1. Go to: https://console.firebase.google.com
2. Click on your project: **mentorship-app-80f31**

### Step 2: Check Firestore Database

1. In left sidebar, click **Firestore Database**
2. You should see your collections listed

### Step 3: Find Your User Document

1. Click on the **users** collection
2. Look for a document with your email address
3. OR search for documents and filter by your email

### Step 4: Check the Role Field

Look for the `role` field in your user document:

```
users/
  └─ [YOUR_USER_ID]/
      ├─ uid: "abc123..."
      ├─ email: "your-mentor-email@example.com"
      ├─ name: "Your Name"
      ├─ role: "???"  ← CHECK THIS!
      ├─ expertise: [...]
      ├─ interests: [...]
      └─ createdAt: timestamp
```

**What it should be**:

- For Mentor: `role: "mentor"` (lowercase)
- For Student: `role: "student"` (lowercase)

**If the role is wrong**:

- Click on the document
- Click **Edit field**
- Change `role` to `"mentor"` (with quotes)
- Click **Update**

---

## 🔍 Method 2: Check Debug Logs

I've added debug logging to the app. After you login, check the terminal/console:

```
============= LOGIN DEBUG =============
User ID: abc123...
User Email: your-email@example.com
User Name: Your Name
User Role: student  ← THIS SHOWS THE ACTUAL ROLE
Is Mentor: false
Is Student: true
======================================
ROUTING TO: Student Dashboard
```

**What to look for**:

- `User Role:` should be `"mentor"` for mentor accounts
- `Is Mentor:` should be `true` for mentor accounts
- If it shows `student` but you expected `mentor`, the database has wrong data

---

## 🔍 Method 3: Check Authentication vs Firestore

### Firebase Authentication (Email List)

1. Go to Firebase Console
2. Click **Authentication** in left sidebar
3. Click **Users** tab
4. Find your email in the list
5. Note the **User UID**

### Firestore Document

1. Go to **Firestore Database**
2. Click **users** collection
3. Find the document with the same **User UID**
4. Check if `role` field exists and is correct

---

## 🐛 Common Issues

### Issue 1: User Document Doesn't Exist

**Symptom**: Can login but no data in Firestore
**Solution**:

```
Re-register the account - it will create the Firestore document
```

### Issue 2: Role Field is Wrong

**Symptom**: Document exists but role is "student" instead of "mentor"
**Solution**:

```
Manually edit in Firebase Console:
1. Firestore → users → [your-doc] → Edit
2. Change role to "mentor"
3. Save
4. Logout and login again in app
```

### Issue 3: Role Field is Missing

**Symptom**: Document exists but no "role" field
**Solution**:

```
Add the field in Firebase Console:
1. Firestore → users → [your-doc] → Add field
2. Field: "role"
3. Type: string
4. Value: "mentor"
5. Save
4. Logout and login again in app
```

---

## ✅ Quick Fix Steps

If you want to fix this quickly:

### Option A: Update Existing User in Firestore

1. Go to Firebase Console → Firestore
2. Find your user document in `users` collection
3. Edit the `role` field to `"mentor"`
4. Save
5. Logout from app
6. Login again
7. Check debug logs

### Option B: Delete and Re-register

1. **Firebase Console → Authentication**: Delete your user
2. **Firebase Console → Firestore → users**: Delete your user document
3. **In App**: Register as new user
4. **During registration**: Choose "Mentor" role
5. Complete registration
6. Check if it goes to Mentor Dashboard

---

## 📱 Testing Steps

After fixing the role in Firebase:

1. **Logout** from the app (if logged in)
2. **Close** the app completely
3. **Reopen** the app
4. **Login** with your credentials
5. **Watch the terminal** for debug output
6. **Check** which dashboard appears

---

## 🎯 Expected Debug Output (for Mentor)

```
============= LOGIN DEBUG =============
User ID: abc123...
User Email: mentor@example.com
User Name: John Mentor
User Role: mentor  ← Should be "mentor"
Is Mentor: true    ← Should be true
Is Student: false  ← Should be false
======================================
ROUTING TO: Mentor Dashboard  ← Should route here
```

---

## 📞 Quick Reference

**Firebase Console**: https://console.firebase.google.com  
**Project**: mentorship-app-80f31  
**Check**: Firestore Database → users → [your-uid] → role field  
**Should be**: `"mentor"` (lowercase, with quotes in database)

---

**Next Step**: Login now and check the debug output in the terminal!
