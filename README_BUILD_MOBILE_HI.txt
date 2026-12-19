SMPHS Android APK build (mobile-only workflow)

1. Mobile browser me https://github.com kholiye aur free account banaiye/sign in kijiye.
2. New repository banaiye: smphs-android-app (Public ya Private).
3. Is ZIP ke andar ki SABHI files/folders repository ke main page par Add file > Upload files se upload karke Commit changes kijiye. .github folder bhi upload hona chahiye.
4. Repository me Actions tab kholiye. Agar GitHub Actions enable karne ko kahe to enable kijiye.
5. Left me “Build SMPHS Android APK” workflow select karke “Run workflow” dabaiye.
6. Build complete hone par workflow run kholiye; neeche Artifacts me “SMPHS-debug-apk” download kijiye.
7. ZIP artifact ko phone me extract karke app-debug.apk par tap kijiye. Android ki permission prompt aaye to sirf apne banaye APK ke liye allow kijiye.

Note: Is source ko GitHub Actions me compile karna hoga; ye ZIP khud APK nahi hai. Build fail ho to Actions ke error ka screenshot bhejiye. Ye debug APK hai, Play Store release-signed APK nahi.

App name: SMPHS
App ID: in.smphs.school
Offline data is stored locally on each phone. Without a shared connection, phones do not auto-sync.


नई सुविधाएँ: विद्यार्थी/शिक्षक फोटो, विद्यार्थी के पिता-माता के नाम व आधार नंबर, और सेव फॉर्म का PDF देखें/शेयर/प्रिंट। PDF फोन पर ऑफलाइन बनता है। आधार नंबर संवेदनशील हैं; फोन पर स्क्रीन लॉक रखें और PDF केवल भरोसेमंद व्यक्ति से साझा करें।
