# 🔥 CREATE MISSING INDEX - Form Submissions (Mentor)

## ✅ What You Have:

- ✅ form_submissions (studentId + submittedAt) - For students
- ✅ mentorship_forms (mentorId + createdAt) - For mentor profiles
- ✅ reviews (mentorId + createdAt) - For reviews

## ❌ What You're Missing:

- ❌ **form_submissions (mentorId + submittedAt)** - For mentor to view submissions

This is why Test #2 and #3 are failing!

---

## 🚀 CREATE IT NOW (1 minute):

### Steps:

1. **In Firebase Console** (you're already there!)
2. Click **"Add index"** button (top right, blue button)
3. Fill in the form:

```
Collection ID: form_submissions

Fields to index:
1. mentorId - Ascending ↑
2. submittedAt - Descending ↓
3. __name__ - Descending ↓
```

4. Click **"Create"**
5. Wait 2-5 minutes for status to change from "Building" to "Enabled"

---

## 📋 Exact Form Values:

**Collection ID:** (dropdown)

```
form_submissions
```

| **Field path** | **Query scope** | **Order**  |
| -------------- | --------------- | ---------- |
| mentorId       | Collection      | Ascending  |
| submittedAt    | Collection      | Descending |
| **name**       | Collection      | Descending |

---

## ⏱️ After Creation:

1. **Wait** - Status will show "Building..." (2-5 minutes)
2. **Refresh** - Page updates to "Enabled"
3. **Go to terminal** - Press **'R'** to hot restart app
4. **Test #2** - Login as mentor → Submissions
5. **✅ WORKS!** - No more error!

---

## 🎯 When Done, You'll Have 4 Indexes:

1. ✅ reviews (mentorId + createdAt)
2. ✅ form_submissions (studentId + submittedAt) ← For students
3. ✅ mentorship_forms (mentorId + createdAt)
4. 🆕 form_submissions (mentorId + submittedAt) ← **CREATE THIS NOW!**

---

## 💡 Why You Need This:

**Your Code:**

```dart
_firestore
  .collection('form_submissions')
  .where('mentorId', isEqualTo: mentorId)  // ← Needs mentorId
  .orderBy('submittedAt', descending: true) // ← Needs submittedAt
```

**Firestore Rule:**
`where()` + `orderBy()` = composite index required!

---

**CREATE IT NOW! Click "Add index" button! ⚡**
