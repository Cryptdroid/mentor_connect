# MentorConnect - Mentor-Student Contact & Mentorship App

A comprehensive Flutter application for connecting mentors and students, built with Firebase and Firestore. This app enables seamless communication, mentorship form management, meeting scheduling, and resource sharing.

## 🎯 Features

### **For Students**

- ✅ Browse and search mentors by expertise
- ✅ Fill and submit mentorship forms (one per mentor)
- ✅ Real-time one-to-one chat with mentors
- ✅ View and respond to meeting invitations
- ✅ Access shared resources and materials
- ✅ Rate and review mentors
- ✅ Track form submissions and status
- ✅ Receive notifications for meetings and messages

### **For Mentors**

- ✅ Create customizable mentorship forms
- ✅ Review student form submissions
- ✅ Accept/review student applications
- ✅ Schedule meetings with students
- ✅ Real-time chat with mentees
- ✅ Share resources (PDFs, links, documents)
- ✅ View student ratings and feedback
- ✅ Manage multiple mentees

### **Common Features**

- ✅ Email authentication with verification
- ✅ Role-based access (Mentor/Student)
- ✅ User profiles with customizable information
- ✅ Push notifications
- ✅ Meeting reminders
- ✅ Calendar integration
- ✅ File and image sharing in chat
- ✅ Beautiful, interactive Material Design UI
- ✅ Cross-platform (Android & iOS)

## 📱 App Screenshots & Pages (20+ Screens)

### Authentication

1. Splash Screen
2. Login Screen
3. Registration Screen
4. Role Selection Screen
5. Email Verification Screen
6. Forgot Password Screen

### Student Pages

7. Student Dashboard
8. Browse Mentors
9. Mentor Profile View
10. Fill Mentorship Form
11. My Submissions
12. Student Meetings

### Mentor Pages

13. Mentor Dashboard
14. Create/Edit Form
15. View Submissions
16. Submission Detail
17. My Mentees
18. Schedule Meeting

### Common Pages

19. Chat List
20. Chat Detail
21. Notifications
22. User Profile
23. Edit Profile
24. Resources/Materials
25. Add Resource (Mentor)
26. Reviews & Ratings
27. Add Review (Student)
28. Settings
29. About/Help

## 🏗️ Architecture & Database Schema

### **Firestore Collections**

#### 1. **users**

```
{
  uid: string
  email: string
  name: string
  role: 'mentor' | 'student'
  profileImage: string?
  bio: string?
  phone: string?
  expertise: string[] (for mentors)
  interests: string[] (for students)
  createdAt: timestamp
  emailVerified: boolean
  rating: number? (average rating for mentors)
  totalRatings: number?
}
```

#### 2. **mentorship_forms**

```
{
  formId: string
  mentorId: string
  mentorName: string
  title: string
  description: string
  questions: [
    {
      id: string
      question: string
      type: 'text' | 'textarea' | 'radio' | 'checkbox' | 'dropdown'
      options: string[]?
      isRequired: boolean
    }
  ]
  isActive: boolean
  createdAt: timestamp
  updatedAt: timestamp?
  category: string
}
```

#### 3. **form_submissions**

```
{
  submissionId: string
  formId: string
  formTitle: string
  studentId: string
  studentName: string
  studentEmail: string
  mentorId: string
  responses: { questionId: answer }
  status: 'pending' | 'reviewed' | 'accepted' | 'rejected'
  submittedAt: timestamp
  mentorFeedback: string?
  reviewedAt: timestamp?
}
```

#### 4. **chats**

```
{
  chatId: string
  participants: string[] [mentorId, studentId]
  participantNames: { userId: name }
  participantImages: { userId: profileImage }
  lastMessage: string
  lastMessageSenderId: string
  lastMessageTime: timestamp
  unreadCount: { userId: count }
  createdAt: timestamp
}
```

#### 5. **messages**

```
{
  messageId: string
  chatId: string
  senderId: string
  senderName: string
  text: string
  timestamp: timestamp
  isRead: boolean
  imageUrl: string?
  fileUrl: string?
  fileName: string?
}
```

#### 6. **meetings**

```
{
  meetingId: string
  mentorId: string
  mentorName: string
  studentId: string
  studentName: string
  title: string
  description: string
  dateTime: timestamp
  duration: number (minutes)
  location: string (physical/link)
  status: 'scheduled' | 'accepted' | 'declined' | 'completed' | 'cancelled'
  createdAt: timestamp
  studentResponse: 'accepted' | 'declined'?
  respondedAt: timestamp?
  cancelReason: string?
}
```

#### 7. **notifications**

```
{
  notificationId: string
  userId: string
  type: 'meeting' | 'message' | 'form' | 'submission' | 'general'
  title: string
  message: string
  isRead: boolean
  createdAt: timestamp
  data: object? (additional data)
}
```

#### 8. **resources**

```
{
  resourceId: string
  mentorId: string
  mentorName: string
  title: string
  description: string
  type: 'pdf' | 'doc' | 'link' | 'video' | 'image' | 'other'
  fileUrl: string?
  fileName: string?
  fileSize: number?
  link: string?
  tags: string[]
  createdAt: timestamp
  downloadCount: number
  sharedWith: string[]? (null = all students)
}
```

#### 9. **reviews**

```
{
  reviewId: string
  mentorId: string
  studentId: string
  studentName: string
  rating: number (1.0-5.0)
  comment: string?
  createdAt: timestamp
  meetingId: string?
}
```

## 🚀 Setup Instructions

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Android Studio / VS Code
- Firebase Account
- Git

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd mentorship_app
```

### Step 2: Install Dependencies

```bash
flutter pub get
```

### Step 3: Firebase Setup

#### A. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Enter project name: `mentorship-app`
4. Enable Google Analytics (optional)
5. Click "Create Project"

#### B. Enable Firebase Services

**1. Authentication**

- Go to **Build > Authentication**
- Click **Get Started**
- Enable **Email/Password** sign-in method

**2. Firestore Database**

- Go to **Build > Firestore Database**
- Click **Create Database**
- Select **Start in test mode** (for development)
- Choose your region
- Click **Enable**

**3. Storage**

- Go to **Build > Storage**
- Click **Get Started**
- Use default security rules for now
- Click **Done**

**4. Cloud Messaging** (for push notifications)

- Go to **Build > Cloud Messaging**
- Follow setup instructions

#### C. Configure Android App

1. In Firebase Console, click **Add App** → **Android**
2. Enter package name: `com.example.mentorship_app`
3. Download `google-services.json`
4. Place it in: `android/app/google-services.json`

5. Edit `android/app/build.gradle`:

```gradle
android {
    defaultConfig {
        applicationId "com.example.mentorship_app"
        minSdkVersion 21  // Changed from default
        targetSdkVersion 33
        multiDexEnabled true
    }
}

dependencies {
    implementation 'com.google.firebase:firebase-analytics'
    implementation platform('com.google.firebase:firebase-bom:32.0.0')
}
```

6. Edit `android/build.gradle`:

```gradle
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.3.15'
    }
}
```

7. At the bottom of `android/app/build.gradle`, add:

```gradle
apply plugin: 'com.google.gms.google-services'
```

#### D. Configure iOS App (Optional)

1. In Firebase Console, click **Add App** → **iOS**
2. Enter bundle ID: `com.example.mentorshipApp`
3. Download `GoogleService-Info.plist`
4. Open `ios/Runner.xcworkspace` in Xcode
5. Drag `GoogleService-Info.plist` into `Runner` folder

#### E. Update Firebase Configuration

Edit `lib/firebase_options.dart` with your actual Firebase credentials:

```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_ANDROID_API_KEY',  // From google-services.json
  appId: 'YOUR_ANDROID_APP_ID',    // From google-services.json
  messagingSenderId: 'YOUR_SENDER_ID',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT_ID.appspot.com',
);
```

**To find these values:**

- Open `android/app/google-services.json`
- `apiKey` → `client[0].api_key[0].current_key`
- `appId` → `client[0].client_info.mobilesdk_app_id`
- `messagingSenderId` → `project_info.project_number`
- `projectId` → `project_info.project_id`

### Step 4: Firestore Security Rules

In Firebase Console, go to **Firestore Database > Rules** and paste:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;
    }

    // Mentorship forms
    match /mentorship_forms/{formId} {
      allow read: if request.auth != null;
      allow create, update, delete: if request.auth.uid == resource.data.mentorId;
    }

    // Form submissions
    match /form_submissions/{submissionId} {
      allow read: if request.auth.uid == resource.data.studentId
                  || request.auth.uid == resource.data.mentorId;
      allow create: if request.auth != null;
      allow update: if request.auth.uid == resource.data.mentorId;
    }

    // Chats
    match /chats/{chatId} {
      allow read, write: if request.auth.uid in resource.data.participants;
    }

    // Messages
    match /messages/{messageId} {
      allow read, create: if request.auth != null;
    }

    // Meetings
    match /meetings/{meetingId} {
      allow read: if request.auth.uid == resource.data.mentorId
                  || request.auth.uid == resource.data.studentId;
      allow create, update: if request.auth.uid == resource.data.mentorId
                            || request.auth.uid == resource.data.studentId;
    }

    // Notifications
    match /notifications/{notificationId} {
      allow read, write: if request.auth.uid == resource.data.userId;
    }

    // Resources
    match /resources/{resourceId} {
      allow read: if request.auth != null;
      allow create, update, delete: if request.auth.uid == resource.data.mentorId;
    }

    // Reviews
    match /reviews/{reviewId} {
      allow read: if request.auth != null;
      allow create: if request.auth.uid == request.resource.data.studentId;
    }
  }
}
```

### Step 5: Storage Security Rules

In Firebase Console, go to **Storage > Rules**:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
                   && request.resource.size < 10 * 1024 * 1024; // 10MB limit
    }
  }
}
```

### Step 6: Run the App

```bash
# Check for issues
flutter doctor

# Run on Android
flutter run

# Run on iOS
flutter run

# Build APK
flutter build apk --release

# Build iOS
flutter build ios --release
```

## 📦 Dependencies

```yaml
dependencies:
  # Firebase
  firebase_core: ^2.24.2
  firebase_auth: ^4.15.3
  cloud_firestore: ^4.13.6
  firebase_storage: ^11.5.6
  firebase_messaging: ^14.7.9

  # State Management
  provider: ^6.1.1

  # UI
  google_fonts: ^6.1.0
  flutter_svg: ^2.0.9
  cached_network_image: ^3.3.0
  shimmer: ^3.0.0
  flutter_chat_bubble: ^2.0.2

  # Forms
  flutter_form_builder: ^9.1.1
  form_builder_validators: ^9.1.0

  # Date & Time
  intl: ^0.18.1
  table_calendar: ^3.0.9
  flutter_local_notifications: ^16.3.0
  timezone: ^0.9.2

  # Utils
  image_picker: ^1.0.4
  file_picker: ^6.1.1
  uuid: ^4.2.1
  url_launcher: ^6.2.2
  timeago: ^3.6.0
```

## 🎨 Project Structure

```
lib/
├── config/
│   ├── routes.dart           # App routing
│   └── theme.dart            # Theme configuration
├── models/
│   ├── user_model.dart
│   ├── mentorship_form_model.dart
│   ├── form_submission_model.dart
│   ├── chat_model.dart
│   ├── message_model.dart
│   ├── meeting_model.dart
│   ├── notification_model.dart
│   ├── resource_model.dart
│   └── review_model.dart
├── providers/
│   ├── auth_provider.dart
│   ├── user_provider.dart
│   └── chat_provider.dart
├── services/
│   ├── auth_service.dart
│   ├── firestore_service.dart
│   ├── chat_service.dart
│   └── notification_service.dart
├── screens/
│   ├── auth/
│   ├── student/
│   ├── mentor/
│   ├── chat/
│   ├── notifications/
│   ├── profile/
│   ├── resources/
│   ├── reviews/
│   ├── settings/
│   └── about/
├── widgets/
│   ├── custom_button.dart
│   ├── custom_text_field.dart
│   ├── loading_widget.dart
│   └── empty_state_widget.dart
├── firebase_options.dart
└── main.dart
```

## 🔑 Key Features Implementation

### Email Verification

- Users must verify email before accessing the app
- Verification emails sent automatically on registration
- Re-send verification option available

### Role-Based Access

- Students: Access forms, chat with mentors, view resources
- Mentors: Create forms, review submissions, share resources, schedule meetings

### One Submission Per Mentor

- Students can only submit ONE form to each mentor
- Prevents spam and ensures quality applications

### Real-time Chat

- One-to-one messaging between mentor and student
- Support for text, images, and file sharing
- Unread message indicators
- Message timestamps

### Meeting Scheduling

- Mentors schedule meetings with students
- Students can accept/decline invitations
- Automatic reminders (1 hour and 15 minutes before)
- Calendar view of upcoming meetings

### Notifications

- Push notifications for new messages
- Meeting reminders
- Form submission updates
- In-app notification center

## 🐛 Troubleshooting

### Common Issues

**1. Firebase Storage asking to upgrade**

```
Solution: We DON'T use Firebase Storage anymore!
- Using ImgBB instead (FREE unlimited hosting)
- Get API key from https://api.imgbb.com/ (2 minutes)
- Add to lib/services/image_upload_service.dart (line 13)
- See IMGBB_SETUP.md for complete guide
- No payment needed! ✅
```

**2. Firebase not initialized**

```
Solution: Ensure firebase_options.dart has correct credentials
Run: flutterfire configure (if FlutterFire CLI installed)
```

**3. Build errors on Android**

```
Solution:
- Clean project: flutter clean
- Delete build folder
- Run: flutter pub get
- Rebuild
```

**4. Email verification not working**

```
Solution: Check Firebase Console > Authentication > Templates
Ensure email templates are properly configured
```

**5. Notifications not showing**

```
Solution:
- Check device notification permissions
- Verify Firebase Cloud Messaging is enabled
- Test on physical device (not emulator)
```

## 📝 Testing Credentials

Create test accounts:

**Mentor Account:**

- Email: mentor@test.com
- Password: Test@123

**Student Account:**

- Email: student@test.com
- Password: Test@123

## 🚀 Deployment

### Android

```bash
flutter build apk --release
# APK location: build/app/outputs/flutter-apk/app-release.apk
```

### iOS

```bash
flutter build ios --release
# Open Xcode and archive for App Store
```

## 📄 License

This is a college project. Feel free to modify and use for educational purposes.

## 👨‍💻 Author

College Project - Mentor-Student Contact Application

## 🤝 Support

For issues and questions:

1. Check Firebase Console for errors
2. Review Flutter logs: `flutter logs`
3. Verify all dependencies are installed
4. Ensure Firebase configuration is correct

## ✨ Future Enhancements

- Video call integration
- Group chats
- Advanced analytics dashboard
- AI-powered mentor recommendations
- Multi-language support
- Dark mode
- Offline support

---

**Note:** This README provides complete setup instructions. Make sure to replace placeholder values with your actual Firebase credentials before running the app.
