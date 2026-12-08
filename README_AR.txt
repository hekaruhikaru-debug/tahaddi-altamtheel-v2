تحدّي التمثيل 🎭 — مشروع Android جاهز للبناء

المحتويات:
- app/: تطبيق Android مع WebView يعرض اللعبة من assets/index.html
- .github/workflows/build-apk.yml: بناء APK تلقائياً عبر GitHub Actions
- build.gradle / settings.gradle / gradle.properties: إعدادات Gradle

إصلاح البناء:
- تم توحيد Java sourceCompatibility و targetCompatibility مع Kotlin jvmTarget على Java 17.
- يستخدم المشروع Android Gradle Plugin 8.7.3 و Kotlin Android Plugin 2.0.21 و Gradle 8.9.
- يحتاج البناء إلى JDK 17 و Android SDK 35.

طريقة الاستخدام من الهاتف:
1) فك ضغط الملف.
2) ارفع محتويات المجلد (وليس المجلد الخارجي نفسه) إلى جذر مستودع GitHub.
   يجب أن يظهر app/ و build.gradle و settings.gradle و .github/ مباشرة في صفحة Code.
3) افتح Actions ثم Build Android APK وشغّل Run workflow، أو اعمل Commit على main/master.
4) بعد نجاح البناء افتح نتيجة التشغيل (Run) ثم Artifacts ونزّل tahaddi-altamtheel-apk.
5) فك ضغط الـ Artifact وثبّت app-debug.apk على هاتف Android.

ملاحظة: لا يحتوي المشروع على Gradle Wrapper؛ GitHub Actions يثبت Gradle 8.9 ويشغّله.
التطبيق يعمل محلياً دون إنترنت ولا يحتاج أذونات إنترنت.
