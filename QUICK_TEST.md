# Quick Test Script - 5 Minutes

Use this for rapid feature testing. For comprehensive testing, see TESTING_GUIDE.md.

## ⚡ Quick Start (1 min)

1. **Login**:
   - Email: `test123@gmail.com`
   - Password: (your password)
   - ✅ Should reach dashboard

---

## 🔔 Test Notifications (1 min)

### Via Firebase Console:

1. Open: https://console.firebase.google.com
2. Select project: `mentorship-app-80f31`
3. Go to Firestore Database
4. Collection: `notifications` → Add Document

**Quick Notification to Add**:

```
Document ID: (auto)
Fields:
- notificationId: "test_001"
- userId: "YOUR_USER_ID" (get from auth)
- title: "Test Notification"
- body: "This is a test notification"
- type: "general"
- isRead: false
- createdAt: (timestamp - now)
```

**Test in App**:

- Tap Notifications tab
- Should see notification instantly
- Swipe to delete
- ✅ Real-time working!

---

## 📋 Test Forms - MENTOR (2 min)

1. **Create Simple Form**:
   - Navigate to Mentor Dashboard
   - Tap "Create Form"
   - Fill:
     ```
     Title: "Quick Test Form"
     Description: "Testing form creation"
     Category: "Technology"
     ```
2. **Add 2 Questions**:

   **Q1**:

   - Type: Short Text
   - Question: "What's your name?"
   - Required: Yes
   - Tap "Add Question"

   **Q2**:

   - Type: Single Choice
   - Question: "Experience level?"
   - Options: "Beginner", "Intermediate", "Advanced"
   - Required: Yes
   - Tap "Add Question"

3. **Save**:
   - Tap "Create Form"
   - ✅ Should show success

---

## 📝 Test Forms - STUDENT (1 min)

1. **Fill Form**:

   - Go to Browse Mentors
   - Find mentor with forms
   - Tap on form
   - Fill all questions
   - Tap "Submit Application"
   - ✅ Should show success

2. **Verify in Firebase**:
   - Firestore → `form_submissions`
   - ✅ Should see your submission

---

## 💬 Quick Chat Test (30 sec)

1. Tap Chat tab
2. If chats exist, tap one
3. Send: "Test message"
4. ✅ Should appear instantly

---

## 👤 Profile Test (30 sec)

1. Tap Profile tab
2. ✅ Should show user info
3. Tap Edit Profile
4. ✅ Should load edit screen

---

## ✅ Success Criteria

All these should work:

- [x] Login successful
- [x] Notifications appear in real-time
- [x] Can create form with questions
- [x] Can fill and submit form
- [x] Chat messages send
- [x] Profile displays

---

## 🐛 If Something Breaks

1. **Check Terminal**: Look for errors
2. **Check Firebase Console**: Verify data
3. **Restart App**: `r` in terminal for hot reload, `R` for full restart
4. **Check TESTING_GUIDE.md** for detailed steps

---

## 🎯 What's Working Now

✅ **Authentication**: Login, Register, Role Selection
✅ **Notifications**: Real-time, Mark Read, Delete
✅ **Forms - Create**: Dynamic questions, 5 types
✅ **Forms - Fill**: Student can fill & submit
✅ **Chat**: Basic messaging
✅ **Profile**: View user info
✅ **Dashboards**: Role-based views

---

## 🚧 Coming Next

- My Submissions Screen (student view)
- Form Submissions Screen (mentor view)
- Submission Detail with feedback
- Resources screens
- Reviews screens
- Meeting scheduling

---

**Estimated Test Time: 5 minutes**
**For Full Testing: See TESTING_GUIDE.md**
