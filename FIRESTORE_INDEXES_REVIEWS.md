# Firestore Indexes - Reviews Collection

## Required Index for Reviews Screen

When you open the Reviews screen for the first time, you'll see an error like:

```
Error: [cloud_firestore/failed-precondition] The query requires an index.
```

This is **NORMAL** and **EXPECTED**. Follow these steps to create the required index.

---

## Method 1: Using the Error URL (EASIEST) ⭐

1. **Copy the URL** from the error message shown in the app
2. **Paste it in your browser**
3. Click **"Create Index"** in Firebase Console
4. Wait 2-5 minutes for the index to build
5. **Hot restart** your app (press `R` in terminal)

The error message contains a direct link to create the index automatically!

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

**Collection ID:** `reviews`

**Fields to index:**

1. **revieweeId** → Ascending
2. **createdAt** → Descending

**Query scope:** Collection

### Step 3: Wait for Index to Build

- Status will show **"Building"** (orange)
- Wait 2-5 minutes
- Status changes to **"Enabled"** (green)
- You're done!

---

## Why This Index is Needed

The reviews screen uses this query:

```dart
_firestore
  .collection('reviews')
  .where('revieweeId', isEqualTo: userId)
  .orderBy('createdAt', descending: true)
```

Firestore requires a **composite index** for:

- Filtering by `revieweeId` (where clause)
- Sorting by `createdAt` (orderBy clause)

Without this index, the query will fail.

---

## Additional Indexes (Optional)

### For Reviewer's Reviews (if implemented)

**Collection:** `reviews`
**Fields:**

1. **reviewerId** → Ascending
2. **createdAt** → Descending

This would optimize queries for "reviews written by a user".

---

## Verification Steps

After creating the index:

1. **Hot restart** the app (press `R`)
2. Go to **My Reviews** (for mentors) or view a mentor's reviews (for students)
3. **Verify:** No more "requires an index" error
4. **Verify:** Reviews load successfully
5. **Verify:** Reviews are sorted by newest first

---

## Troubleshooting

### Error persists after creating index

**Solutions:**

1. Wait a bit longer (indexes can take up to 10 minutes)
2. Refresh Firebase Console to check index status
3. Make sure index shows **"Enabled"** (green)
4. Try **full restart** of app (stop and run again)

### Multiple index errors

If you see index errors for different collections:

1. Create **all** required indexes
2. Use error URLs for each one
3. Wait for all to complete
4. Then hot restart

### Can't access Firebase Console

1. Make sure you're logged in with the correct Google account
2. Check that you have Editor/Owner permissions on the project
3. Verify you're in the correct Firebase project

---

## Complete Index List for MentorConnect

For the entire app, you need these composite indexes:

### 1. Reviews (revieweeId + createdAt) ⚠️ REQUIRED

- **Collection:** `reviews`
- **Fields:** revieweeId (Asc), createdAt (Desc)
- **Used by:** Reviews screen (mentor & student profiles)

### 2. Notifications (userId + createdAt)

- **Collection:** `notifications`
- **Fields:** userId (Asc), createdAt (Desc)
- **Used by:** Notifications screen

### 3. Notifications Unread (userId + isRead + createdAt)

- **Collection:** `notifications`
- **Fields:** userId (Asc), isRead (Asc), createdAt (Desc)
- **Used by:** Unread notification count

### 4. Mentorships - Mentor View (mentorId + status + acceptedAt)

- **Collection:** `mentorships`
- **Fields:** mentorId (Asc), status (Asc), acceptedAt (Desc)
- **Used by:** My Mentees screen

### 5. Mentorships - Student View (studentId + status + acceptedAt)

- **Collection:** `mentorships`
- **Fields:** studentId (Asc), status (Asc), acceptedAt (Desc)
- **Used by:** Student dashboard

---

## Index Build Times

| Collections Size | Estimated Build Time |
| ---------------- | -------------------- |
| 0-100 reviews    | 1-2 minutes          |
| 100-1000 reviews | 2-5 minutes          |
| 1000+ reviews    | 5-10 minutes         |

---

## Quick Reference

**Index Configuration:**

```
Collection: reviews
Field 1: revieweeId (Ascending)
Field 2: createdAt (Descending)
Query Scope: Collection
```

---

**Status:** ⚠️ REQUIRED - Create immediately to use reviews  
**Priority:** HIGH - Reviews screen won't work without it  
**Time Required:** 2-5 minutes  
**Next Step:** Copy error URL from app → Paste in browser → Click "Create Index"
