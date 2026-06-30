دفاتري برو Android

هذه نسخة Android حقيقية من تطبيق إدارة الديون.

المحتويات:
- مشروع Android Studio كامل.
- التطبيق يعمل داخل WebView.
- شاشة PIN موجودة.
- البيانات تحفظ داخل التطبيق على الجهاز.
- تصدير فاتورة PDF يعمل من خلال نظام الطباعة في أندرويد.

طريقة تشغيل المشروع:
1) فك ضغط الملف.
2) افتح Android Studio.
3) اختر Open.
4) اختر مجلد DaftariProAndroid.
5) انتظر Gradle Sync.
6) اضغط Run لتشغيله على الهاتف، أو Build > Build APK(s) لاستخراج APK.

طريقة استخراج APK:
Android Studio > Build > Build Bundle(s) / APK(s) > Build APK(s)

مكان APK بعد البناء غالبًا:
app/build/outputs/apk/debug/app-debug.apk

ملاحظة:
إن طلب Android Studio تحميل SDK أو Gradle وافق على التحميل.
إذا ظهر خطأ compileSdk 35، افتح SDK Manager وثبت Android SDK Platform 35 أو غيّر compileSdk في app/build.gradle إلى النسخة المثبتة لديك.
