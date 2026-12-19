🌷 HADJER INVITATIONS — طريقة التشغيل

مهم: المشروع واجهة كاملة مع قاعدة بيانات فعلية عبر Firebase. يلزم إعداد Firebase مرة واحدة حتى تعمل الحسابات، الصور، الدعوات وRSVP. لا تحتاجين إلى شراء استضافة في البداية.

1) فكّي ضغط hadjer_invitations.zip في الكمبيوتر.
2) افتحي https://console.firebase.google.com وأنشئي مشروعاً جديداً باسم Hadjer Invitations.
3) من Project settings > General > Your apps، أضيفي تطبيق Web (أيقونة </>) وانسخي firebaseConfig.
4) افتحي app.js واستبدلي القيم:
   PASTE_API_KEY, PASTE_PROJECT.firebaseapp.com, PASTE_PROJECT_ID,
   PASTE_PROJECT.appspot.com, PASTE_SENDER_ID, PASTE_APP_ID
   بالقيم الحقيقية التي أعطاك Firebase.
5) من Firebase > Authentication > Get started > Sign-in method فعّلي Email/Password.
6) أنشئي حسابك من الموقع بعد تشغيله (حساب الإدارة الذي ستستعملينه).
   بعد تسجيل الدخول، افتحي أدوات المطور بالمتصفح (F12 > Console) واكتبي:
   firebase.auth().currentUser.uid
   انسخي UID. ضعيه مكان PASTE_YOUR_ADMIN_UID في app.js وfirestore.rules.
   (يمكنك أيضاً معرفة UID من Firebase > Authentication > Users).
7) من Firestore Database أنشئي قاعدة بيانات (Start in production mode)، ثم افتحي تبويب Rules والصقي محتوى firestore.rules بعد استبدال UID، ثم Publish.
8) من Storage > Get started، الصقي storage.rules في تبويب Rules ثم Publish.
9) من Authentication > Settings > Authorized domains أضيفي دومين الاستضافة التي ستستخدمينها.

التشغيل السريع:
- أسهل تجربة: افتحي مجلد المشروع في VS Code، ثبّتي إضافة Live Server، ثم اضغطي بزر الفأرة الأيمن على index.html واختاري Open with Live Server.
- للنشر المجاني: ارفعي ملفات المجلد على Netlify أو Firebase Hosting. عند كل تحديث ارفعي الملفات من جديد.
- لا تفتحي index.html مباشرة بالنقر المزدوج؛ استعملي Live Server أو استضافة.

طريقة الاستعمال:
- الزبونة تنشئ حساباً/تدخل، تختار المناسبة والقالب، تعمّر الاستمارة وتضيف صورها، ثم تنسخ رابط الدعوة.
- الضيوف يفتحون الرابط ويضغطون الختم. الموسيقى اختيارية وتحتاج رابط MP3 مباشر؛ المتصفح قد يمنع التشغيل إن لم يكن هناك تفاعل.
- الزبونة تدخل إلى حسابي لمشاهدة RSVP. لوحة الإدارة تعرض كل الدعوات المنشأة.
- روابط الصور تُرفع إلى Firebase Storage. اختاري صوراً خفيفة لتبقى الدعوة سريعة.

ملاحظات مهمة:
- هذا إصدار أولي عملي. رابط الدعوة لا يحتاج حساباً من الضيف، لكن قراءة الدعوة العامة مضبوطة حالياً بقاعدة Firestore؛ إذا أردتِ أن يفتحها أي شخص دون تسجيل، يلزم تعديل قراءة بيانات الدعوة إلى public عبر Cloud Function أو نموذج بيانات عام منفصل. لتفادي كشف بيانات الزبونة، لا تفتحي قراءة كل المستندات للعامة.
- إعداد Firebase ونسخ المفاتيح وUID ضروري. لا تنشري UID أو كلمة مرور الإدارة. لا تضعي أسراراً خاصة في ملفات الواجهة.
- لوحة الإدارة تعرض الدعوات والزبونات التي أنشأت دعوات. لا تجمع بيانات شخصية خارج ما يلزم لتنفيذ الدعوة.
