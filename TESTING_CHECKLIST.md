# 🧪 Testing Checklist - After App Launches

## ⚡ Quick Test (10 minutes)

### 1. First Launch & Registration

- [ ] App opens without crash
- [ ] Splash screen appears
- [ ] Login screen loads

### 2. Create Student Account

```
Email: student@test.com
Password: Test123!
Name: Test Student
Role: Student
Interests: Flutter, Mobile Development
```

- [ ] Registration succeeds
- [ ] Email verification screen appears
- [ ] Can skip verification for testing
- [ ] Student dashboard loads

### 3. Test Student Dashboard

- [ ] Home tab shows welcome card
- [ ] Quick action cards visible
- [ ] Bottom navigation works (Home, Browse, Chats, Profile)
- [ ] Navigation drawer opens
- [ ] Pull to refresh works

### 4. Browse Mentors

- [ ] Click "Browse Mentors"
- [ ] Empty state shows (no mentors yet)
- [ ] Search bar works
- [ ] No crashes

### 5. Create Mentor Account

- [ ] Logout from student
- [ ] Register new account:

```
Email: mentor@test.com
Password: Test123!
Name: Test Mentor
Role: Mentor
Expertise: Flutter, Firebase, Mobile Development
```

- [ ] Mentor dashboard loads
- [ ] Rating shows 0.0 (0 reviews)

### 6. Test Mentor Dashboard

- [ ] Home tab shows welcome card with rating
- [ ] Quick action cards visible
- [ ] Bottom navigation works
- [ ] Profile shows mentor badge

### 7. Profile & Settings

- [ ] Open profile from tab
- [ ] Profile shows correct info
- [ ] Open settings
- [ ] Logout works

### 8. Test Navigation

- [ ] All menu items clickable
- [ ] No crashes on any screen
- [ ] Back button works
- [ ] Drawer navigation works

---

## 🐛 Common Issues & Fixes

### Issue: "Email already in use"

**Fix**: Use different email addresses or delete from Firebase Console

### Issue: Dashboard shows loading forever

**Fix**:

1. Check internet connection
2. Verify Firebase is configured
3. Check Firestore rules allow authenticated users

### Issue: Browse Mentors is empty

**Fix**: Normal - need to create mentor accounts first. The mentor account you created should appear when logged in as student.

### Issue: Chat doesn't work

**Fix**:

1. Need 2 accounts to test
2. Firestore needs "chats" and "messages" collections
3. May need to create initial chat document

---

## ✅ Success Criteria

**Minimum to Pass:**

- [ ] App builds and installs
- [ ] Can create accounts (student & mentor)
- [ ] Can login/logout
- [ ] Dashboards load without crash
- [ ] Browse mentors shows empty state or data
- [ ] Profile screen works
- [ ] Settings screen works
- [ ] Navigation doesn't crash

**Nice to Have:**

- [ ] Chat works (if you test with 2 accounts)
- [ ] Search works
- [ ] Pull to refresh works
- [ ] All navigation smooth

---

## 📸 Screenshots to Take

1. Login screen
2. Student dashboard
3. Mentor dashboard
4. Browse mentors
5. Profile screen
6. Settings screen

---

## ⏱️ Time Estimate

- Quick test: 10 minutes
- Thorough test: 30 minutes
- With screenshots: 45 minutes

**After testing passes, proceed to APK build!**

---

## 🚀 Next: Build Release APK

Once testing passes:

```powershell
flutter build apk --release
```

APK will be at:

```
build\app\outputs\flutter-apk\app-release.apk
```

Install size should be ~30-40 MB
