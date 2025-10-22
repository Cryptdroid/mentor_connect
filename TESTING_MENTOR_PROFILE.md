# 🧪 Mentor Profile - Quick Testing Guide

## ✅ What to Test Right Now

### Test 1: View Mentor Profile (Student Account)

**Login:** student1@gmail.com

**Steps:**

1. From Student Dashboard → Click "Browse Mentors"
2. You should see mentor1@gmail.com in the list
3. Click on the mentor card
4. **Expected Result:**
   - Beautiful purple gradient header
   - Mentor name displayed
   - Star rating (0.0 currently)
   - "Message" and "Review" buttons
   - Three tabs: About, Forms, Reviews

### Test 2: About Tab

**While on mentor profile:**

1. Make sure "About" tab is selected (default)
2. **Check for:**
   - Bio section (if mentor has bio)
   - Expertise chips (skills/topics)
   - Contact information card with email
   - Statistics cards (Mentees: 0, Sessions: 0)

### Test 3: Forms Tab

**While on mentor profile:**

1. Click "Forms" tab
2. **Expected Result:**
   - Should see the form created by mentor
   - Form title and description displayed
   - Question count shown (e.g., "5 questions")
   - Green "Accepting Applications" badge
   - Click on form card → Should navigate to Fill Form screen

### Test 4: Duplicate Prevention

**After clicking a form:**

1. Fill out the form and submit (if form fill screen is ready)
2. Return to mentor profile
3. Click same form again
4. **Expected Result:**
   - Red SnackBar appears: "You have already applied to this mentor"
   - Should NOT navigate to fill form again

### Test 5: Reviews Tab

**While on mentor profile:**

1. Click "Reviews" tab
2. **Expected Result:**
   - Empty state with icon
   - Text: "No reviews yet"
   - Subtext: "Be the first to review this mentor"

### Test 6: Action Buttons

**From mentor profile header:**

**Message Button:**

1. Click "Message" button
2. **Expected:** SnackBar: "Chat feature coming soon"

**Review Button:**

1. Click "Review" (⭐) button
2. **Expected:** Navigate to Add Review screen

---

## 🔍 What to Check in Firebase Console

### Firestore Database:

**Collection: users**

- mentor1@gmail.com document:
  - ✅ role: "mentor"
  - ✅ name: "..."
  - ✅ email: "mentor1@gmail.com"
  - ✅ expertise: [...]

**Collection: mentorship_forms**

- Should have at least 1 document:
  - ✅ mentorId: (mentor's uid)
  - ✅ title: "..."
  - ✅ isActive: true
  - ✅ questions: [...]

**Collection: reviews** (if any)

- Reviews with mentorId matching mentor1

---

## 🎨 Visual Checks

### Header Should Have:

- ✅ Purple gradient background
- ✅ Large circular profile picture (or initial "M")
- ✅ Mentor name in white, bold text
- ✅ Star icon + rating number + review count
- ✅ Two rounded buttons: "Message" and "Review"

### Tabs Should Have:

- ✅ Sticky tab bar (stays visible when scrolling)
- ✅ Three tabs: About, Forms, Reviews
- ✅ Active tab highlighted in purple
- ✅ Smooth scroll between tabs

### Form Cards Should Have:

- ✅ Icon in colored circle (left side)
- ✅ Form title (bold)
- ✅ Question count subtitle
- ✅ Description text (2 lines max)
- ✅ Green badge: "Accepting Applications"
- ✅ Arrow icon (right side)
- ✅ Tap effect on click

---

## 🐛 Known Issues / Expected Behavior

### Index Warning in Console:

You might see:

```
[Firestore]: The query requires an index
```

**This is NORMAL for some queries.** Click the provided link to create the index in Firebase Console.

### Chat Not Working:

"Message" button shows "coming soon" - this is expected. Chat feature needs implementation.

### Empty Stats:

Mentees and Sessions show "0" - this is correct until we track actual mentorship relationships.

---

## 📱 Navigation Flow

```
Student Dashboard
    ↓
[Browse Mentors Button]
    ↓
Browse Mentors Screen (List of mentors)
    ↓
[Click Mentor Card]
    ↓
→ MENTOR PROFILE ← (NEW!)
    │
    ├─ [About Tab] → Bio, Expertise, Contact
    │
    ├─ [Forms Tab] → Active Forms List
    │       ↓
    │   [Click Form Card]
    │       ↓
    │   Fill Form Screen (if ready)
    │       ↓
    │   [Submit Form]
    │       ↓
    │   Return to Profile
    │       ↓
    │   [Click Same Form] → "Already Applied" message ✅
    │
    └─ [Reviews Tab] → Student Reviews (empty for now)
```

---

## 🔧 If Something Doesn't Work

### Profile Doesn't Load:

1. Check internet connection
2. Verify mentor exists in Firestore (users collection)
3. Check console for errors
4. Try hot reload (press 'r' in terminal)

### Forms Don't Show:

1. Verify form exists in Firestore (mentorship_forms collection)
2. Check isActive: true
3. Verify mentorId matches mentor's uid
4. Check console for Firestore errors

### Already Applied Check Fails:

1. Verify form_submissions collection exists
2. Check submission has correct studentId and mentorId
3. Clear app data and re-test

---

## ✨ Success Indicators

### You'll know it's working when:

- ✅ Profile loads with purple header
- ✅ All 3 tabs are clickable
- ✅ Forms tab shows mentor's active forms
- ✅ Form cards are tappable
- ✅ Scrolling is smooth
- ✅ Back button works
- ✅ No console errors (except index warnings)

---

## 📸 Screenshots to Take

Capture these for reference:

1. **Mentor Profile Header** - Full gradient with buttons
2. **About Tab** - Bio and expertise chips
3. **Forms Tab** - Active forms list
4. **Form Card** - Close-up of form card design
5. **Reviews Tab** - Empty state
6. **Browse Mentors** - List view before clicking

---

## 🚀 Next Testing Phase

After verifying the above works, test:

1. **Form Submission Flow:**

   - Click form from profile
   - Fill all fields
   - Submit form
   - Check Firestore for submission
   - Return and verify "already applied"

2. **Review System:**

   - Click "Review" button
   - Add review with rating
   - Return to profile
   - Check Reviews tab for new review

3. **Multiple Mentors:**
   - Register another mentor account
   - Create form
   - View both mentor profiles from student account
   - Compare display

---

## 💡 Testing Tips

- **Use Hot Reload** (press 'r') after code changes
- **Check Console** for debug messages and errors
- **Test on Both Accounts:** Student and Mentor perspectives
- **Clear Data** if testing duplicate prevention multiple times
- **Take Screenshots** of working features for documentation
- **Report Issues** with specific steps to reproduce

---

**Happy Testing! 🎉**

_If everything works as expected, the Mentor Profile feature is complete and production-ready!_
