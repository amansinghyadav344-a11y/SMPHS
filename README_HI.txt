SMD SCHOOL MANAGEMENT SYSTEM — FULL OFFLINE STARTER
Classes: NC, LKG, UKG, 1–12
Modules: Dashboard, Students, Teachers, Attendance, Fees, Exams/Results, 2027–2046 Calendar, School Holidays, Timetable, ID Card/TC draft, Reports, Backup/Restore.

Run on computer:
- Install Node.js LTS
- Extract ZIP, open terminal in this folder
- npm install
- npx http-server . -p 4173
- Open http://localhost:4173

PWA:
- Install from Chrome menu when served from localhost/HTTPS.
- PWA offline caching requires first load while online or localhost; local file:// is only for quick preview.

Android APK:
- Requires Android Studio, Android SDK, JDK 17 and internet for Gradle dependencies.
- npm install
- npm run build
- npx cap sync android
- npm run android:build
- Debug APK: android/app/build/outputs/apk/debug/app-debug.apk

Important:
This is a functional local prototype, not production-ready school ERP. Data stored per device/browser. No live sharing between phones without a communication link (LAN/Wi-Fi/Bluetooth/internet). Backup/restore moves data manually. No authentication/encryption or concurrent sync yet. Do not enter real Aadhaar or sensitive student data until security, access control, encrypted storage and backups are implemented. Government holidays are not prefilled; calendar calculates weekdays only, add verified holidays year by year. TC is a draft preview and needs verification/authorization.
