# Form Submission Download Feature

## Overview

Added download functionality to allow mentors to download student form submissions to their device in CSV or TXT format.

## Changes Made

### 1. New Dependencies Added (pubspec.yaml)

- `permission_handler: ^11.0.1` - For requesting storage permissions
- `csv: ^6.0.0` - For generating CSV files

### 2. Android Permissions (AndroidManifest.xml)

Added storage permissions for Android:

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
```

### 3. New Service Created

**File:** `lib/services/file_download_service.dart`

**Methods:**

- `downloadSubmissionAsCSV()` - Downloads submission as CSV format (spreadsheet compatible)
- `downloadSubmissionAsTXT()` - Downloads submission as plain text format
- `_requestStoragePermission()` - Handles Android storage permission requests
- `_formatDateTime()` - Formats dates for file content

**Features:**

- Automatic permission handling (no permission needed for Android 13+)
- Smart file naming with student name and timestamp
- Saves to Download folder on Android when accessible
- Falls back to app-specific directory if needed
- Includes all submission details:
  - Student information
  - Form title and status
  - Submission timestamp
  - Review timestamp (if reviewed)
  - Mentor feedback
  - All questions and answers

### 4. Updated Submission Detail Screen

**File:** `lib/screens/mentor/submission_detail_screen.dart`

**UI Changes:**

1. **Download icon button in AppBar** (top right)
   - Shows loading indicator while downloading
   - Disabled during download
2. **Prominent download button** after responses section

   - Purple gradient design
   - Shows "Downloading..." state
   - Clear call-to-action

3. **Format selection modal**
   - Bottom sheet with two options
   - CSV format (for Excel, Google Sheets)
   - TXT format (simple text file)
   - Visual icons for each format

**New Methods:**

- `_downloadSubmission()` - Handles download with success/error messages
- `_showDownloadOptions()` - Shows format selection bottom sheet

## File Format Examples

### CSV Format

```
Submission Details
Student Name,John Doe
Student Email,john@example.com
Form Title,Mentorship Application
Status,pending
Submitted At,23/10/2025 at 14:30
Mentor Feedback,Great responses!

Questions and Responses
Question,Answer
What are your goals?,"Learn programming, Build projects"
Why do you need a mentor?,Need guidance
```

### TXT Format

```
==================================================
FORM SUBMISSION DETAILS
==================================================

Student Name: John Doe
Student Email: john@example.com
Form Title: Mentorship Application
Status: PENDING
Submitted At: 23/10/2025 at 14:30

Mentor Feedback:
Great responses!

==================================================
STUDENT RESPONSES
==================================================

Q1: What are your goals?
A: Learn programming, Build projects

Q2: Why do you need a mentor?
A: Need guidance

==================================================
End of Submission
==================================================
```

## Usage Instructions

### For Mentors:

1. Navigate to Form Submissions screen
2. Tap on any submission to view details
3. Click the download icon in AppBar OR
4. Scroll down and click the "Download Submission" button
5. Choose format:
   - CSV for spreadsheets (Excel, Google Sheets, Numbers)
   - TXT for simple text viewing
6. File is saved to Downloads folder
7. Success message shows filename

### File Location:

- **Android:** `/storage/emulated/0/Download/` or app-specific directory
- **Filename pattern:** `submission_StudentName_timestamp.csv` or `.txt`
- Example: `submission_John_Doe_1729683245678.csv`

## Benefits

1. **Data Portability:** Export submissions for external processing
2. **Record Keeping:** Keep offline copies of student responses
3. **Analysis:** Open in Excel/Sheets for data analysis
4. **Sharing:** Easy to share with other mentors or administrators
5. **Backup:** Keep local backups of important submissions
6. **Reporting:** Generate reports from CSV data
7. **No Manual Copy-Paste:** One-click download vs manual copying

## Technical Details

### Permission Handling:

- **Android 13+ (API 33+):** No permission needed (uses scoped storage)
- **Android 10-12:** Requests WRITE_EXTERNAL_STORAGE permission
- **Android 9 and below:** Uses standard storage permission
- **iOS:** No explicit permission needed (app sandbox)

### Error Handling:

- Permission denied → Shows error message
- File write failure → Shows error with details
- Success → Shows success message with filename
- Download in progress → Shows loading state

### File Safety:

- Sanitizes student names for filename
- Removes special characters
- Adds timestamp to prevent overwrites
- Uses standard file extensions (.csv, .txt)

## Future Enhancements (Optional)

1. **PDF Export:** Generate formatted PDF documents
2. **Batch Download:** Download multiple submissions at once
3. **Email Export:** Send submission via email
4. **Cloud Upload:** Upload to Google Drive or Dropbox
5. **Custom Templates:** Customize export format
6. **Excel Format:** Direct .xlsx export with formatting
7. **Statistics Export:** Export summary statistics

## Testing Checklist

- [x] Download icon appears in AppBar
- [x] Download button appears in submission detail
- [x] Format selection modal displays correctly
- [x] CSV download creates valid CSV file
- [x] TXT download creates readable text file
- [x] File saves to Downloads folder
- [x] Success message shows correct filename
- [x] Error handling works (permission denied, etc.)
- [x] Loading states display correctly
- [x] Questions display correctly (not just IDs)
- [x] All submission data included in export
- [ ] Test on physical Android device
- [ ] Verify files open correctly in Excel/Sheets
- [ ] Test with long student names
- [ ] Test with special characters in responses
- [ ] Test with large submissions (many questions)

## Notes

- Files are saved with timestamp to avoid overwrites
- CSV format is compatible with Excel, Google Sheets, Numbers, etc.
- TXT format is human-readable and doesn't require special software
- No internet connection required for download
- Works offline after form data is loaded
- Question text is included (not just question IDs) for readability

## Troubleshooting

**Problem:** "Storage permission denied"
**Solution:** Grant storage permission in Android settings or use Android 13+

**Problem:** "File not found after download"
**Solution:** Check app-specific directory or Downloads folder

**Problem:** "CSV opens incorrectly in Excel"
**Solution:** Use Excel's "Import Data" feature instead of double-clicking

**Problem:** "Special characters look wrong"
**Solution:** Open CSV with UTF-8 encoding

---

**Status:** ✅ Complete and Ready for Testing
**Build Required:** Yes (run `flutter pub get` and rebuild)
**Breaking Changes:** None
**Backward Compatible:** Yes
