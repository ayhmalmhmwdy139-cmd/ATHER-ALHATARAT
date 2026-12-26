# أثر الحضارات | نسخة GitHub Pages و Android

## محتويات المشروع
- `public/index.html`: اللعبة الأصلية كما وصلت، دون إعادة كتابة منطقها.
- `public/manifest.webmanifest`: تعريف تطبيق الويب القابل للتثبيت.
- `public/sw.js`: تخزين ملفات الواجهة الأساسية للعمل دون اتصال بعد أول زيارة.
- `public/icons/`: أيقونات التطبيق.
- `capacitor.config.json`: إعداد تطبيق Android عبر Capacitor.
- `.github/workflows/android-apk.yml`: بناء APK تجريبي تلقائياً عبر GitHub Actions.

## أولاً: النشر على GitHub Pages من الهاتف
1. أنشئ مستودع GitHub جديداً، مثلاً `athar-civilizations`.
2. ارفع **محتويات هذا المجلد** إلى جذر المستودع، وليس ملف ZIP نفسه.
3. افتح Settings ثم Pages.
4. من Build and deployment اختر Deploy from a branch.
5. اختر `main` والمجلد `/ (root)` ثم Save.
6. انتظر انتهاء النشر وافتح الرابط الذي يظهر في صفحة Pages.
7. افتح الرابط من Chrome على Android، ومن قائمة المتصفح اختر «إضافة إلى الشاشة الرئيسية» أو «تثبيت التطبيق» إذا ظهر الخيار.

## ثانياً: بناء APK عبر GitHub Actions
1. ارفع المشروع كاملاً إلى مستودع GitHub، مع مجلد `.github` وملف `package-lock.json`.
2. افتح تبويب Actions في المستودع وفعّل GitHub Actions إذا طلب ذلك.
3. اختر سير العمل `Build Android APK` ثم `Run workflow`.
4. انتظر حتى يصبح التنفيذ أخضر.
5. افتح صفحة التنفيذ الناجح، وانزل إلى Artifacts.
6. نزّل `athar-civilizations-debug-apk` واستخرج ملف APK منه.
7. هذا APK تجريبي للتثبيت والاختبار، وليس إصداراً موقعاً للنشر على Google Play.

## بناء المشروع محلياً
يتطلب Node.js وJava 21 وAndroid SDK:

```bash
npm install
npx cap add android
python3 scripts/patch-android.py
npx cap sync android
cd android
./gradlew assembleDebug
```

المسار المتوقع للنسخة التجريبية:
`android/app/build/outputs/apk/debug/app-debug.apk`

## ملاحظات مهمة
- ملف اللعبة يعتمد حالياً على Three.js من CDN خارجي؛ لذلك يلزم اتصال إنترنت لتحميل مكتبة Three.js عند فتح اللعبة لأول مرة، حتى لو كانت ملفات الواجهة مخزنة محلياً.
- حفظ العالم الحالي يستخدم `localStorage` على الجهاز نفسه. هذا لا ينقل الحفظ تلقائياً بين المتصفح ونسخة APK.
- شاشة تسجيل الدخول، اللعب الجماعي، والسيرفرات العامة ما زالت غير مفعّلة في ملف اللعبة الأصلي؛ تجهيز PWA وAPK لا ينشئ خادماً أو حسابات حقيقية.
- لتحديث اللعبة لاحقاً: عدّل `public/index.html`، ارفع التغييرات، ثم أعد تشغيل سير عمل APK للحصول على نسخة جديدة.
