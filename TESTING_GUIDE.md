# Testing Guide - Mentorship App

This guide will help you test all the implemented features in the mentorship app.

## Prerequisites

- App running on emulator: `flutter run -d emulator-5554`
- Test account: `test123@gmail.com` (password you set during registration)

## 🔐 Authentication Features

### Test Login & Registration

1. **Launch app** - Should show splash screen, then login screen
2. **Register new account**:

   - Tap "Don't have an account? Sign Up"
   - Fill in: Name, Email, Password, Confirm Password
   - Tap "Register"
   - Choose role: Student or Mentor
   - Should redirect to dashboard

3. **Login existing account**:

   - Email: `test123@gmail.com`
   - Password: (your password)
   - Should redirect to dashboard based on role

4. **Forgot Password**:
   - Tap "Forgot Password?"
   - Enter email
   - Check email for reset link

### Test Navigation

- Dashboard should load with appropriate widgets for role
- Bottom nav should work: Home, Chat, Notifications, Profile

---

## 📋 Mentorship Forms (NEW - Just Implemented!)

### As a MENTOR - Create Forms

1. **Navigate to Create Form**:

   - Login as mentor
   - Go to Mentor Dashboard
   - Tap "Create Form" or navigate to Forms section

2. **Create a Sample Form**:

   ```
   Form Title: "Software Engineering Mentorship Application"
   Description: "Apply to join my software engineering mentorship program"
   Category: "Technology"
   ```

3. **Add Questions** (test all types):

   **Question 1 (Text)**:

   - Type: Short Text
   - Question: "What is your full name?"
   - Required: Yes

   **Question 2 (Textarea)**:

   - Type: Long Text
   - Question: "Tell me about your programming experience"
   - Required: Yes

   **Question 3 (Radio)**:

   - Type: Single Choice
   - Question: "What is your current education level?"
   - Options: "High School", "Undergraduate", "Graduate", "Professional"
   - Required: Yes

   **Question 4 (Checkbox)**:

   - Type: Multiple Choice
   - Question: "Which programming languages do you know?"
   - Options: "Python", "JavaScript", "Java", "C++", "Go"
   - Required: No

   **Question 5 (Dropdown)**:

   - Type: Dropdown
   - Question: "How many hours per week can you commit?"
   - Options: "1-3 hours", "4-6 hours", "7-10 hours", "10+ hours"
   - Required: Yes

4. **Test Form Creation**:
   - Tap "Create Form"
   - Should show success message
   - Should save to Firestore

### As a STUDENT - Fill Forms

1. **Browse Mentors**:

   - Login as student
   - Go to "Browse Mentors"
   - Find a mentor who has created forms
   - Tap on mentor profile

2. **Fill Application Form**:
   - Tap "View Forms" or similar button
   - Select a form to fill
   - Answer all questions:
     - Text fields: Type responses
     - Radio buttons: Select one option
     - Checkboxes: Select multiple options
     - Dropdown: Choose from list
3. **Test Validation**:

   - Try submitting without filling required fields
   - Should show validation errors
   - Fill all required fields
   - Tap "Submit Application"
   - Should show success message

4. **Verify Submission**:
   - Check Firestore Console
   - Collection: `form_submissions`
   - Should see your submission with all responses

---

## 🔔 Notifications

### Test Real-time Notifications

1. **Create Notifications** (use Firestore Console):

   - Go to Firebase Console → Firestore
   - Collection: `notifications`
   - Add document:

   ```json
   {
     "notificationId": "notif_123",
     "userId": "YOUR_USER_ID",
     "title": "New Message",
     "body": "You have a new message from John",
     "type": "message",
     "isRead": false,
     "relatedId": "chat_123",
     "createdAt": (current timestamp)
   }
   ```

2. **View Notifications**:

   - Tap Notifications icon in bottom nav
   - Should see notification appear in real-time
   - Badge should show unread count

3. **Mark as Read**:

   - Tap on notification
   - Should mark as read
   - Badge count should decrease

4. **Delete Notification**:

   - Swipe notification left or right
   - Should delete and disappear

5. **Mark All as Read**:
   - Tap "Mark All as Read" button
   - All notifications should be marked read

### Test Notification Types

Create different notification types to test icons:

- `message` - Message icon
- `meeting` - Calendar icon
- `form` - Description icon
- `submission` - Assignment icon
- `review` - Star icon
- `general` - Notifications icon

---

## 💬 Chat Features

### Test Chat Functionality

1. **Start New Chat**:

   - Go to Chat tab
   - Tap "+" to start new chat
   - Select a user
   - Send message

2. **Send Messages**:

   - Type message
   - Tap send
   - Should appear in chat immediately

3. **Real-time Updates**:
   - Open same chat on two devices
   - Send message from one
   - Should appear on other in real-time

---

## 👤 Profile & Settings

### Test Profile Features

1. **View Profile**:

   - Tap Profile in bottom nav
   - Should show user info

2. **Edit Profile**:

   - Tap "Edit Profile"
   - Update: Name, Bio, Phone
   - Upload profile image (if implemented)
   - Save changes

3. **Settings**:
   - Tap Settings
   - Test theme toggle (if implemented)
   - Test notification settings

---

## 🔍 Search & Browse

### Test Mentor Browsing (Students)

1. **Browse All Mentors**:

   - Go to "Browse Mentors"
   - Should see list of mentors
   - Each mentor shows: Name, Expertise, Rating

2. **Search Mentors**:

   - Use search bar
   - Filter by expertise/category
   - Results should update

3. **View Mentor Profile**:
   - Tap on mentor
   - Should show full profile
   - View expertise, bio, rating

---

## 📊 Dashboard Features

### Mentor Dashboard

- View total mentees
- View pending form submissions
- View upcoming meetings
- Quick actions: Create Form, Schedule Meeting

### Student Dashboard

- View enrolled mentors
- View submitted applications
- View upcoming meetings
- Quick actions: Browse Mentors, View Submissions

---

## 🐛 Known Issues to Test

### Auth

- ✅ PigeonUserDetails error - FIXED with 3-layer suppression
- Test: Login/Register multiple times

### Forms

- Test: Creating forms with many questions
- Test: Filling forms with all question types
- Test: Required field validation
- Test: Multiple choice selections

### Notifications

- Test: Real-time updates
- Test: Badge count accuracy
- Test: Navigation from notifications

---

## 📱 Firebase Console Verification

After each test, verify in Firebase Console:

1. **Authentication**:

   - Users → Should see registered users

2. **Firestore**:
   - `users` → User profiles
   - `mentorship_forms` → Created forms
   - `form_submissions` → Student submissions
   - `notifications` → User notifications
   - `chats` → Chat conversations
   - `messages` → Chat messages

---

## 🧪 Test Scenarios

### Scenario 1: Complete Mentorship Application Flow

1. Mentor creates form
2. Student browses mentors
3. Student fills and submits form
4. Mentor receives notification
5. Mentor views submission
6. Mentor accepts/rejects

### Scenario 2: Chat Communication

1. Student finds mentor
2. Student starts chat
3. Exchange messages
4. Both receive notifications

### Scenario 3: Multi-user Testing

1. Create 2 accounts (1 mentor, 1 student)
2. Mentor creates form
3. Student applies
4. Test real-time updates

---

## 📝 Testing Checklist

- [ ] Login works
- [ ] Register works
- [ ] Email verification sent
- [ ] Password reset works
- [ ] Mentor can create forms
- [ ] All question types work
- [ ] Form validation works
- [ ] Student can fill forms
- [ ] Form submission saves
- [ ] Notifications appear real-time
- [ ] Notification actions work
- [ ] Chat messages send/receive
- [ ] Profile displays correctly
- [ ] Browse mentors works
- [ ] Dashboard loads data
- [ ] Navigation works
- [ ] Error handling works

---

## 🚀 Performance Testing

- [ ] App loads in < 3 seconds
- [ ] Smooth scrolling on lists
- [ ] Images load properly
- [ ] No memory leaks
- [ ] Real-time updates are instant
- [ ] Form submission is fast

---

## 💡 Tips for Testing

1. **Use Firebase Console** - Monitor data changes in real-time
2. **Test Offline** - See how app handles no internet
3. **Test Error Cases** - Invalid inputs, network errors
4. **Test Edge Cases** - Empty lists, very long text, special characters
5. **Multi-device** - Test real-time features on 2 devices

---

## 🎯 Next Features to Test (Coming Soon)

- [ ] Meeting scheduling
- [ ] Resources sharing
- [ ] Reviews & ratings
- [ ] Submission detail view
- [ ] My submissions screen
- [ ] Form submissions list (mentor)

---

## 📞 Reporting Issues

If you find bugs:

1. Note the exact steps to reproduce
2. Screenshot the error
3. Check Firebase Console for data
4. Note device/emulator details
5. Report to developer

---

**Happy Testing! 🎉**
