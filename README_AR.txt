Outline Time - واجهة ساعة Galaxy Watch 4

المشروع يحتوي على واجهة Watch Face Format بخلفية سوداء وأرقام كبيرة بإطار ملون، مع 40 لونًا للاختيار من محرر تخصيص واجهة الساعة.

مهم قبل التثبيت:
- يلزم أن تكون الساعة على Wear OS 4 أو أحدث لدعم Watch Face Format.
- افحص الإصدار من الساعة: الإعدادات > حول الساعة > معلومات البرنامج.
- هذا مشروع Android جاهز للبناء، وليس ملف APK مبنيًا بعد.

البناء عبر GitHub Actions:
1) ارفع محتويات المجلد إلى مستودع GitHub جديد.
2) افتح تبويب Actions.
3) شغّل Build watch face APK.
4) بعد نجاح البناء افتح Artifacts ونزّل OutlineTime-debug-apk.
5) ثبّت APK على الساعة عبر طريقة تثبيت تطبيقات Wear OS المناسبة.

يمكن أيضًا فتح المجلد في Android Studio ثم تشغيل: gradle :app:assembleDebug
والملف الناتج يكون: app/build/outputs/apk/debug/app-debug.apk
