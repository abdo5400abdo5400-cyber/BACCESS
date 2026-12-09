# BACCESS (باكسس) — Android Demo

هذا مشروع أندرويد أولي لمحفظة تجريبية بالجنيه السوداني (SDG).

## الموجود حالياً
- واجهة عربية واتجاه RTL.
- صفحة رئيسية ورصيد تجريبي.
- شاشة تحويل تجريبي تخصم من الرصيد داخل ذاكرة التطبيق فقط.
- شاشة استلام بمعرّف محفظة تجريبي.
- سجل عمليات وصفحة حساب.

## حدود مهمة
هذا **نموذج تجريبي فقط**: لا يوجد خادم، ولا حسابات حقيقية، ولا دفع أو تحويل أموال حقيقية، ولا تخزين دائم للرصيد. لا تستخدمه لإدارة أموال أو بيانات حساسة.

## فتح المشروع
1. فك ضغط الملف.
2. افتح مجلد `BACCESS-Android` في Android Studio.
3. اسمح بمزامنة Gradle.
4. شغّل التطبيق على محاكي أو هاتف أندرويد.

يتطلب Android Studio حديثاً وJDK 17 مع Android SDK 35.

## Build APK from an Android phone using GitHub Actions

1. Create a GitHub repository and upload the contents of this project (the `.github/workflows/android-apk.yml` file must be included).
2. Open the repository's **Actions** tab. If GitHub asks, enable Actions for the repository.
3. Select **Build BACCESS APK** in the workflow list, tap **Run workflow**, then tap the green **Run workflow** button.
4. Wait for the run to finish successfully. Open the completed run and find **Artifacts** near the bottom.
5. Download **BACCESS-demo-apk**, extract the ZIP on your phone, then tap `app-debug.apk` to install. Android may ask you to allow installs from that browser or file manager.

This is a debug/demo APK, not a production banking or payment app. Transfers and balances are simulated locally; no real money moves.
