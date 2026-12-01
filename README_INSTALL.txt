CEE MASTER — ANDROID PROJECT STARTER

WHAT THIS IS
This is an Android Studio project for a standalone offline CEE practice app.
The app shell and quiz interface are included. The current bundled question bank
contains 12 sample questions, NOT the requested final 1,000-question bank.
The 1,000-question content must be authored and checked against the current
Nepal CEE syllabus before this should be treated as a complete study resource.

BUILD AN APK
1. On a computer, install Android Studio from https://developer.android.com/studio
2. Extract this ZIP.
3. In Android Studio choose Open, then select the extracted CEEMaster folder.
4. Allow Gradle sync and install the Android SDK platform requested by Android Studio.
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. When the build completes, click 'locate' in the notification.
7. Transfer app-debug.apk to your Android phone.
8. On the phone, open the APK and allow installation from that file manager if Android asks.
   Only install APKs you built yourself or obtained from a trusted source.

QUESTION BANK
Replace app/src/main/assets/questions.json with a JSON array. Each item must have:
{id, subject, question, options:[A,B,C,D], answer:0-3, explanation}
Allowed subject labels: Physics, Chemistry, Botany, Zoology.
The app filters by subject and runs practice/mock modes offline.

NOTE
This project source is provided; an APK has NOT been compiled here because this
environment does not have the Android SDK/Gradle build toolchain installed.


NO-ANDROID-STUDIO OPTION: BUILD WITH GITHUB ACTIONS
1. Sign in to https://github.com (create a free account if needed).
2. Create a new repository, for example: cee-master-android.
3. Upload the contents of this project ZIP into the repository, keeping folder
   structure and including the hidden .github folder.
4. Open the repository's Actions tab.
5. Select 'Build CEE MASTER APK' and click 'Run workflow' if it has not started.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run. Under Artifacts, download
   'CEE-MASTER-debug-APK' and unzip it to get app-debug.apk.
8. Transfer app-debug.apk to your Android phone and install it.

This uses GitHub's hosted build machine; Android Studio is not required.
The first installable APK is a debug build for personal testing, not a
Play Store release. The current question file still has only 12 sample
questions; it must be expanded and checked to reach the requested 1,000.


ADMIN DASHBOARD
- Open the app and tap Admin login.
- Initial admin password: CEEadmin2026
- Change it immediately from Admin dashboard > Settings.
- Manage tab: search, filter, edit and delete questions.
- Add question tab: create a question manually.
- Import/Export tab: import/export CSV and download a CSV template.
- Excel compatibility: create/edit a workbook in Excel, then Save As CSV UTF-8
  and import that CSV. Native .xlsx import is not bundled in this offline build.
- Settings tab shows question counts by subject.
- Question data and admin password are stored in local app storage (localStorage).
  Export a CSV backup before uninstalling or clearing app data.
- This password is a basic local access barrier, not strong security against
  a person with technical access to the device/app files.
- Changes apply immediately on this device. Rebuild APK only to distribute
  the changed bundled starter content to other installations; local admin edits
  do not automatically sync to other phones.

IMPORTANT: The initial bundled bank still contains sample questions only.
The app code does not magically create 1,000 validated CEE questions.
