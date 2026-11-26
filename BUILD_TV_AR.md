# دليل بناء وتثبيت تطبيق TFARAJ TV على Google TV و Smart TV

تم تحويل مشروع **TFARAJ** إلى تطبيق تلفاز ذكي متكامل يعمل بواجهة **10-Foot** وتحكم الريموت كنترول (**D-Pad**).

---

## 1. أجهزة Google TV / Android TV (Xiaomi TV, TCL, Sony Bravia, Chromecast)
### البناء السحابي بدون Android Studio:
1. ارفع مجلد المشروع إلى مستودع GitHub.
2. افتح تبويب **Actions** وشغّل مهمة **Build TFARAJ Google TV & Smart TV APK**.
3. حمّل ملف **TFARAJ-GoogleTV-APK** (`app-debug.apk`).

### التثبيت على التلفاز:
- **الطريقة الأسهل (Downloader / Send Files to TV)**: انقل ملف `app-debug.apk` للتلفاز وثبّته مباشرة، وسيظهر في شاشة Google TV الرئيسية بفضل أيقونة `tv_banner.png`.
- **أو عبر ADB من الكمبيوتر**:
  `adb connect TV_IP_ADDRESS:5555`
  `adb install app-debug.apk`

---

## 2. شاشات LG webOS و Samsung Tizen
تم تضمين ملفات الإعداد الأصلية لشاشات LG و Samsung داخل مجلدات:
- `webos/appinfo.json` (لأجهزة LG Smart TV عبر `ares-package`)
- `tizen/config.xml` (لأجهزة Samsung Tizen TV عبر Tizen Studio)
