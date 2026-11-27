# حارس الفرعون — مشروع أندرويد (Capacitor)

## 1) بناء نسخة للتجربة (APK)
المطلوب: Node.js (آخر LTS) + Android Studio.
   npm install
   npx cap add android
   npx capacitor-assets generate --android     (يولّد الأيقونات من مجلد assets)
   npx cap sync
افتح android/app/src/main/AndroidManifest.xml وحط جوه <application> (معرّف تجريبي من جوجل):
   <meta-data android:name="com.google.android.gms.ads.APPLICATION_ID" android:value="ca-app-pub-3940256099942544~3347511713"/>
ثم: npx cap open android
وفي Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s)

## 2) النشر على Google Play
1. اعمل حساب مطوّر على Google Play Console (رسوم لمرة واحدة).
2. غيّر appId في capacitor.config.json لاسم فريد (مثلاً com.yourname.pharaohguard) قبل ما تعمل cap add android.
3. اعمل حساب AdMob، وأنشئ تطبيق + وحدة إعلان Interstitial، وبدّل:
   - معرّف التطبيق في AndroidManifest.xml
   - const AD في www/index.html: حط id وحدتك، وخلّي test:false
   (متضغطش على إعلاناتك بنفسك، ده بيوقف الحساب.)
4. اطلع ملف AAB موقّع: Build > Generate Signed Bundle / APK > Android App Bundle. احتفظ بملف المفتاح (keystore) في مكان آمن، لو ضاع مش هتقدر تحدّث التطبيق.
5. ارفع privacy-policy.html على موقع (GitHub Pages مثلاً) واكتب بريدك فيه، وحط الرابط في Play Console.
6. املأ في Play Console: Data safety، تصنيف المحتوى، وإقرار إن التطبيق فيه إعلانات.
7. راجع شروط جوجل الحالية قبل النشر: الحد الأدنى لـ target API، وأي فترة اختبار مغلق مطلوبة للحسابات الجديدة. الشروط دي بتتغير، فاتأكد منها من صفحة Play Console.
8. كل تحديث: زوّد versionCode في android/app/build.gradle.

## ملاحظات
- لتقليل الإعلانات: غيّر every:1 في const AD (مثلاً 3 = إعلان كل 3 مرات موت).
- اللعبة بتشتغل أوفلاين، ما عدا الإعلانات والخط (Google Fonts) اللي محتاجين نت.
