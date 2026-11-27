# دليل بناء تطبيق TFARAJ TV

المشروع الحالي يحتوي على نسخة **Android TV / Google TV**.

## المنصات المعتمدة في توزيع TFARAJ
- **Android:** تطبيق الهواتف والأجهزة اللوحية `tfaraj.apk`.
- **Windows:** تطبيق الكمبيوتر `tfarajTV.exe`.
- **Android TV / Google TV:** تطبيق التلفاز `tfarajTV.apk`.

## بناء نسخة Android TV
1. افتح تبويب **Actions** في GitHub.
2. شغّل مهمة **Build TFARAJ Android TV APK** أو انتظر تشغيلها بعد رفع تحديث إلى فرع `main`.
3. حمّل Artifact باسم **TFARAJ-AndroidTV-APK**.
4. أعد تسمية الملف الناتج إلى `tfarajTV.apk` عند وضعه في صفحة التنزيل.

## التثبيت على التلفاز
- انقل `tfarajTV.apk` إلى التلفاز باستخدام Downloader أو Send Files to TV، ثم ثبّته.
- أو استخدم ADB من الكمبيوتر:
  `adb connect TV_IP_ADDRESS:5555`
  `adb install tfarajTV.apk`

ملاحظة: مجلدا Samsung Tizen وLG webOS أُزيلا من هذا المشروع؛ لم تعدا ضمن المنصات المستهدفة.