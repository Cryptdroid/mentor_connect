# Firestore Indexes - Notifications Collection

## Required Index for Notifications Screen

When you open the Notifications screen for the first time, you'll see an error like:

```
Error: [cloud_firestore/failed-precondition] The query requires an index.
```

This is **NORMAL** and **EXPECTED**. Follow these steps to create the required index.

---

## Method 1: Using the Error URL (EASIEST)

1. **Copy the URL** from the error message that appears in the app
2. **Paste it in your browser**
3. Click **"Create Index"** in Firebase Console
4. Wait 2-5 minutes for the index to build
5. **Hot restart** your app (press `R` in terminal)

The URL looks like:

```
https://console.firebase.google.com/v1/r/project/mentorship-app-xxxxx/firestore/indexes?create_composite=...
```

---

## Method 2: Manual Creation in Firebase Console

If you don't have the error URL, create the index manually:

### Step 1: Go to Firebase Console

1. Open [Firebase Console](https://console.firebase.google.com)
2. Select your project: **mentorship-app-xxxxx**
3. Click **Firestore Database** in left sidebar
4. Click **Indexes** tab at the top

### Step 2: Create the Index

Click **"Create Index"** and enter:

**Collection ID:** `notifications`

**Fields to index:**

1. **userId** → Ascending
2. **createdAt** → Descending

**Query scope:** Collection

### Step 3: Wait for Index to Build

- Status will show **"Building"** (orange)
- Wait 2-5 minutes
- Status changes to **"Enabled"** (green)
- You're done!

---

## Why This Index is Needed

The notifications screen uses this query:

```dart
_firestore
  .collection('notifications')
  .where('userId', isEqualTo: userId)
  .orderBy('createdAt', descending: true)
  .limit(50)
```

Firestore requires a **composite index** for:

- Filtering by `userId` (where clause)
- Sorting by `createdAt` (orderBy clause)

Without this index, the query will fail.

---

## Additional Indexes (Optional but Recommended)

### For Unread Notifications Count

**Collection:** `notifications`
**Fields:**

1. **userId** → Ascending
2. **isRead** → Ascending
3. **createdAt** → Descending

This optimizes queries like:

```dart
.where('userId', isEqualTo: userId)
.where('isRead', isEqualTo: false)
```

---

## Verification Steps

After creating the index:

1. **Hot restart** the app (press `R`)
2. Go to **Notifications** screen
3. **Verify:** No more "requires an index" error
4. **Verify:** Notifications load successfully
5. **Verify:** Notifications are sorted by newest first

---

## Troubleshooting

### Error persists after creating index

**Solutions:**

1. Wait a bit longer (indexes can take up to 10 minutes)
2. Refresh Firebase Console to check index status
3. Make sure index shows **"Enabled"** (green)
4. Try **full restart** of app (stop and run again)

### Multiple index errors

If you see multiple index errors:

1. Create **all** required indexes
2. Use error URLs for each one
3. Wait for all to complete
4. Then hot restart

### Can't find Indexes tab

1. Make sure you're in **Firestore Database** (not Realtime Database)
2. Look for tabs: Data, Rules, **Indexes**, Usage
3. If still missing, check your Firebase project permissions

---

## Index Build Times

| Collections Size | Estimated Build Time |
| ---------------- | -------------------- |
| 0-1000 docs      | 1-2 minutes          |
| 1000-10000 docs  | 2-5 minutes          |
| 10000+ docs      | 5-10 minutes         |

---

## Complete Index List

For the entire MentorConnect app, you need these composite indexes:

### 1. Notifications (userId + createdAt)

- **Collection:** `notifications`
- **Fields:** userId (Asc), createdAt (Desc)

### 2. Notifications Unread (userId + isRead + createdAt)

- **Collection:** `notifications`
- **Fields:** userId (Asc), isRead (Asc), createdAt (Desc)

### 3. Mentorships - Mentor View (mentorId + status + acceptedAt)

- **Collection:** `mentorships`
- **Fields:** mentorId (Asc), status (Asc), acceptedAt (Desc)

### 4. Mentorships - Student View (studentId + status + acceptedAt)

- **Collection:** `mentorships`
- **Fields:** studentId (Asc), status (Asc), acceptedAt (Desc)

### 5. Reviews (revieweeId + createdAt)

- **Collection:** `reviews`
- **Fields:** revieweeId (Asc), createdAt (Desc)

---

**Status:** ✅ Essential for notifications to work  
**Priority:** HIGH - Create immediately when error appears  
**Time Required:** 2-5 minutes
