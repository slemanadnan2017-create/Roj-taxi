# Roj Taxi — MVP لتطبيق تاكسي (مدينة القامشلي)

هذا المستودع يحتوي على قالب مبدئي لتطبيق تاكسي مخصص لمدينة القامشلي.

الهدف: إنشاء MVP يعمل على Android و iOS باستخدام Flutter و Firebase وخرائط Google.

الStack الافتراضي
- الواجهة: Flutter
- الـ Backend: Firebase (Authentication, Firestore, Cloud Functions عند الحاجة)
- الخرائط: Google Maps SDK (مفاتيح API تُضاف محليًا)

ماذا يوجد في الفرع feature/qamishli-mvp
- ملفات توثيقية: docs/architecture.md, docs/setup.md
- ملف إعدادات مبدئية لـ Firebase (شرح أين توضع الملفات)
- مشروع Flutter مبدئي في المسار `flutter_app/` مع شجرة بسيطة (pubspec, lib/main.dart)

كيفية البدء محلياً (مبدئي)
1. ثبت Flutter على جهازك: https://flutter.dev/docs/get-started/install
2. انسخ المستودع:
   git clone https://github.com/slemanadnan2017-create/Roj-taxi.git
3. انتقل للفرع:
   git checkout feature/qamishli-mvp
4. افتح المجلد flutter_app واعمل:
   flutter pub get
5. اتّبع تعليمات docs/setup.md لربط Firebase وخرائط Google.

ملاحظات لمدينة القامشلي
- قد تحتاج إلى مفاتيح خرائط محلية أو ضبط قيود الاستخدام حسب مزوّد الخرائط
- التسعيرة الافتراضية في MVP ستكون بسيطة (مسافة + وقت)

أخطط الآن لإنشاء الفرع feature/qamishli-mvp وإضافة ملفات القالب؛ بعد ذلك سأعطي تعليمات الربط بالتفصيل وتشغيل التطبيق.