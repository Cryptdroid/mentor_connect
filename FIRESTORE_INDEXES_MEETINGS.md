# Firestore Indexes for Meetings Feature

## Required Indexes

The meetings feature requires composite indexes in Firebase Firestore to efficiently query meetings data.

### Method 1: Using Error URL (Recommended - Easiest)

1. Run the app and navigate to the Meetings List screen
2. When Firestore throws the index error, it will show an error message with a link
3. Click the link in the error message (or copy it from logs)
4. The link will take you directly to Firebase Console with all index details pre-filled
5. Click "Create Index" and wait for it to build

### Method 2: Manual Creation via Firebase Console

If you prefer to create the indexes manually:

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Navigate to **Firestore Database** → **Indexes** tab
4. Click **"Create Index"**

Create the following indexes:

#### Index 1: For Pending Meetings Query

- **Collection ID**: `meetings`
- **Fields to index**:
  - `participants` (Arrays)
  - `status` (Ascending)
  - `dateTime` (Ascending)
- **Query scope**: Collection

#### Index 2: For User Meetings Query

- **Collection ID**: `meetings`
- **Fields to index**:
  - `participants` (Arrays)
  - `dateTime` (Ascending)
- **Query scope**: Collection

## Why These Indexes Are Needed

### Query 1: Get User's Pending Meetings

```dart
_firestore
  .collection('meetings')
  .where('participants', arrayContains: userId)
  .where('status', isEqualTo: 'pending')
  .orderBy('dateTime', descending: false)
```

This query combines:

- Array membership check (`participants` contains userId)
- Equality filter (`status` == 'pending')
- Ordering by field (`dateTime`)

Firestore requires a composite index for this combination.

### Query 2: Get User's All Meetings

```dart
_firestore
  .collection('meetings')
  .where('participants', arrayContains: userId)
  .orderBy('dateTime', descending: false)
```

This query combines:

- Array membership check (`participants` contains userId)
- Ordering by field (`dateTime`)

Firestore requires a composite index for this combination.

### Query 3: Get Meetings by Status

```dart
_firestore
  .collection('meetings')
  .where('participants', arrayContains: userId)
  .where('status', whereIn: ['accepted', 'postponed'])
  .orderBy('dateTime', descending: false)
```

This uses the same index as Query 1.

## Verification

After creating the indexes:

1. Go to Firestore Database → Indexes
2. You should see both indexes with status "Enabled"
3. If they show "Building", wait a few minutes
4. Once enabled, test the app by:
   - Opening the Meetings List screen
   - Creating a meeting
   - Viewing pending meetings
   - All tabs should load without errors

## Troubleshooting

### Index Still Building

- Large collections may take several minutes
- Refresh the page to check status
- You cannot use queries until index is fully built

### Wrong Index Configuration

1. Delete the incorrect index
2. Create a new one with correct configuration
3. Wait for it to build

### Query Still Fails

1. Check console logs for exact error message
2. Error will include link to create correct index
3. Use the link to ensure correct configuration

## Complete Index List for App

For reference, here are ALL indexes needed for the entire MentorConnect app:

1. **mentorships** (mentorId Asc, createdAt Desc)
2. **mentorships** (mentorId Asc, status Asc, createdAt Desc)
3. **mentorships** (studentId Asc, createdAt Desc)
4. **mentorships** (studentId Asc, status Asc, createdAt Desc)
5. **reviews** (revieweeId Asc, createdAt Desc)
6. **meetings** (participants Array, status Asc, dateTime Asc)
7. **meetings** (participants Array, dateTime Asc)

## Notes

- Indexes are project-specific, not app-specific
- If you have multiple environments (dev/prod), create indexes in each
- Single-field indexes are created automatically
- Composite indexes must be created manually
- No cost for creating indexes
- Indexes improve query performance significantly
