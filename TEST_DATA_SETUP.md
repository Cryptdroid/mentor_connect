# Firebase Test Data Setup

Quick guide to add test data directly in Firebase Console for testing.

## 🔥 Access Firebase Console

1. Go to: https://console.firebase.google.com
2. Select project: **mentorship-app-80f31**
3. Click **Firestore Database** in left menu

---

## 📋 Add Test Form (Mentor)

### Collection: `mentorship_forms`

Click **Add Document** with these fields:

```
Document ID: form_001

Fields:
{
  "formId": "form_001",
  "mentorId": "YOUR_MENTOR_UID",  // Get from Authentication tab
  "title": "Web Development Mentorship Application",
  "description": "Apply to join my web development mentorship program. I'll teach you HTML, CSS, JavaScript, and React.",
  "category": "Web Development",
  "isActive": true,
  "createdAt": (timestamp - now),
  "questions": [
    {
      "id": "q1",
      "question": "What is your full name?",
      "type": "text",
      "isRequired": true,
      "options": []
    },
    {
      "id": "q2",
      "question": "Tell me about your web development experience",
      "type": "textarea",
      "isRequired": true,
      "options": []
    },
    {
      "id": "q3",
      "question": "Which technologies do you know?",
      "type": "checkbox",
      "isRequired": false,
      "options": ["HTML", "CSS", "JavaScript", "React", "Node.js"]
    },
    {
      "id": "q4",
      "question": "What is your experience level?",
      "type": "radio",
      "isRequired": true,
      "options": ["Beginner", "Intermediate", "Advanced"]
    },
    {
      "id": "q5",
      "question": "How many hours per week can you commit?",
      "type": "dropdown",
      "isRequired": true,
      "options": ["1-3 hours", "4-6 hours", "7-10 hours", "10+ hours"]
    }
  ]
}
```

---

## 🔔 Add Test Notifications

### Collection: `notifications`

**Notification 1: Message**

```
Document ID: (auto)

Fields:
{
  "notificationId": "notif_msg_001",
  "userId": "YOUR_USER_ID",
  "title": "New Message from John Doe",
  "body": "Hey! I'd like to discuss my application with you.",
  "type": "message",
  "isRead": false,
  "relatedId": "chat_123",
  "createdAt": (timestamp - now)
}
```

**Notification 2: Form Submission**

```
Document ID: (auto)

Fields:
{
  "notificationId": "notif_form_001",
  "userId": "YOUR_MENTOR_UID",
  "title": "New Form Submission",
  "body": "Sarah Smith submitted an application for Web Development",
  "type": "submission",
  "isRead": false,
  "relatedId": "submission_123",
  "createdAt": (timestamp - now)
}
```

**Notification 3: Meeting**

```
Document ID: (auto)

Fields:
{
  "notificationId": "notif_meet_001",
  "userId": "YOUR_USER_ID",
  "title": "Upcoming Meeting Reminder",
  "body": "Your meeting with John Mentor starts in 1 hour",
  "type": "meeting",
  "isRead": false,
  "relatedId": "meeting_123",
  "createdAt": (timestamp - now)
}
```

---

## 📝 Add Test Submission

### Collection: `form_submissions`

```
Document ID: (auto)

Fields:
{
  "submissionId": "sub_001",
  "formId": "form_001",
  "formTitle": "Web Development Mentorship Application",
  "studentId": "YOUR_STUDENT_UID",
  "studentName": "Test Student",
  "studentEmail": "test123@gmail.com",
  "mentorId": "YOUR_MENTOR_UID",
  "status": "pending",
  "submittedAt": (timestamp - now),
  "responses": {
    "q1": "John Doe",
    "q2": "I have been learning web development for 6 months. Built a few projects...",
    "q3": ["HTML", "CSS", "JavaScript"],
    "q4": "Intermediate",
    "q5": "7-10 hours"
  }
}
```

---

## 💬 Add Test Chat

### Collection: `chats`

```
Document ID: chat_001

Fields:
{
  "chatId": "chat_001",
  "participants": ["USER_ID_1", "USER_ID_2"],
  "participantNames": {
    "USER_ID_1": "John Mentor",
    "USER_ID_2": "Sarah Student"
  },
  "lastMessage": "Looking forward to working with you!",
  "lastMessageTime": (timestamp - now),
  "unreadCount": {
    "USER_ID_1": 0,
    "USER_ID_2": 1
  }
}
```

### Subcollection: `chats/chat_001/messages`

```
Document ID: (auto)

Fields:
{
  "messageId": "msg_001",
  "senderId": "USER_ID_1",
  "text": "Hi! Thanks for your application.",
  "timestamp": (timestamp - now),
  "isRead": false
}
```

---

## 👥 Add Test Users

### Already exists in Authentication, but update in Firestore:

### Collection: `users`

**Mentor User:**

```
Document ID: MENTOR_UID

Fields:
{
  "uid": "MENTOR_UID",
  "email": "mentor@test.com",
  "name": "John Mentor",
  "role": "mentor",
  "bio": "Senior software engineer with 10 years experience in web development",
  "expertise": ["Web Development", "JavaScript", "React", "Node.js"],
  "interests": [],
  "createdAt": (timestamp),
  "emailVerified": true,
  "rating": 4.8,
  "totalRatings": 25
}
```

**Student User:**

```
Document ID: STUDENT_UID

Fields:
{
  "uid": "STUDENT_UID",
  "email": "test123@gmail.com",
  "name": "Sarah Student",
  "role": "student",
  "bio": "Computer science student looking to learn web development",
  "expertise": [],
  "interests": ["Web Development", "Mobile Apps", "AI"],
  "createdAt": (timestamp),
  "emailVerified": true
}
```

---

## 🎯 How to Get User IDs

1. **Firebase Console** → **Authentication**
2. Find your user
3. Copy the **User UID**
4. Use this UID in all test data above

---

## 🔍 Quick Test Data Verification

After adding data, check in app:

1. **Forms**: Browse Mentors → Should see mentor with form
2. **Notifications**: Notification tab → Should see 3 notifications
3. **Submissions**: My Submissions → Should see test submission
4. **Chats**: Chat tab → Should see chat with messages

---

## 🧪 Testing Sequence

1. **Add mentor user** in Firestore
2. **Add student user** in Firestore
3. **Add test form** from mentor
4. **Add test submission** from student
5. **Add notifications** for both users
6. **Add chat** between them
7. **Test in app** - All should appear!

---

## ⚡ Quick Commands for Firestore Console

- **Add Document**: Click "+ Start collection" or "+ Add document"
- **Add Field**: Click "Add field" button
- **Timestamp**: Select "timestamp" type, then click "now()"
- **Array**: Select "array" type, add items
- **Map**: Select "map" type, add key-value pairs

---

## 🎨 Test Data Tips

1. **Use realistic data** - Helps see how UI handles real content
2. **Test edge cases** - Very long text, special characters
3. **Multiple items** - Add 5-10 notifications, forms, etc.
4. **Different states** - pending/accepted submissions, read/unread notifications
5. **Real timestamps** - Use recent dates for realistic testing

---

**Happy Testing! 🚀**
