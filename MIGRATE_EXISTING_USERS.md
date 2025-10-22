# Migrate Existing Users to Firestore

## 🚨 Problem

Your existing 3 users exist in Firebase Authentication but have NO documents in Firestore. This is why role-based routing fails.

## ✅ Solution

You have 2 options:

---

## Option 1: Delete and Re-register (EASIEST)

1. In Firebase Console → **Authentication** → Users tab
2. Delete all 3 users (click the ⋮ menu → Delete)
3. In your app, **register again** with the updated code
4. This time, Firestore documents WILL be created! 🎉

**Steps:**

```
1. Delete: mentor1@gmail.com
2. Delete: test123@gmail.com
3. Delete: mahajanchirag718@gmail.com
4. Re-register in app with same emails
5. Check Firestore → "users" collection should appear!
```

---

## Option 2: Manually Create Firestore Documents

If you want to keep the existing accounts:

1. Go to Firebase Console → **Firestore Database**
2. Click **"Start collection"**
3. Collection ID: `users`
4. For each user, create a document:

### For mentor1@gmail.com:

- Document ID: `dT6yj0yzjOZMTGcFusGAXsRP...` (copy from Auth UID)
- Fields:
  ```
  uid: "dT6yj0yzjOZMTGcFusGAXsRP..." (string)
  email: "mentor1@gmail.com" (string)
  name: "Mentor One" (string)
  role: "mentor" (string)
  expertise: [] (array)
  interests: [] (array)
  createdAt: October 21, 2025 (timestamp)
  emailVerified: false (boolean)
  bio: "" (string)
  profileImageUrl: "" (string)
  rating: 0 (number)
  ```

### For test123@gmail.com:

- Document ID: `ayujw8ovZnO1Uxl7Dx7TnandL...` (copy from Auth UID)
- Same fields as above, change email, name, and role to "student"

### For mahajanchirag718@gmail.com:

- Document ID: `Tr6CUWLZvfXJs0MoSAabbQn...` (copy from Auth UID)
- Same fields as above, choose mentor or student role

---

## Recommendation: Option 1 (Delete and Re-register)

**Why?** It's faster and ensures everything is set up correctly with the fixed code.

After re-registering, your Firestore should look like:

```
📁 users (collection)
  📄 <uid1> (document)
    - email: "mentor1@gmail.com"
    - role: "mentor"
    - name: "..."
  📄 <uid2> (document)
    - email: "test123@gmail.com"
    - role: "student"
    - name: "..."
```

Then role-based routing will work! 🎉
