# 🔥 Firestore Indexes for Mentorships Collection

## ✅ Required Index - My Mentees Page

The "My Mentees" screen requires a composite index on the `mentorships` collection.

### Index Configuration:

**Collection ID:** `mentorships`

**Fields to Index:**

1. `mentorId` - Ascending
2. `status` - Ascending
3. `acceptedAt` - Descending

---

## 🚀 Quick Fix - 2 Methods

### Method 1: Click the Error Link (FASTEST - 30 seconds)

1. **Copy the URL from the error message** (the long URL starting with `https://console.firebase.google.com/...`)
2. **Paste it in your browser** (Chrome, Edge, etc.)
3. **Click "Create Index"** button in Firebase Console
4. **Wait 2-5 minutes** for index to build
5. **Press `R` in terminal** to hot restart the app
6. **Test My Mentees page again** ✅

---

### Method 2: Manual Creation in Firebase Console

If the error URL doesn't work:

1. **Go to Firebase Console:**

   - Visit: https://console.firebase.google.com
   - Select your project: `mentorship-app-80f31`

2. **Navigate to Firestore Database:**

   - Click "Firestore Database" in left sidebar
   - Click "Indexes" tab at the top

3. **Create Composite Index:**
   - Click **"Create Index"** button
   - **Collection ID:** `mentorships`
   - Click **"Add Field"**
4. **Add Fields (in this exact order):**

   | Field      | Order      |
   | ---------- | ---------- |
   | mentorId   | Ascending  |
   | status     | Ascending  |
   | acceptedAt | Descending |

5. **Create the Index:**

   - Click **"Create"** button
   - Status will show "Building..."
   - Wait 2-5 minutes (usually faster)
   - Status changes to "Enabled" ✅

6. **Test the App:**
   - Press `R` in terminal to hot restart
   - Navigate to My Mentees page
   - Should work now! 🎉

---

## 📊 Additional Indexes (Create if needed)

### For Student's Mentor List

If students need to see their mentors, create this index too:

**Collection ID:** `mentorships`

**Fields:**

1. `studentId` - Ascending
2. `status` - Ascending
3. `acceptedAt` - Descending

---

## 🎯 Why These Indexes Are Needed

The My Mentees screen uses this Firestore query:

```dart
FirebaseFirestore.instance
  .collection('mentorships')
  .where('mentorId', isEqualTo: currentUserId)
  .where('status', isEqualTo: 'active')
  .orderBy('acceptedAt', descending: true)
  .snapshots()
```

**Firestore requires a composite index when:**

- You filter on multiple fields (`mentorId` + `status`)
- AND you also sort/order by another field (`acceptedAt`)

---

## ⏱️ Index Build Times

| Collection Size | Expected Time |
| --------------- | ------------- |
| 0-100 docs      | 30 seconds    |
| 100-1,000 docs  | 1-2 minutes   |
| 1,000-10,000    | 2-5 minutes   |
| 10,000+         | 5-15 minutes  |

💡 **Tip:** Your app likely has very few mentorships right now, so index should build in under 1 minute!

---

## ✅ Verification Steps

After creating the index:

1. **Check Index Status:**

   - In Firebase Console → Firestore → Indexes tab
   - Look for "mentorships" collection
   - Status should say "Enabled" (green)

2. **Test the Feature:**

   - Hot restart app (`R` in terminal)
   - Login as mentor
   - Go to My Mentees page
   - Should load without errors ✅

3. **Verify Data Appears:**
   - If you've accepted students, they should appear
   - Cards show student name, email, acceptance date
   - Can click for details modal

---

## 🐛 Troubleshooting

### Index still building after 10 minutes?

- Refresh the Indexes page in Firebase Console
- Check your internet connection
- Try creating the index again

### Index created but still getting error?

- Make sure field names match exactly: `mentorId`, `status`, `acceptedAt`
- Check field order: mentorId → status → acceptedAt
- Hot restart the app (don't just hot reload)

### Wrong collection name?

- Collection must be named `mentorships` (plural)
- Check Firestore console to verify collection exists

### No mentorships appear after fixing?

- You need to accept a NEW student AFTER the mentorship system was implemented
- Old acceptances (before the fix) won't have mentorship documents
- Solution: Accept a new student or re-accept an existing one

---

## 📝 Index Creation Command (Alternative)

If you prefer Firebase CLI:

```bash
# Install Firebase CLI if not already
npm install -g firebase-tools

# Login to Firebase
firebase login

# Deploy indexes from firestore.indexes.json
firebase deploy --only firestore:indexes
```

**firestore.indexes.json:**

```json
{
  "indexes": [
    {
      "collectionGroup": "mentorships",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "mentorId", "order": "ASCENDING" },
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "acceptedAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "mentorships",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "studentId", "order": "ASCENDING" },
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "acceptedAt", "order": "DESCENDING" }
      ]
    }
  ]
}
```

---

## ✅ Status After Fix

Once index is created:

- ✅ My Mentees page loads instantly
- ✅ Shows all accepted students
- ✅ Sorted by acceptance date (newest first)
- ✅ Real-time updates when new students accepted
- ✅ No more index errors

---

## 🎉 Next Steps

After creating the index:

1. ✅ Wait for "Enabled" status in Firebase Console
2. ✅ Hot restart app (`R` in terminal)
3. ✅ Test My Mentees page
4. ✅ Accept a new student to create mentorship
5. ✅ Verify student appears in My Mentees list
6. ✅ Continue testing other features!

---

**Quick Action:** Copy the error URL → Paste in browser → Click "Create Index" → Wait 2 min → Restart app → Done! 🚀
