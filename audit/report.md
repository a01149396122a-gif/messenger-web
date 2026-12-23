# كل عيوب «رسايل» في تقرير واحد

أربع تدقيقات لنفس التطبيق، مدموجين في مستند واحد. كل عيب برقم واحد، بخطورته، وبالملف والسطر أو اسم الصورة اللي تثبته. مفيش بند اتشال عشان التقرير يقصر.

**النسخة:** `integration/next` عند `0da9576`. **الحجم:** 235 بند في ستة أقسام، 24 منهم حاسم. **التاريخ:** ٢٣ ديسمبر ٢٠٢٦.

الأرقام هنا متصلة من 1 لـ 235 بالترتيب، ونفس الترتيب على الصفحة.

## سلم الخطورة

- **حاسم** — بيمنع الاستخدام أو بيضيّع معلومة أساسية.
- **واضح** — المستخدم بيشوفه غلط.
- **متوسط** — تعارض ملحوظ بين شاشتين أو مكانين.
- **تحسين** — صغير، بس العدد بيفرق.

## الأقسام

- **الشاشات والمسارات** — 29 بند: 3 حاسم · 3 واضح · 12 متوسط · 11 تحسين
- **نظام التصميم والمقاسات** — 81 بند: 1 حاسم · 33 واضح · 8 متوسط · 39 تحسين
- **استجابة اللمس والهزاز والصوت** — 45 بند: 7 حاسم · 16 واضح · 18 متوسط · 4 تحسين
- **الحركة والتوقيت** — 25 بند: 4 حاسم · 8 واضح · 7 متوسط · 6 تحسين
- **العربي وRTL** — 42 بند: 1 حاسم · 11 واضح · 20 متوسط · 10 تحسين
- **الإتاحة** — 13 بند: 8 حاسم · 3 واضح · 2 متوسط

## ابدأ من هنا: عشرة تبدأ بيهم

مرتبين بالأثر على المستخدم، مش بسهولة الإصلاح. كل واحد وراه بند كامل في قسمه.

1. **علامات التسليم مش باينة في الوضع الفاتح**
   أبيض ٨٠٪ على فقاعة #DCF5EC = تباين ١.١٢:١، فكل رسالة صادرة بلا حالة والتوكنز الصح موجودة ومش مستخدمة.
   القسم: التصميم

2. **قايمة المحادثات بتقول "ابدأ الكلام" وانت عندك رسايل**
   المعاينة بتتحدّث لما تبعت بس، فالقايمة بتكذب على صاحبها في كل رسالة واردة.
   القسم: الشاشات

3. **شيت الملصقات مفيش منه خروج والملصقات مش قابلة للوصول**
   لا إغلاق ولا مقبض ولا Escape، وكل ملصق exposed كصورة بنفس الاسم «ملصق»، فقارئ الشاشة والكيبورد واقفين بره.
   القسم: الشاشات والإتاحة

4. **فتح القفل بالـPIN بيحسب ٣٠ ألف دورة على الـUI thread**
   PBKDF2 بيتنفّذ على الـisolate الرئيسي وقت الضغط على "دخول"، فالفيدباك بتاع الضغطة نفسه مستني الحساب.
   القسم: الحركة والتوقيت

5. **زرار المايك بيفضل ساكت لحد ما getUserMedia يرد**
   من ٣٠٠ مللي لـ٢ ثانية مفيش شريط تسجيل ولا مؤقت ولا أي تغيير، والضغط التاني بيدخل نفس المسار.
   القسم: الحركة والتوقيت

6. **زرار "قبول" المكالمة بيستنى الشبكة قبل ما الشاشة تتغيّر**
   updateStatus قبل setState، فبتفضل شايف accept و decline والنغمة واقفة، فأهم زرار في التطبيق أقلهم استجابة.
   القسم: الحركة والتوقيت

7. **الريأكشن على الرسالة ميّت: هدف ٢٤dp وجولتين شبكة قبل أي تغيير**
   الضغطة بتستنى toggle السيرفر وبعدها refetch كامل، ومفيش هزاز ولا تغيير بصري، فمفيش فرق بينه وبين زرار باظ.
   القسم: الإتاحة والحركة

8. **الهيدر بيمنع تكبير الخط وبيقطع أسماء المحادثات**
   maxScaleFactor 1.3 على الهيدر كله مع maxLines 1 والنظام مسموح له بـ٢.٠، فمستخدم كبير الخط مش هيقرا اسم اللي بيكلمه.
   القسم: الإتاحة

9. **زرار "نشر" الحالة ٤٠dp وشكله معطّل وبدون أي فيدباك**
   الإجراء الأساسي في الشاشة: GestureDetector عريان، ذهبي باهت زي المعطّل، وضغطة وهو مش جاهز مش بتقول حاجة.
   القسم: اللمس

10. **موجة الصوت بتشتغل من الشمال لليمين في تطبيق RTL**
   الرسم والمؤشر بيمشوا من الحافة الشمال، وCustomPaint مش بيتعكس مع Directionality، فالرسالة الصوتية عكس كل حاجة حواليها.
   القسم: العربي

## إزاي اتقرا التطبيق

أربع قراءات لنفس النسخة على `integration/next` عند `0da9576`، كل واحدة من زاوية: جولة حقيقية على نسخة الويب بمقاس ٣٩٠ عرض في ٨٤٤ طول بثمانية وخمسين سكرينشوت، وقراءة كل ملفات التصميم مع إعادة تنفيذ `design_lint_test.dart` بالحرف للتأكد إنه بيعدّي، وقراءة كل معالج ضغطة وكل نداء هزاز وكل `Duration` وكل `AnimationController` وملفات الصوت، وقراءة كل نص عربي في الكود مع مسح لكل واجهة حساسة للاتجاه.

البنود اللي اتكررت في أكتر من تقرير من زوايا مختلفة اتدمجت في بند واحد بكل أدلتها. والبند اللي كان في تقريرين وماكانش نفس العيب اتساب بندين، لأن الإصلاح مختلف.

الخطورة اتوحّدت على أربع درجات، والتقييم اتحوّل حسب المعنى مش حسب اسم الوسم في التقرير الأصلي، لأن الأربع تقارير كانوا بيستخدموا أربع سلالم مختلفة.

## 1) الشاشات والمسارات

عيوب اتشاف في الجولة الحقيقية على نسخة الويب بمقاس ٣٩٠ عرض في ٨٤٤ طول، وفي الكود اللي وراها. كل بند جنبه اسم صورة من مجلد qa عشان تقدر تطابقه.

**29 بند: 3 حاسم · 3 واضح · 12 متوسط · 11 تحسين**

### 1. قايمة المحادثات بتقول "ابدأ الكلام" وانت عندك رسايل واردة

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

الحساب A كان عنده رسالة وملصق من B وبادج غير مقروء "٢"، والمعاينة لسه "ابدأ الكلام". المعاينة بتتحدّث بس لما انت اللي تبعت، فالوارد مش بيسيب أثر في القايمة.

الصور: `48-chatlist-B-preview.png` · `50-chatlist-A-unread.png`

### 2. شيت الملصقات مفيش فيه أي طريقة للإغلاق

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

مفيش زرار إغلاق ولا مقبض، ومش بيتقفل بالضغط بره ولا بـEscape (اتقفل في الجولة بـEscape dispatch بس). فوق أول صف فراغ أسود ضخم، ومفيش تاب إيموجي خالص رغم إن الزرار اسمه "ملصقات وإيموجي".

الصور: `25-sticker-sheet.png`

### 3. هيدر كاتب الحالة بيتداخل مع شريط الحالة

**واضح**: المستخدم بيشوفه غلط.

الهيدر بيقع تحت الـstatus bar في أعلى الشاشة، والزرار العلوي مش في متناول الإصبع.

الصور: `31-status-composer.png`

### 4. الضغط على "حالتي" بيفتح الكاتب بدل ما يعرض الحالة

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

حلقة "حالتي" المفروض تعرض الحالة المنشورة، بس بتفتح كاتب الحالة من الأول. يعني مفيش طريق تشوف بيه حالتك من القايمة.

الصور: `34-status-tap-self.png`

### 5. نص المساعدة في التسجيل مقطوع وملزوق فوق ليبل الإيميل

**واضح**: المستخدم بيشوفه غلط.

نص المساعدة تحت "اسم المستخدم" بيتقطع بنقط تلاتة ("من ٣-٢٠ حرف: حروف إنجليزي، صغيرة وأرقام و _ بـ…") وبيقع فوق ليبل "الإيميل". وبيتقص أكتر بعد ما الحقول تتملى، فاللي بيكتب مش شايف القاعدة اللي بيتحقق بيها.

الصور: `02-signup.png` · `03-signup-filled.png` · `42-signup-B-filled.png`

### 6. ليبلات التسجيل بتقعد على خط الحدود وبتتقص

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

ليبلات كل الحقول (اسمك، اسم المستخدم، الإيميل، كلمة السر، أكد كلمة السر) على خط الحدود بالظبط ومقصوصة من فوق. نفس الحكاية في تسجيل الدخول وحوار الجروب.

الصور: `03-signup-filled.png` · `42-signup-B-filled.png` · `49-signin-A-filled.png` · `56-newgroup-filled.png`

### 7. الطبقات المودالية بدون تعتيم ولا مخرج واضح

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

شيت "محادثة جديدة" من غير scrim ولا مقبض سحب ولا إغلاق، وبيغطي القايمة. الحوارات (اسم المستخدم، مجموعة جديدة، تسجيل الخروج) بتحجب الصفوف اللي وراها من غير ما تعتمها. منيو الضغط المطول كمان بدون خلفية معتمة. والكود فيه مستويين تعتيم: الحوار ٥٤٪ (app_motion.dart:369) والشيت ٤٠٪ (app_theme.dart:450)، فحتى اللي بيتعتم مش بيتعتم بنفس الدرجة.

الكود: `app_motion.dart:369` · `app_theme.dart:450`
الصور: `05-newchat-sheet.png` · `35-newchat-options.png` · `36-newchat-dialog.png` · `38-newgroup-dialog.png` · `40-signout-dialog.png` · `52-received-longpress.png` · `56-newgroup-filled.png`

### 8. البروفايل: زرار "تسجيل خروج" حدّه السفلي بيتقص

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

الزرار ملزوق في آخر الشاشة وحدّه السفلي خارج الشاشة، فبيبان زي زرار مكسور.

الصور: `39-profile-bottom2.png`

### 9. زرار الرجوع مكانه مختلف بين الشاشات

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

على الشمال في المحادثة وتشخيص المكالمات، وعلى اليمين في البروفايل والإعدادات والحساب. في تطبيق كله RTL المفروض يكون في مكان واحد.

الصور: `15-call-diagnostics.png` · `18-settings-account.png` · `20-settings-notifications.png` · `51-chat-A-received.png`

### 10. خلفية المحادثة: أربع سويتشات بنفس الاسم "لون واحد"

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

أربع سويتشات مختلفة كلها مكتوب عليها "لون واحد"، وواحد بس "زي المحادثة". المستخدم مش عارف كل واحد بيعمل إيه.

الصور: `22-settings-chatbg.png`

### 11. شيت المرفقات أطرافه مقطوعة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

زرار "إغلاق" طالع بره الشاشة من فوق، و"ملصق" متقطع من تحت.

الصور: `26-attach-sheet.png`

### 12. شاشة الكاميرا: أسود فاضي بعلامة X صغيرة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

مفيش هيدر ولا رسالة توضيحية ولا طريق للرجوع غير X صغيرة فوق شمال.

الصور: `27-camera-unavailable.png`

### 13. التوستات بتقع فوق المحتوى اللي بتتكلم عنه

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

"مفيش ميك متاح" بتطلع فوق فقاعة الرسالة وبتغطيها، و"مفيش حد بالاسم ده" بتغطي زرار المحادثة الجديدة. و٣٠ نداء SnackBar في البروفايل من غير margin، فبتغطي الكومبوزر على شاشة ٣٦٠. الملف chat_snack.dart:62-65 بيعمل margin صح وبيشرح المشكلة في كومنت، والباقي مش بيستخدمه.

الكود: `chat_snack.dart:62` · `profile_screen.dart:111`
الصور: `29-mic-unavailable.png` · `37-newchat-notfound.png`

### 14. زرار خيارات الرسالة (⋮) بيتداخل مع أول سطر نص

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

بيطلع جوّه الفقاعة على الشمال فوق وبيتداخل مع النص نفسه.

الصور: `51-chat-A-received.png`

### 15. فقاعة الرد بعرض الشاشة كله وفراغ كبير

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

بتمتد بعرض الشاشة وبتسيب مساحة فاضية كبيرة بين الاقتباس ونص الرد.

الصور: `55-reply-sent.png`

### 16. شعار التطبيق درع كورة مش شعار ماسنجر

**تحسين**: صغير، بس العدد بيفرق.

درع أحمر وأزرق في شاشة الدخول والتسجيل. مش رسالة، بس أول حاجة العين تشوفها.

الصور: `01-signin.png` · `02-signup.png`

### 17. مفيش إظهار كلمة السر لحقل "أكد كلمة السر"

**تحسين**: صغير، بس العدد بيفرق.

زرار الإظهار موجود لحقل "كلمة السر" بس، فالتأكيد بيتم على عمى.

الصور: `03-signup-filled.png`

### 18. البروفايل: أول صف بيتقص تحت الهيدر بعد السكرول

**تحسين**: صغير، بس العدد بيفرق.

بعد ما تسكرول، أول صف بيدخل تحت الهيدر ونصه بيختفي.

الصور: `09-profile-bottom.png`

### 19. Tooltip عالق فوق عنوان الشاشة

**تحسين**: صغير، بس العدد بيفرق.

("رجوع"، "الإعدادات") بيفضل ظاهر بعد الرجوع وبيغطي عنوان الشاشة الجديدة.

الصور: `20-settings-notifications.png` · `21-settings-applock.png`

### 20. صفحة الحساب: العنوان مكرر مرتين

**تحسين**: صغير، بس العدد بيفرق.

"الحساب" في الهيدر و"الحساب" تاني كعنوان قسم ورا بعض.

الصور: `18-settings-account.png`

### 21. الإشعارات: صف "إنذار النظام" بلون تحذير ومربك

**تحسين**: صغير، بس العدد بيفرق.

صف برتقالي جوّه إعدادات التطبيق وبيوصّلك لإعدادات المتصفح، ومفيش فرق واضح بين إعداد التطبيق وإعداد النظام.

الصور: `20-settings-notifications.png`

### 22. منيو الضغط المطول: صف الريأكشنز غامض

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

من غير أيقونات ولا ليبلات مفهومة، و"تحديد رسايل" جمع والباقي مفرد. الشكل الوحيد اللي بيفهم منه المستخدم إن دي ريأكشنز هو إنه بيجرّب.

الصور: `30-message-longpress.png`

### 23. البحث: حالة "مفيش نتايج" مش بتقول إيه اللي اتدوّر عليه

**تحسين**: صغير، بس العدد بيفرق.

بتقول مفيش نتايج وخلاص، من غير الكلمة اللي اتكتبت، فمش عارف إذا كان غلط في الكتابة ولا فعلاً مفيش.

الصور: `11-search-noresults.png`

### 24. المكالمات والتشخيص: تخطيط فاضي وهيدر بلون مختلف

**تحسين**: صغير، بس العدد بيفرق.

نص فاضي في نص الشاشة بفراغ كبير حواليه، والهيدر بلون مختلف عن باقي الشاشات.

الصور: `13-calls-empty.png` · `15-call-diagnostics.png`

### 25. شات الجروب: مفيش أسماء ولا صور للأعضاء

**تحسين**: صغير، بس العدد بيفرق.

الهيدر بيقول "عضوان" بس، ومفيش أسماء ولا صور، فمش عارف مين معاك في الجروب غير لو دخلت معلومات الجروب.

الصور: `57-group-chat.png`

### 26. "آخر ظهور قبل دقيقتين" لحساب لسه متعمل

**تحسين**: صغير، بس العدد بيفرق.

حساب اتخلق من ثانية بيقول آخر ظهور قبل دقيقتين. نص حضور مش منطقي وبيوحي بمعلومة مش موجودة.

الصور: `44-chat-AB-empty.png` · `51-chat-A-received.png`

### 27. نسخة التطبيق مكررة في نفس الشاشة

**تحسين**: صغير، بس العدد بيفرق.

بتظهر مرتين، في الإعدادات وفي المساعدة.

الصور: `16-settings.png` · `23-settings-help.png`

### 28. شاشة المكالمة بتدّعي تشفير كامل

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

«المكالمة مشفرة ومؤمنة بالكامل»، والتطبيق نفسه بيرجع لسيرفر TURN (call_diagnostics.dart:248). الصح إن الوسيط مشفّر في الطريق، وده اللي المفروض يتكتب.

الكود: `call_screen.dart:440` · `call_diagnostics.dart:248`

### 29. شاشة الخطأ العامة متصممة بره النظام

**واضح**: المستخدم بيشوفه غلط.

main.dart:131-144 بتكتب المقاسات والأحجام بإيدها (٥٦، ٢٠، ١٥) ومش بتستخدم AppTypography خالص، وبتاخد لون من seed تالت (app_theme.dart:598، «توافق مؤقت مع الشاشات القديمة») مش موجود في أي باليت ولا بيتغيّر مع الثيم. دي الشاشة اللي المستخدم بيشوفها لما التطبيق بيقع.

الكود: `main.dart:131` · `main.dart:135` · `main.dart:144` · `app_theme.dart:598`

## 2) نظام التصميم والمقاسات

قراءة كل ملفات التصميم، وإعادة تنفيذ design_lint_test.dart بالحرف للتأكد إنه بيعدّي (بيعدّي فعلاً)، وبعدها مسح لكل الـ٢٥٦ ملف Dart (حوالي ٧٥ ألف سطر) على القيم اللي اللينت مش شايفها. نسب التباين محسوبة بـWCAG 2.1 من الهيكس الفعلي.

**81 بند: 1 حاسم · 33 واضح · 8 متوسط · 39 تحسين**

### 30. اللينت مسامح ملفات التوكنز، وفيها باليت تانية مش موثقة

**واضح**: المستخدم بيشوفه غلط.

الwhitelist في test/design_lint_test.dart:24-27 بيسمح لكل lib/design/ و lib/theme/ إنها تكتب هيكس براحتها. النتيجة: ٢٠ لون خام جوّه lib/theme/chat_colors.dart:183-251، والكومنت فوقهم (سطر ١٧٩-١٨٠) بيقول «الباليت بتتولّد من نظام الألوان الواحد، مفيش لوحة تانية هنا». فيه لوحة تانية، ونتيجتها إن preset الـocean مش بيغيّر ألوان الاقتباس ولا الفاصل في الشات.

الكود: `test/design_lint_test.dart:24` · `chat_colors.dart:183` · `chat_colors.dart:179`

### 31. اللينت مش شايف height و width غير على SizedBox

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

٩٢ قيمة height خام و٦١ width خام على Container وDecoratedBox وCircleAvatar وAppLogo وBoxConstraints، كلها بره أي قاعدة.

الكود: `test/design_lint_test.dart:37`

### 32. SizedBox متعدد السطور بيفلت من القاعدة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

الريجيكس عايز SizedBox(height: في سطر واحد، وdart format بيحط كل وسيط في سطر. ٤١ حالة حقيقية اتلغى فيها الحارس بفورماتر التيم نفسه، والقيم من 22 لـ300. الأمثلة في قائمة الكود تحت.

الكود: `test/design_lint_test.dart:60` · `status_image.dart:96` · `status_composer_screen.dart:728` · `video_bubble.dart:416` · `chat_composer_bar.dart:431` · `app.dart:569` · `account_settings_screen.dart:172`

### 33. letterSpacing و wordSpacing و TextStyle.height من غير أي قاعدة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

حالات حية: letterSpacing: 4 في البروفايل، وcodeLetterSpacing = 4 في شيت نسيت كلمة السر، و١٨ قيمة line-height خام موزعة على ثمانية ملفات بينها فقاعة النص وشاشات الإعدادات وتسجيل الدخول.

الكود: `profile_screen.dart:395` · `forgot_password_sheet.dart:58` · `chat_text_bubble.dart:61` · `chat_text_bubble.dart:247` · `privacy_settings_screen.dart:155` · `invite_code_dialog.dart:193` · `sign_in_screen.dart:280` · `main.dart:144` · `chat_screen.dart:5261`

### 34. القيم الافتراضية للباراميترز مش بتتفحص

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

بتتكتب بـ= مش بـ: فاللينت مش شايفها. خمس قيم افتراضية على الأقل بتتحكم في مسافات ومقاسات حقيقية: bottomInset = 72 في سنيك الشات، وsize = 64 في حلقة الحالة، وwidth = 120 في موجة الصوت، وslot = 34 في كاتب الحالة، وrows = 7 في سكيلتون القايمة.

الكود: `chat_snack.dart:24` · `status_ring.dart:35` · `voice_waveform.dart:21` · `status_composer_screen.dart:975` · `chat_list_skeleton.dart:10`

### 35. قيم Tween.begin و end من غير قاعدة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

٣٨ موضع كلها أرقام سحرية بين 0.35 و0.97، في شاشة المحادثة وفقاعة النص والكومبوزر وقايمة المحادثات والبوب والتسجيل وحذف الحساب. مفيش أي توكن للـscale.

الكود: `chat_screen.dart:5071` · `chat_text_bubble.dart:316` · `chat_composer_bar.dart:332` · `chat_list_screen.dart:1953` · `pulse_dot.dart:53` · `app_motion.dart:390` · `delete_account_screen.dart:200`

### 36. قاعدة Offset بتقبل Offset(0, n)

**تحسين**: صغير، بس العدد بيفرق.

القاعدة بتشترط إن الاتنين مش صفر، فـstagger_in.dart:84 (const Offset(0, 0.04)) بيفلت.

الكود: `test/design_lint_test.dart:86` · `stagger_in.dart:84`

### 37. Divider و Border و Wrap و Positioned و IconButton(iconSize) من غير قاعدة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

٦ فواصل و٥ عرض حدود و٢ Wrap spacing و١٧ Positioned، كلهم بره أي قاعدة. أرقامهم في قائمة الكود تحت.

الكود: `status_viewers_sheet.dart:321` · `settings_widgets.dart:419` · `chat_list_screen.dart:2458` · `user_avatar.dart:250` · `status_tray.dart:566` · `chat_text_bubble.dart:310` · `call_diagnostics_screen.dart:77`

### 38. ٢٢٩ علامة design-lint: ok، منها ١٣ بدون سبب

**تحسين**: صغير، بس العدد بيفرق.

test/design_lint_test.dart:20-22 بيقول إن العلامة من غير سبب مش استثناء. ١٣ علامة كده، في ملفات الكاش والـoutbox وشاشة المحادثة وفقاعة النص والكومبوزر. مش ضارة دلوقتي، بس بتعلّم التيم إن العلامة ديكور.

الكود: `test/design_lint_test.dart:20` · `test/design_lint_test.dart:143` · `profile_cache.dart:19` · `outbox_flusher.dart:72` · `chat_text_bubble.dart:245` · `chat_screen.dart:3715` · `chat_composer_bar.dart:189`

### 39. تلات استثناءات سببها بيوصف القيمة غلط

**تحسين**: صغير، بس العدد بيفرق.

تلات استثناءات في منتقي المشاركة والتحويل وقايمة المحادثات، سببها بيقول «مؤقت، مش حركة» و«شفافية خلفية أيقونة محفوظة، مش حركة»، والقيمة شفافية مش حركة، و Opacities.a12 موجودة أصلاً.

الكود: `share_target_picker.dart:105` · `forward_picker.dart:127` · `chat_list_screen.dart:1894` · `design_tokens.dart:960`

### 40. video_bubble.dart: ٣١ قيمة خام

**واضح**: المستخدم بيشوفه غلط.

height/width 26 في 417-418، 16 في 486-487 و556-557، 44 في 572-573 و648-649، 48 في 717-718 و723-724، iconSize 20 في 675 و18 في 703 و22 في 726، وBoxConstraints(minWidth: 30, minHeight: 30) في 674 و702. الـ30dp دي هدف لمس أصغر من ٤٨ (شوف أهداف اللمس في قسم الإتاحة)، والباقي تكرار.

الكود: `video_bubble.dart:417` · `video_bubble.dart:674` · `video_bubble.dart:702`

### 41. chat_screen.dart: ٣٧ قيمة خام وتوكنز مكررة

**واضح**: المستخدم بيشوفه غلط.

الأسوأ: fontSize 24 في 3205، 20 في 3242، 11 في 3915، 12 في 3921، 13 في 5259، 10 في 5317، 12 في 6866، 12 في 7190 و7211. وكمان _pinnedBarMinHeight = 48 في 386 مكرر مع Sizes.pinnedBarMinHeight (design_tokens.dart:902)، وtailWidth 8 وtailHeight 10 وcornerRadius 12 في 7321-7323 مكررين مع Sizes.bubbleTailWidth وbubbleTailHeight وRadii.r12.

الكود: `chat_screen.dart:3205` · `chat_screen.dart:386` · `chat_screen.dart:7321`

### 42. status_composer_screen.dart: ٢٦ قيمة خام

**تحسين**: صغير، بس العدد بيفرق.

maxWidth/maxHeight 1280 في 138-139، height 56 في 729، ٧٢×٤٨ في 776-777، ٧٢×٤٠ في 780-781، height 60 في 901، فاصل ١×٢٤ في 935-936، و48 في 684-685 و735-736 و760-761 و995.

الكود: `status_composer_screen.dart:138` · `status_composer_screen.dart:776` · `status_composer_screen.dart:901` · `status_composer_screen.dart:935`

### 43. status_image.dart: نفس الرقم ٢٢ سبع مرات

**تحسين**: صغير، بس العدد بيفرق.

الـdownload pill بيستخدم ٢٢×٢٢ في 97-98 و133-134 و163-164 و312-313 و340-341 و354-355 و370-371، و٧٢×٧٢ في 406-407. سبع نسخ من نفس الرقم السحري في ملف واحد.

الكود: `status_image.dart:97` · `status_image.dart:133` · `status_image.dart:312` · `status_image.dart:406`

### 44. chat_list_screen.dart: ١٧ قيمة خام

**تحسين**: صغير، بس العدد بيفرق.

FAB ٥٦×٥٦ في 2122-2123، دوائر فاضي/خطأ ٨٠×٨٠ في 2237-2238 و2266-2267، أيقونة 36 في 2243 و2274، BoxConstraints(maxWidth: 280) في 2282، CircleAvatar(radius: 26) في 1892 و1914، وDivider(indent: 80, endIndent: 16) في 2458.

الكود: `chat_list_screen.dart:2122` · `chat_list_screen.dart:2237` · `chat_list_screen.dart:2282` · `chat_list_screen.dart:2458`

### 45. status_viewers_sheet.dart: ١٥ قيمة خام

**تحسين**: صغير، بس العدد بيفرق.

سحب الشيت minChildSize 0.35 وmaxChildSize 0.85 في 69-70، المقبض ٣٦×٤ في 91-92، height 52 في 100، 22 في 124، 64 في 265، ٤٤×٤٤ في 271-272، Divider(height: 1, thickness: 1, indent: 72, endIndent: 16) في 321-325، و٦٤×٦٤ في 347-348.

الكود: `status_viewers_sheet.dart:69` · `status_viewers_sheet.dart:100` · `status_viewers_sheet.dart:321`

### 46. status_tray.dart: ١٥ قيمة خام

**تحسين**: صغير، بس العدد بيفرق.

_tileWidth = 76 في 467، Border.all(width: 2) في 566، width: 1.5 في 703، height 1.33 في 594 و727 (ارتفاع سطر مستخدم كصندوق)، ٢٢×٢٢ في 561-562، ١٨×١٨ في 698-699، ٦٤×٦٤ في 760-761، ٤٤×١٠ في 769-770.

الكود: `status_tray.dart:467` · `status_tray.dart:566` · `status_tray.dart:594` · `status_tray.dart:769`

### 47. شريط الحالات بياخد مساحة ثابتة فوق القايمة

**تحسين**: صغير، بس العدد بيفرق.

حوالي ١٢٠ بكسل محجوزة فوق قايمة المحادثات حتى لو مفيش غير حالة واحدة أو مفيش حالات خالص، فالمساحة اللي بتتبقى لأول محادثة أقل من اللازم.

الصور: `04-chatlist-empty.png` · `58-chatlist-with-group.png`

### 48. settings_kit.dart بيعمل صف إعدادات تاني من الصفر

**واضح**: المستخدم بيشوفه غلط.

أربع ثوابت خام في 7-10: _iconBox = 36، _radioMinHeight = 56، _dividerIndent = 66، _tileMinHeight = 64. و Sizes.listTileMinHeight = 76 موجود ومش مستخدم هنا. ده أصل بند «صفوف الإعدادات اتصممت مرتين» تحت.

الكود: `settings_kit.dart:7`

### 49. status_delete_dialog.dart: ٨ قيم خام

**تحسين**: صغير، بس العدد بيفرق.

BoxConstraints(maxWidth: 320) في 24، ٤٨×٤٨ في 31-32، height 1.5 في 60، height 48 في 69 و92، BorderSide(width: 1.5) في 74.

الكود: `status_delete_dialog.dart:24` · `status_delete_dialog.dart:60` · `status_delete_dialog.dart:74`

### 50. chat_text_bubble.dart: نص الفقاعة ب٨ أرقام خام

**واضح**: المستخدم بيشوفه غلط.

fontSize 16 وheight 1.5 في 59-61، fontSize 12 في 161 و347، height 1.2 في 247، 1.3 في 261، 1.1 في 349، Wrap(spacing: 4) في 310.

الكود: `chat_text_bubble.dart:59` · `chat_text_bubble.dart:161` · `chat_text_bubble.dart:310`

### 51. chat_media_bubble.dart: الـskeleton بيكدب على المقاس

**واضح**: المستخدم بيشوفه غلط.

200×150 و120×90 في 68-69، size 26 في 129، fontSize 14 في 143، 11 في 151.

الكود: `chat_media_bubble.dart:68` · `chat_media_bubble.dart:129`

### 52. chat_composer_bar.dart: ٩ قيم خام

**واضح**: المستخدم بيشوفه غلط.

fontSize 13 في 95، height 44 في 387، ٤٨×٤٨ في 432-433، ١٨×١٨ في 443-444، size 22 في 452.

الكود: `chat_composer_bar.dart:95` · `chat_composer_bar.dart:387` · `chat_composer_bar.dart:432`

### 53. status_report_sheet.dart: ٧ قيم خام

**تحسين**: صغير، بس العدد بيفرق.

المقبض ٣٦×٤ في 77-78، height 48 في 109 و135، ١٨×١٨ في 147-148.

الكود: `status_report_sheet.dart:77` · `status_report_sheet.dart:109`

### 54. chat_wallpaper_sheet.dart: ٧ قيم خام

**تحسين**: صغير، بس العدد بيفرق.

height 92 في 99، width 68 في 115، ٤٠×٤٠ في 215-216، size 20 في 129، 16 في 225.

الكود: `chat_wallpaper_sheet.dart:99` · `chat_wallpaper_sheet.dart:115` · `chat_wallpaper_sheet.dart:215`

### 55. link_preview_card.dart: ثلاث قيم خام

**تحسين**: صغير، بس العدد بيفرق.

maxWidth 260 في 106، height 110 في 219 و234.

الكود: `link_preview_card.dart:106` · `link_preview_card.dart:219`

### 56. media_preview_screen.dart: أربع قيم خام

**تحسين**: صغير، بس العدد بيفرق.

maxHeight 520 في 327 و337، ٢٢٠×٢٢٠ في 367-373، size 64.

الكود: `media_preview_screen.dart:327` · `media_preview_screen.dart:367`

### 57. profile_screen.dart: أيقونات الصفوف ٢٠ بينما أيقونة الثيم ٢٤

**واضح**: المستخدم بيشوفه غلط.

عشر أيقونات size: 20 في 810 و823 و839 و852 و883 و896 و909 و919 و935 و950، وiconTheme العام ٢٤ (app_theme.dart:544-547). كل أيقونة صف أصغر ٤dp من أيقونات التطبيق من غير ما حد يقرر، وكمان letterSpacing: 4 في 395.

الكود: `profile_screen.dart:810` · `profile_screen.dart:395` · `app_theme.dart:544`

### 58. app.dart: الشعار والسبينر بإيدهم

**تحسين**: صغير، بس العدد بيفرق.

logo size 64 في 565، سبينر ٣٨×٣٨ بـstrokeWidth 3 في 570-573، أيقونة خطأ size 48 في 609. ده السبينر الوحيد في التطبيق بحد ٣px.

الكود: `app.dart:565` · `app.dart:570` · `app.dart:609`

### 59. lock_screen.dart: أربع قيم خام

**تحسين**: صغير، بس العدد بيفرق.

AppLogo(size: 44) في 173، height 40 في 232، height 44 في 536، سبينر ٢٠×٢٠ في 552-554.

الكود: `lock_screen.dart:173` · `lock_screen.dart:232` · `lock_screen.dart:536` · `lock_screen.dart:552`

### 60. خمسة مقاسات للشعار بدون توكن

**تحسين**: صغير، بس العدد بيفرق.

AppLogo(size: 56) في settings_screen.dart:348، (26) في chat_list_screen.dart:2026، والافتراضي 40 في app_design.dart:265، و٤٤ في lock_screen.dart:173، و٦٤ في app.dart:565. خمسة مقاسات لنفس العلامة.

الكود: `settings_screen.dart:348` · `chat_list_screen.dart:2026` · `app_design.dart:265` · `lock_screen.dart:173` · `app.dart:565`

### 61. chats_settings_screen.dart: ثلاث قيم خام

**تحسين**: صغير، بس العدد بيفرق.

height 260 في 357، _swatchWidth = 64 و_swatchHeight = 88 في 380-381.

الكود: `chats_settings_screen.dart:357` · `chats_settings_screen.dart:380`

### 62. user_avatar.dart: عرض حد ٢ في مكانين

**تحسين**: صغير، بس العدد بيفرق.

250-252 و270، بينما Sizes.borderWidth = 1 وSizes.focusBorderWidth = 2 موجودين.

الكود: `user_avatar.dart:250` · `user_avatar.dart:270`

### 63. call_diagnostics_screen.dart: Wrap بمسافات مختلفة

**تحسين**: صغير، بس العدد بيفرق.

Wrap(spacing: 8, runSpacing: 6) في 77-78، وكل Wrap تاني في التطبيق بيستخدم ثوابت Space أو مفيش.

الكود: `call_diagnostics_screen.dart:77`

### 64. ChatHeaderMetrics بيوصف هيدر مش موجود

**واضح**: المستخدم بيشوفه غلط.

design_tokens.dart:11-32 بيعرّف ١٠ قيم، ٦ منهم مش بيتقروا خالص (titleSize 18، subtitleSize 13، edgePadding، avatarGap، backGap، titleWeight)، والكومنت فوقهم بيقول «أفاتار 36، اسم 16 semibold، حالة 12» والكود بيقول أفاتار ٤٠ وعنوان ١٨ وحالة ١٣. الهيدر الحقيقي بيستخدم chatMessageText (16) في app_header.dart:242-248. الكلاس اللي اسمه «المواصفة» بيوصف هيدر اتغيّر من زمان.

الكود: `design_tokens.dart:11` · `app_header.dart:242`

### 65. توكنز ميتة ومقياس radius ب١٧ قيمة

**تحسين**: صغير، بس العدد بيفرق.

مش مستخدم في أي مكان: Radii.r11 (778)، r28 (786)، r32 (787)، Sizes.recordingDotSize (905)، wallpaperPreviewHeight (916)، waveformBarGap (920)، waveformMaxHeight (921)، doodleDotRadius (844)، AppTypography.overline (558، صفر استخدام مقابل ٢٩ لـcaption). مقياس الـradius ١٧ قيمة لـ١٢ استخدام، والمسافات ٢٦ قيمة منها u13 (استخدام واحد) جنب u14 (١٠ استخدامات). مفيش مقياس مقيّد، وده سبب معظم البنود اللي جاية.

الكود: `design_tokens.dart:778` · `design_tokens.dart:905` · `design_tokens.dart:558`

### 66. الزرار الأساسي بيتطلع بشكلين

**واضح**: المستخدم بيشوفه غلط.

app_button.dart:66 بيستخدم Radii.pill (كبسولة)، وfilledButtonTheme بيستخدم radii.md = 12. النتيجة: تسجيل الدخول وحذف الحساب وقفل التطبيق وطلب الإذن مستطيل بـ١٢dp، وإضافة شخص كبسولة. ٢٣ استخدام FilledButton مقابل ٨ AppButton، وواحد بس من الـAppButton بره المعرض.

الكود: `app_button.dart:66` · `app_theme.dart:395` · `sign_in_screen.dart:288` · `add_person_sheet.dart:422`

### 67. الزرار الأساسي بيتطلع بلونين

**واضح**: المستخدم بيشوفه غلط.

الافتراضي emerald (#006B58)، وapp_empty_state.dart:79-86 بيقلب كل CTA في الحالة الفاضية لـaccentGold. يعني «كمّل» أخضر في تسجيل الدخول وذهبي في قايمة فاضية.

الكود: `app_empty_state.dart:79` · `app_theme.dart:41`

### 68. زرار الإرسال متعمل تلات مرات

**واضح**: المستخدم بيشوفه غلط.

chat_composer_bar.dart:431-434 صندوق ٤٨×٤٨ + ElevatedButton من غير لون، فبياخد افتراضي Material 3 (surfaceContainerLow) لأن elevatedButtonTheme مش معرّف في AppTheme.build. media_preview_screen.dart:264-275 دايرة accentGold. chat_composer_bar.dart:271-300 (زرار الكومبوزر العادي) دايرة ذهبية بـgoldGlow. تلات أشكال لفعل واحد.

الكود: `chat_composer_bar.dart:431` · `media_preview_screen.dart:264` · `chat_composer_bar.dart:271`

### 69. فقاعة الرسالة بتتنفّذ مرتين وتلات مقاسات خط

**واضح**: المستخدم بيشوفه غلط.

الفقاعة الحية (chat_text_bubble.dart:58-66) 16sp بـline-height 1.5. فقاعة المكتبة (message_bubble.dart:197-208) 16sp بـ1.65. توكن الشات الموثّق (chat_colors.dart:426-427) بيقول ١٧ / 1.37، والكومبوزر بيستخدمه (chat_composer_bar.dart:189-190). فاللي بتكتبه ١٧، واللي بتقراه ١٦، والمكتبة بتقول ١٦ بصندوق سطر مختلف. والفقاعة نفسها مستثناة من اللينت بتعليق «لحد ما التوكنز تتحدّث» (chat_text_bubble.dart:59-61)، يعني التعارض مقصود ومستمر.

الكود: `chat_text_bubble.dart:58` · `message_bubble.dart:197` · `design_tokens.dart:595` · `chat_colors.dart:426` · `chat_composer_bar.dart:189`

### 70. سطر الميتا في الفقاعة ١٣ مقابل ١١.٥

**واضح**: المستخدم بيشوفه غلط.

الحي: chat_screen.dart:5254-5262 بيعمل TextStyle(fontSize: 13, height: 1.2). الموثّق: chat_colors.dart:434 (timeSize = 11.5). المكتبة: AppTypography.badge = 11.5. تلات مصادر وقيمتين، والحي هو الشاذ.

الكود: `chat_screen.dart:5254` · `chat_colors.dart:434` · `design_tokens.dart:1815`

### 71. الـplaceholder في الكومبوزر أكبر من النص اللي بيتكتب

**واضح**: المستخدم بيشوفه غلط.

chat_composer_bar.dart:203 بيحط hintStyle.fontSize = messageSize + 1 = 18، والنص نفسه في 189 بـ١٧. الـplaceholder حرفياً أكبر من اللي بيحل مكانه.

الكود: `chat_composer_bar.dart:203` · `chat_composer_bar.dart:189`

### 72. كارت الإعدادات متعمل مرتين، وده مكتوب في الكود

**واضح**: المستخدم بيشوفه غلط.

settings_kit.dart:44-88 (SettingsKitCard) وsettings_widgets.dart:407-450 (SettingsCard)، الاتنين radius 16 وحد 1. وهد settings_kit.dart:12-17 بيكتب السبب: «لأن الملف المشترك ملك شاشات تانية شغالة على نفس الوقت». تصميمين متوازيين للإعدادات، بالاعتراف.

الكود: `settings_kit.dart:44` · `settings_kit.dart:12` · `settings_widgets.dart:407`

### 73. عنوان القسم فوق الكارت بإيقاع رأسي مختلف

**واضح**: المستخدم بيشوفه غلط.

settings_kit.dart:26-38: start/end u16، top u16، bottom u8. settings_widgets.dart:394-404: top spacing.sm (8)، bottom spacing.sm (8). نفس العنصر، ١٦ فوق مقابل ٨ فوق.

الكود: `settings_kit.dart:26` · `settings_widgets.dart:394`

### 74. فاصل الصفوف بأربع مسافات بادئة وارتفاعين

**واضح**: المستخدم بيشوفه غلط.

settings_kit.dart:55-58 (height 0.8, indent 66)، settings_widgets.dart:417-425 (height 1, thickness 0.8, indent 66)، status_viewers_sheet.dart:321-325 (thickness 1, indent 72)، chat_list_screen.dart:2458 (indent 80, endIndent 16). أربع قيم (0 / 66 / 72 / 80) وارتفاعين لنفس الفاصل.

الكود: `settings_kit.dart:55` · `settings_widgets.dart:417` · `status_viewers_sheet.dart:321` · `chat_list_screen.dart:2458`

### 75. ارتفاع صف الإعدادات ٦٤ و٥٦ و٧٦

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

settings_kit.dart:120 (minHeight 64)، settings_widgets.dart:499 و640 (64) وصف الراديو في 710 (touchTargetMin + u8 = 56)، وSizes.listTileMinHeight = 76 مستخدم في قايمة المحادثات بس (chat_list_screen.dart:1749,1870). تلات ارتفاعات لصف واحد.

الكود: `settings_kit.dart:120` · `settings_widgets.dart:499` · `settings_widgets.dart:640` · `settings_widgets.dart:710` · `chat_list_screen.dart:1749`

### 76. صف السويتش بلغتين بصريتين جوّه نفس الودجت

**واضح**: المستخدم بيشوفه غلط.

settings_widgets.dart:592-635 (receiptStyle: true) بيكتب ألوان واتساب بالإيد (0xFF0B141A، 0xFF8696A0، 0xFF00A884، 0xFF008069، 0xFF2F3B43، 0xFFD1D7DB)، وأيقونة 22، وTransform.scale(.85)، وtrackOutlineWidth: 0. الفرع الافتراضي (636-670) بيستخدم accentGold وأخواتها بصندوق أيقونة 36 وSizes.iconMd. نفس الكنترول، تصميمين، بيتغيّروا ببوليان.

الكود: `settings_widgets.dart:592` · `settings_widgets.dart:636`

### 77. الحالة الفاضية متعملة تلات مرات

**واضح**: المستخدم بيشوفه غلط.

app_empty_state.dart:52-56 (دايرة 88، أيقونة 48، عنوان 17، عرض 460، زرار ذهبي r12). design/empty_state.dart:45-52 (دايرة 80، أيقونة 32، عنوان 21، عرض 280، AppButton كبسولة). chat_list_screen.dart:2236-2290 (دايرة 80، أيقونة 36، عنوان 21، عرض 280، TextButton.icon في واحدة وFilledButton في التانية). الأول بس هو المستخدم (١٢ مرة)، ونسخة المكتبة ميتة.

الكود: `app_empty_state.dart:52` · `empty_state.dart:45` · `chat_list_screen.dart:2236`

### 78. عنوان الشاشة ١٦ في الهيدر و٢١ في AppBar

**واضح**: المستخدم بيشوفه غلط.

app_header.dart:242-248 بيرسم العنوان بـchatMessageText = 16sp w600. app_theme.dart:416-419 بيحط AppBarTheme.titleTextStyle = pageTitle = 21sp w700، وده بيستخدمه التلات شاشات اللي لسه بتبني AppBar خام: avatar_crop_screen.dart:161-168، call_diagnostics_screen.dart:32، media_viewer.dart:908-912.

الكود: `app_header.dart:242` · `app_theme.dart:416` · `avatar_crop_screen.dart:161` · `call_diagnostics_screen.dart:32` · `media_viewer.dart:908`

### 79. خلفية الهيدر مختلفة في التلات شاشات الخام

**تحسين**: صغير، بس العدد بيفرق.

AppHeader بيرسم chat.topBarBg (app_header.dart:170) اللي هو أبيض في الفاتح وdarkCanvas في الغامق (chat_colors.dart:234)، مش colors.card اللي AppBarTheme.backgroundColor بيستخدمه (app_theme.dart:405).

الكود: `app_header.dart:170` · `chat_colors.dart:234` · `app_theme.dart:405`

### 80. زوايا الحوار ٢٠ و١٦ و١٢

**واضح**: المستخدم بيشوفه غلط.

status_delete_dialog.dart:20-21 بيستخدم radii.xl (20) للحوار و72,86 (20) للزراير. dialogTheme في app_theme.dart:457-459 بيستخدم radii.lg (16). والزراير الافتراضية radii.md (12). تلات زوايا لحوار واحد.

الكود: `status_delete_dialog.dart:20` · `app_theme.dart:457`

### 81. حقل الإدخال متعمل مرتين بلغتين مختلفتين

**واضح**: المستخدم بيشوفه غلط.

app_field.dart (١٩٥ سطر، مستخدم مرة واحدة في app_header.dart:479) مقابل ٤٣ TextField/TextFormField خام في ٢٣ ملف. الثيم بيحط filled: false مع ليبل عايم (app_theme.dart:551-583)، والكومبوزر بيحط filled: false وborder: InputBorder.none وisDense مع ١٣dp حشو رأسي (chat_composer_bar.dart:195-214). لغة outlined+floating ولغة borderless.

الكود: `app_field.dart:1` · `app_header.dart:479` · `app_theme.dart:551` · `chat_composer_bar.dart:195`

### 82. أيقونة الصف ٢٠ و٢٢ و٢٤

**واضح**: المستخدم بيشوفه غلط.

profile_screen.dart بيستخدم 20 عشر مرات، settings_widgets.dart:616 بيستخدم 22، iconTheme العام 24 (app_theme.dart:544-547)، وsettings_kit.dart:136 بيستخدم Sizes.iconMd (20). تلات مقاسات لأيقونة صف.

الكود: `profile_screen.dart:810` · `settings_widgets.dart:616` · `app_theme.dart:544` · `settings_kit.dart:136`

### 83. السبينر بأحداشر مقاس

**واضح**: المستخدم بيشوفه غلط.

أحداشر مقاس من 12 لـ132، وأربعة وأربعين نداء بـstrokeWidth: 2 خام. AppButton بس هو اللي بياخد سماكته من توكن. المقاسات والأماكن في قائمة الكود تحت.

الكود: `voice_waveform.dart:165` · `chat_screen.dart:3794` · `status_image.dart:406` · `app.dart:570`

### 84. مكتبة التصميم شبه ميتة، واللي معمول بإيده هو الشغال

**واضح**: المستخدم بيشوفه غلط.

استيرادات lib/widgets/design/\* من lib/features = ١١. AppCard وChatRow وListSection وNoticeCard وMessageBubble وEmptyState صفر استخدام بره المعرض. وفي نفس الوقت chat_screen.dart (٧٥٩٥ سطر) وchat_list_screen.dart (٢٦٢٦ سطر) بيعيدوا بناء الفقاعة والصف بإيدهم. design_library.dart:3 بيقول «كل الشاشات بتبني عليها»، وده مش صحيح. نفس الحكاية في الاستجابة: AppButton له استخدام إنتاجي واحد (add_person_sheet.dart:422)، وChatRow صفر، و٧ Pressable بس لكل ~٤٥٩ هدف لمس.

الكود: `design_library.dart:3` · `add_person_sheet.dart:422` · `chat_screen.dart:1` · `chat_list_screen.dart:1`

### 85. مقياسين للخطوط

**واضح**: المستخدم بيشوفه غلط.

AppTypography (design_tokens.dart:517-640): 10 / 11.5 / 12.5 / 12.5 / 14 / 15 / 15.5 / 15.5 / 16 / 16.5 / 17 / 19 / 21 / 26. وstatusFont\* (status_tokens.dart:303-310): 9 / 12 / 13 / 14 / 15 / 16 / 18 / 24. موديول الحالة عنده ٢٨ موضع TextStyle(fontSize: statusFontN) ومش بيلمس AppTypography خالص. وstatusFont9 (9sp) أقل من الحد اللي التطبيق نفسه بيقوله (overline = 10sp).

الكود: `design_tokens.dart:517` · `status_tokens.dart:303`

### 86. اسمين لنفس الستايل

**تحسين**: صغير، بس العدد بيفرق.

meta (12.5 w500 h1.45) وcaption (12.5 w400 h1.50) نفس المقاس بوزن وصندوق سطر مختلفين، مستخدمين ٤٩ و٢٩ مرة بدون قاعدة. وtypography.meta وtexts.bodySmall نفس الستايل باسمين (٤٩ مقابل ٦٠ استخدام)، وbodySmall/bodyMedium/bodyLarge بيعملوا shadow لـmeta/subtitle/body واحد بواحد (app_theme.dart:374-380).

الكود: `design_tokens.dart:517` · `app_theme.dart:374`

### 87. ستايل الزرار مستخدم كعنوان صف

**واضح**: المستخدم بيشوفه غلط.

settings_screen.dart:368-369 بيمرر titleStyle: context.typography.button (15 w600 h1.40) لصف «تسجيل الخروج»، وكل صف تاني بـlistTitle (16.5 w500 h1.50). صف الخروج بيبان زي زرار مش زي صف.

الكود: `settings_screen.dart:368`

### 88. ستايل الميتا مستخدم لاسم مُرسِل

**تحسين**: صغير، بس العدد بيفرق.

chat_screen.dart:3247 بيرسم «(انت)» بستايل الوقت.

الكود: `chat_screen.dart:3247`

### 89. line-height العنوان الرئيسي بيتكتب تاني كل شاشة

**تحسين**: صغير، بس العدد بيفرق.

status_viewer_screen.dart:869 بيعمل displayTitle.copyWith(height: 1.45) والتوكن أصلاً 1.45 (design_tokens.dart:568)، وprivacy_settings_screen.dart:268 بيستخدم 1.45 خام و155 بيستخدم 1.5.

الكود: `status_viewer_screen.dart:869` · `design_tokens.dart:568` · `privacy_settings_screen.dart:268`

### 90. ارتفاع الهيدر بيتجاهل الباراميتر بتاعه

**تحسين**: صغير، بس العدد بيفرق.

app_header.dart:154-156 بيحسب preferredSize من barHeight، والتخطيط في 178-179 بيستخدم height الثابت (56). أي شاشة تمرر barHeight: 64 بتاخد ٦٤ معلن و٥٦ مرسوم. كامن دلوقتي لأن المستدعي الوحيد (chat_screen.dart:6702) بيمرر 56.

الكود: `app_header.dart:154` · `chat_screen.dart:6702`

### 91. نص الفقاعة بيتقاس بأرقام سحرية

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:5298-5301: width = tp.width + 2، وبعدها += 34 لـ«معدّلة»، و+= 4 + TickMark.width. ده اللي بيقرر إذا كان سطر الميتا يقعد جوّه آخر سطر نص ولا ينزل سطر لوحده. غلطة ٢dp في مقاسات Cairo/Naskh بتقلب التخطيط، والكومنتات نفسها بتقول إن الأرقام بالتجربة.

الكود: `chat_screen.dart:5298`

### 92. clamp ميت في الكومبوزر

**تحسين**: صغير، بس العدد بيفرق.

chat_composer_bar.dart:256-260: BoxConstraints.tightFor(width: 34.clamp(48, ∞), height: 46.clamp(48, ∞)). الـ٣٤ والـ٤٦ بيتحولوا فوراً لـ٤٨، فالكود بيقول ٣٤×٤٦ وبيتصرف ٤٨×٤٨.

الكود: `chat_composer_bar.dart:256`

### 93. صندوق ٢٢٠dp ثابت لميديا منتهية

**تحسين**: صغير، بس العدد بيفرق.

chat_screen.dart:3638-3640: Container(width: 220) بدون maxWidth. مع هوامش الفقاعة (١٢+١٢) وحشوها (٤+٤) المتاح على شاشة ٣٢٠ هو ٢٨٨، فبيدخل اليوم، وهيتقص أول ما توكن أو هامش يكبر.

الكود: `chat_screen.dart:3638`

### 94. فقاعة الميديا بدون نسبة أبعاد، والـplaceholder بيكدب

**واضح**: المستخدم بيشوفه غلط.

chat_media_bubble.dart:68 بيحجز ٢٠٠×١٥٠ (٤:٣) وchatImageBox (247-285) بيطلع من ٦٤×٦٤ لـ٢٦٢×٣٢٠. والصورة BoxFit.cover لما النسبة تعدي ٣٢٠ (277-279)، فالسكرينشوتس الطويلة بتتقص، والـskeleton بينط للمقاس الحقيقي لما تحمّل. فيه AspectRatio واحد في التطبيق كله (video_bubble.dart:639).

الكود: `chat_media_bubble.dart:68` · `chat_media_bubble.dart:247` · `chat_media_bubble.dart:277` · `video_bubble.dart:639`

### 95. الملصق بيتشوّه وبيترسم جوّه فقاعة خضرا

**واضح**: المستخدم بيشوفه غلط.

chat_screen.dart:3771-3775 بيطبّق width.clamp(96,160) وheight.clamp(96,160) كل واحد لوحده، فملصق ٢٠٠×٤٠ بيبقى ١٦٠×٩٦ وبيتحط في صندوق مش بنسبته. وفي المحادثة الملصق المبعوت بيترسم جوّه فقاعة خضراء كبيرة بدل ما يبان لوحده.

الكود: `chat_screen.dart:3771`
الصور: `46-chat-AB-sticker.png`

### 96. زاوية الفقاعة مش متابعة زاوية الصورة جوّاها

**تحسين**: صغير، بس العدد بيفرق.

الفقاعة Radii.r18 (chat_screen.dart:5495-5502) والصورة جوّاها Radii.r10 (chat_media_bubble.dart:52-53 و76-77). الزوايا المتداخلة مش متابعة بعض، فبتبان فرجة ٨dp من زاوية الفقاعة حوالين الصورة.

الكود: `chat_screen.dart:5495` · `chat_media_bubble.dart:52`

### 97. ميديا الحالة بدون حارس نسبة

**تحسين**: صغير، بس العدد بيفرق.

status_image.dart بيستخدم pill ٧٢×٧٢ وchips ٢٢×٢٢ فوق صورة full-bleed بدون AspectRatio، فحالة عريضة أو طويلة جداً بتعتمد على BoxFit بالكامل.

الكود: `status_image.dart:406`

### 98. توكن الأفاتار بيعمل شغل مش بتاعه

**تحسين**: صغير، بس العدد بيفرق.

Sizes.avatarChatHeader = 36 موثّق كـ«أفاتار هيدر المحادثة» ومستخدم كصندوق أيقونة في الإعدادات (settings_widgets.dart:508-509,646-647) وفي البروفايل (profile_screen.dart:1041-1042)، وأفاتار الهيدر الحقيقي ChatHeaderMetrics.avatar = 40 (chat_screen.dart:6449-6450).

الكود: `settings_widgets.dart:508` · `profile_screen.dart:1041` · `chat_screen.dart:6449`

### 99. علامات التسليم مش باينة في الوضع الفاتح، ومفيش حالة قراءة

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_colors.dart:207-209: statusSent = 0xCCFFFFFF (أبيض ٨٠٪) وstatusDelivered = 0xE6FFFFFF (٩٠٪) على outgoingBubble = #DCF5EC. النسبة ١.١٢:١ و١.١٣:١ والمطلوب ٣:١. السبب مكتوب فوقهم: «على الفقاعة الخضرا التكات بيضا، زي واتساب»، وده كان صح على الباليت البديل lightMineral (#0F6B50) مش على اللي بيتشحن. مستخدمين في chat_screen.dart:5099,5101. والنتيجة اللي المستخدم بيشوفها: علامة صح صغيرة جنب الوقت ونفس الشكل في ١:١ والجروب، بدون تسليم ولا قراءة. والتوكنز الصح (tickSent #5F6F68 = ٤.٦٢:١، tickDelivered #3C5348 = ٧.٢٦:١) متعرّفين في app_theme.dart:63-64 في الأربع باليتات ومش مقروءين في أي مكان.

الكود: `chat_colors.dart:207` · `app_theme.dart:63` · `chat_colors.dart:210` · `chat_screen.dart:5099` · `chat_colors.dart:206`
الصور: `45-chat-AB-sent.png` · `46-chat-AB-sticker.png` · `55-reply-sent.png`

### 100. اسم صاحب الاقتباس بيفشل AA في الفاتح

**واضح**: المستخدم بيشوفه غلط.

chat_colors.dart:216: #3F8F73 على quoteInBg #EFF3F1 = ٣.٤٨:١، وعلى quoteOutBg #F4F4F4 = ٣.٥٤:١. النص 13sp w600 (chat_text_bubble.dart:244-249)، ومحتاج ٤.٥:١.

الكود: `chat_colors.dart:216` · `chat_text_bubble.dart:244`

### 101. فاصل الهيدر تحت ٣:١ في الفاتح

**واضح**: المستخدم بيشوفه غلط.

chat_colors.dart:237: barDivider #8A9691 على inputBarBg #F4F4F4 = ٢.٧٩:١، والمطلوب ٣:١ للفواصل. بيعدّي على الأبيض (٣.٠٦:١)، وده غالباً اللي اتقاس عليه.

الكود: `chat_colors.dart:237`

### 102. accentGoldBorder بيفشل AA لو استخدم كنص

**تحسين**: صغير، بس العدد بيفرق.

app_theme.dart:46: #99781D على surface #F4F7F6 = ٣.٨٥:١ وعلى card #FFFFFF = ٤.١٥:١. كحد عادي (٣.٢٨ و٣.٥٣ وده اللي التوكن بيضمنه). مفيش استخدام كنص اليوم، بس ده تحذير لحد ما حد يستخدمه.

الكود: `app_theme.dart:46` · `design_tokens.dart:151` · `chat_text_bubble.dart:334` · `chat_screen.dart:5486`

### 103. لون اسمه "معطّل" بيحمل نص حقيقي

**تحسين**: صغير، بس العدد بيفرق.

textDisabled #57636B (app_theme.dart:41) مستخدم كنص جسم في settings_widgets.dart:565 وchat_media_bubble.dart. بيعدّي التباين (٦.١٧:١ على الكارت)، بس لون اسمه disabled وهو شايل محتوى فخ دلالي.

الكود: `app_theme.dart:41` · `settings_widgets.dart:565`

### 104. نقطة الأونلاين ٣.٦٦:١ على الكانفس

**تحسين**: صغير، بس العدد بيفرق.

chat_colors.dart:251: #178A46 على chatCanvas #ECEAE2 = ٣.٦٦:١ (بيعدّي ٣:١ للعنصر الرسومي)، بس الكومنت فوقها بيقول إنها اتظبطت لـ#F4F4F4 وهي بترسم على chatCanvas.

الكود: `chat_colors.dart:251`

### 105. شفافية الفاصل رقم خام جوّه ملف التوكنز

**تحسين**: صغير، بس العدد بيفرق.

app_theme.dart:540: colors.border.withValues(alpha: isDark ? 0.45 : 0.40) وOpacities.a45 وa40 موجودين في design_tokens.dart:966-967. ملف التوكنز مش بيتبع قاعدة التوكنز، والwhitelist هو اللي بيسمح بكده.

الكود: `app_theme.dart:540` · `design_tokens.dart:966`

### 106. حد الفوكس بحسبة بدل التوكن

**تحسين**: صغير، بس العدد بيفرق.

app_theme.dart:572: width: sizes.borderWidth \* 2 وSizes.focusBorderWidth = 2 موجود (design_tokens.dart:899) ومستخدم ١٤ مرة في مكان تاني.

الكود: `app_theme.dart:572` · `design_tokens.dart:899`

### 107. surfaceTintColor مكتوب 0x00000000 مرتين

**تحسين**: صغير، بس العدد بيفرق.

app_theme.dart:449 و457. الكود المسموح بيه هو Colors.transparent.

الكود: `app_theme.dart:449` · `app_theme.dart:457`

### 108. باليت كاملة مش مستخدمة بتتشحن في الباندل

**تحسين**: صغير، بس العدد بيفرق.

chat_colors.dart:122-172: lightMineral كاملة بظلالها وألوان مرسليها. كود ميت هيتلخبط معاه أي حد يدوّر على المصدر الصح.

الكود: `chat_colors.dart:122`

### 109. تطبيقين لتكبير الخط، واحد ميت وبدون سقف

**واضح**: المستخدم بيشوفه غلط.

design/app_text_scale.dart:19-22 بيحدد النسبة بين 0.85 و2.0. وfeatures/settings/chat_text_scale.dart:31 TextScaler تاني بدون أي حد ومش مستخدم. أي حد يوصّله هيبقى الشات بيتكبّر مرتين (نظام × عامل التطبيق) بدون سقف.

الكود: `app_text_scale.dart:19` · `chat_text_scale.dart:31`

### 110. طبقة theme-extension مالهاش أثر، وبتقسّم مسار الوصول

**تحسين**: صغير، بس العدد بيفرق.

app_design.dart:210-241 بيدي الاتنين preset نفس AppSpacing.base وAppRadii.base وAppSizes.base وAppTypography.standard()، فـcontext.spacing.md وSpace.u12 مش قادرين يختلفوا. بس هما اسمين لقيمة واحدة: عيلة Space مستخدمة ٢٣٦ مرة مقابل ٧٠ لـcontext.spacing، وعيلة Radii ١١٠ مقابل ٣٤، وعيلة Sizes ٤٠٥ مقابل ٤٩. أي تغيير مستقبلي لكل preset هيمشي على ٧٠ من ٣٠٦ موضع.

الكود: `app_design.dart:210`

## 3) استجابة اللمس والهزاز والصوت

قراءة كل معالج ضغطة في التطبيق (٤٥٩ موضع onTap / onPressed / onLongPress بمحيطهم)، وكل نداء HapticFeedback (٨ نداءات)، وكل Duration، وكل AnimationController، وملفات الصوت، وقنوات إشعار أندرويد. التطبيق ماشي على جهاز، فالتوقيتات مقروءة من المصدر مش مقيسة.

**45 بند: 7 حاسم · 16 واضح · 18 متوسط · 4 تحسين**

### 111. الثيم مش بيحدد splashFactory ولا أي لون ضغطة

**واضح**: المستخدم بيشوفه غلط.

app_theme.dart:403 (return ThemeData) من غير splashFactory ولا splashColor ولا highlightColor ولا ButtonStyle.overlayColor. فأي كنترول Material خام بياخد الـripple الافتراضي بتوقيته الافتراضي (InkRipple بيمتد حوالي ١٠٠٠ مللي)، والـPressable بيكبر في ١٠٠ مللي. لغتين للضغط على نفس الشاشة، واحدة أبطأ من التانية عشر مرات.

الكود: `app_theme.dart:403` · `pressable.dart:131`

### 112. ٧ مواضع Pressable بس لكل ~٤٥٩ هدف لمس

**واضح**: المستخدم بيشوفه غلط.

سبعة مواضع بس: زرار المكتبة، وصف الإعدادات، وزرار الإرسال، وزراير المكالمة، والـFAB، وشيت نسيت كلمة السر، وكارت التنبيه. الباقي كله ripple أو ولا حاجة.

الكود: `app_button.dart:145` · `settings_widgets.dart:85` · `chat_composer_bar.dart:300` · `call_screen.dart:938` · `chat_list_screen.dart:2110` · `forgot_password_sheet.dart:482` · `notice_card.dart:172`

### 113. زرار "نشر" الحالة: ٤٠dp وشكله معطّل وبدون أي فيدباك

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

status_composer_screen.dart:681-698: GestureDetector عريان بـonTap: _canPublish ? _publish : null. مفيش ripple ولا scale ولا overlay ولا هزاز. والمقاس ٧٢×٤٠ مع shrinkWrap جوّه صندوق ٤٨ (776-793)، فالإجراء الأساسي في الشاشة أقصر من ٤٨ بـ٨dp. وشكله ذهبي باهت زي الزرار المعطّل، فمش بيّن إنه الأساسي. والضغط وهو مش جاهز مش بيقول حاجة خالص.

الكود: `status_composer_screen.dart:681` · `status_composer_screen.dart:776`
الصور: `31-status-composer.png`

### 114. زرار إرسال رد الحالة بدون فيدباك

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

status_viewer_screen.dart:1557-1558: GestureDetector حوالين صندوق ٤٨. مفيش فيدباك ولا هزاز، وأثناء sending بيتبدّل لسبينر بدون انتقال.

الكود: `status_viewer_screen.dart:1557`

### 115. الريأكشنز السريعة في شريط رد الحالة بدون فيدباك

**واضح**: المستخدم بيشوفه غلط.

status_viewer_screen.dart:1482-1483: ست إيموجي GestureDetector بدون أي استجابة للضغط.

الكود: `status_viewer_screen.dart:1482`

### 116. زرار تشغيل فيديو الحالة: بدون فيدباك وبيستنى المشغل

**واضح**: المستخدم بيشوفه غلط.

status_image.dart:396-401: دايرة ٧٢ بـGestureDetector بدون فيدباك، وبـawait لـsetVolume(1) وplay() قبل setState(() => _needsTap = false). الزرار بيفضل زي ما هو لحد ما المشغل يشتغل فعلاً، وده على الويب ممكن ياخد ثانية أو أكتر.

الكود: `status_image.dart:396`

### 117. حلقات الحالة في التري بدون حالة ضغط

**واضح**: المستخدم بيشوفه غلط.

status_tray.dart:510-512 و526-527 و553-554 و673-675: فتح الحالة وإضافة حالة وفتح المشاهدين والضغط المطول، كلهم GestureDetector عريان. دي أكتر حاجة بتتدوس في هيدر قايمة المحادثات.

الكود: `status_tray.dart:510` · `status_tray.dart:526` · `status_tray.dart:553` · `status_tray.dart:673`

### 118. ضغطات الأفاتار في البروفايل بدون فيدباك

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

profile_screen.dart:714-715 و743-744: فتح خيارات الصورة الشخصية، الاتنين GestureDetector.

الكود: `profile_screen.dart:714` · `profile_screen.dart:743`

### 119. الفيديو وموجة الصوت بدون فيدباك

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

video_bubble.dart:522-524 (ضغط على الفقاعة للتشغيل) و637-638 (تبديل)، وvoice_waveform.dart:152 للسحب. مفيش فيدباك في التلاتة.

الكود: `video_bubble.dart:522` · `video_bubble.dart:637` · `voice_waveform.dart:152`

### 120. الرسالة الصوتية: سرعة التشغيل و play/pause بدون فيدباك

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_voice_bubble.dart:238-239 (تبديل السرعة) و476-477 (تشغيل/إيقاف). مفيش فيدباك ولا هزاز.

الكود: `chat_voice_bubble.dart:238` · `chat_voice_bubble.dart:476`

### 121. تايل الملصق: تلوين بدون scale وبدون هزاز

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

sticker_picker_sheet.dart:530-531: InkWell بـoverlayColor: pressedOverlay بدون Pressable، فالملصقات بتاخد تلوين بدون تصغير، وكل زرار تاني في التطبيق بيصغّر. ومفيش هزاز كمان.

الكود: `sticker_picker_sheet.dart:530`

### 122. الضغط المطول على تاب الحزمة بدون فيدباك وبدون هزاز

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

sticker_picker_sheet.dart:464-467: GestureDetector بدون فيدباك ولا هزاز، وهو الطريق الوحيد لحذف حزمة.

الكود: `sticker_picker_sheet.dart:464`

### 123. الفقاعة نفسها مش بتتفاعل تحت الإصبع

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:5419-5451: الضغط المطول والضغط على الفقاعة GestureDetector. مفيش أي حالة مضغوطة طول ما الإصبع على الشاشة، الفيدباك الوحيد هو الهزاز في 3297 وبعدها المنيو. فقاعة واتساب بتتفاعل تحت الإصبع.

الكود: `chat_screen.dart:5419` · `chat_screen.dart:3297`

### 124. إيموجي الريأكشن في منيو الرسالة: ripple بس

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:3191-3195: ست InkWell. تلوين بدون scale وبدون هزاز. ده أكتر فعل بيتعمل على الرسالة.

الكود: `chat_screen.dart:3191`

### 125. زرار المحادثة الجديدة مش بيصغّر

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_list_screen.dart:2110-2119: بيمرر scale: 1 لـPressable، فبياخد تلوين بس ومش بيصغّر أبداً. وكل زرار تاني 0.97. والكومنت في pressable.dart:8-10 بيحفظ scale: 1 لصفوف القوايم، والـFAB مش صف.

الكود: `chat_list_screen.dart:2110` · `pressable.dart:8`

### 126. صفوف الإعدادات كلها ripple بس

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

settings_kit.dart:117-118 (SettingsKitTile) و218-219 (SettingsKitSwitch) و316-317 (SettingsKitRadio). الإعدادات أطول قايمة أهداف لمس في التطبيق ومفيش ولا واحد بيصغّر.

الكود: `settings_kit.dart:117` · `settings_kit.dart:218` · `settings_kit.dart:316`

### 127. أزرار الهيدر ripple بس

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

app_header.dart:428-429 (_HeaderButton): رجوع، مكالمة، بحث، المزيد. وapp_card.dart:107-108 ripple بس، بينما notice_card.dart:172 بيستخدم Pressable(scale: 1) لنفس الدور البصري.

الكود: `app_header.dart:428` · `app_card.dart:107` · `notice_card.dart:172`

### 128. كيبورد الـPIN ripple بس

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

lock_screen.dart:371-375: مفاتيح الـPIN InkWell بـoverlayColor بدون scale. تسع مفاتيح، وأكتر ضغطة بتتكرر في التطبيق، وبتختلف عن زرار الإرسال اللي على بعد تلات شاشات.

الكود: `lock_screen.dart:371`

### 129. خمس أهداف لمس بـGestureDetector عريان

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

خمسة: إعادة محاولة صورة باظت، وفتح صورة من المعرض، واختيار خلفية، وأي أفاتار قابل للضغط، وشاتر الكاميرا على الويب. مفيش فيدباك في ولا واحد.

الكود: `cached_media_image.dart:353` · `media_gallery_screen.dart:299` · `chat_wallpaper_sheet.dart:111` · `user_avatar.dart:275` · `camera_capture_web.dart:421`

### 130. الـPressable بيسيب التلوين لو الإصبع خرج من الودجت

**تحسين**: صغير، بس العدد بيفرق.

pressable.dart:131-134: الـListener مش بيعالج onPointerMove، فلو الإصبع داس وسحب بره والـscroll خد الحدث، التلوين بيفضل لحد ما الإصبع يتشال.

الكود: `pressable.dart:131`

### 131. كومنت بيقول 0.97 في fast والكود بيعملها في pressIn

**تحسين**: صغير، بس العدد بيفرق.

settings_widgets.dart:76-77: الكومنت بيقول «0.97 في fast» وPressable بيستخدم pressIn (١٠٠ مللي) للتصغير. التوثيق بس.

الكود: `settings_widgets.dart:76`

### 132. PressHaptic.selection مش مستخدم في الإنتاج، و impact أضعف من اللي الكومنت بيقوله

**تحسين**: صغير، بس العدد بيفرق.

الباراميتر haptic: متمرر مرة واحدة في التطبيق كلها، chat_composer_bar.dart:301 بـPressHaptic.impact، وهو بيترجم لـmediumImpact (pressable.dart:95) مش heavyImpact اللي الكومنت في 75-76 بيوحي بيه.

الكود: `chat_composer_bar.dart:301` · `pressable.dart:95` · `pressable.dart:75`

### 133. مفيش هزاز على أي تأكيد تدمير

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

كل حذف ومسح ومغادرة وحجب وخروج: chat_screen.dart:1711 (_clearChat) و3160 (_commitDelete)، وchat_list_screen.dart (_showChatActions)، وdelete_account_screen.dart، وstatus_delete_dialog.dart، وprivacy_settings_screen.dart. كلهم TextButton عادي. اللحظة الوحيدة اللي المستخدم بيتمنى فيها رجّة مفيش فيها رجّة.

الكود: `chat_screen.dart:1711` · `chat_screen.dart:3160` · `delete_account_screen.dart:1` · `status_delete_dialog.dart:1`

### 134. مفيش هزاز على الرد على مكالمة أو رفضها أو إنهائها

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

call_screen.dart:938-940 (_CircleButton) بيبني Pressable(scale: 0.92) ومش بيمرر haptic:، فقبول ورفض وإنهاء وكتم ومكبّر الصوت كلهم ساكتين. دي الخمسة اللي الهزاز فيهم متوقع أكتر من أي مكان.

الكود: `call_screen.dart:938`

### 135. مفيش هزاز عند اختيار ملصق

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

sticker_picker_sheet.dart:238 (_pick) و250 (_toggleFavorite) مفيش فيهم هزاز، والتايل في 530 مش بيمرر حاجة.

الكود: `sticker_picker_sheet.dart:238` · `sticker_picker_sheet.dart:250`

### 136. الضغط المطول له هزاز على الرسايل بس

**واضح**: المستخدم بيشوفه غلط.

موجود على الرسالة بس. ناقص على صف المحادثة وحلقة الحالة وتاب الحزمة، والتلاتة فيهم أفعال مهمة ورا الضغط المطول.

الكود: `chat_screen.dart:3297` · `chat_list_screen.dart:1878` · `status_tray.dart:675` · `sticker_picker_sheet.dart:465`

### 137. الإرسال مغطى من زرار واحد بس

**واضح**: المستخدم بيشوفه غلط.

chat_composer_bar.dart:301 بيدي PressHaptic.impact على زرار الإرسال/المايك، وأي إرسال من مكان تاني ساكت: المشاركة في chat_screen.dart، و4813 (_sendSticker)، و5744 (_sendVoice)، و4140 (_sendPickedImage)، ورد الحالة في status_viewer_screen.dart:1558.

الكود: `chat_composer_bar.dart:301` · `chat_screen.dart:4813` · `chat_screen.dart:5744` · `chat_screen.dart:4140` · `status_viewer_screen.dart:1558`

### 138. مفيش هزاز على تبديلات المستخدم مش شايفها

**واضح**: المستخدم بيشوفه غلط.

status_tray.dart:230 (_toggleMute) بيغيّر الكتم بدون هزاز، وكتم المكالمة (call_screen.dart:819) بيغيّر لون الزرار بدون هزاز، وده بالظبط الحالة اللي الهزاز فيها بيفرق.

الكود: `status_tray.dart:230` · `call_screen.dart:819`

### 139. سلم شدة الهزاز مقلوب

**واضح**: المستخدم بيشوفه غلط.

الرقم الغلط في الـPIN بياخد mediumImpact (lock_screen.dart:120)، ونغمة الرنين بتاخد heavyImpact (call_ringer.dart:44). أعلى رجّة في التطبيق هي نبضة الرنين، مش الخطأ.

الكود: `lock_screen.dart:120` · `call_ringer.dart:44`

### 140. رنر المكالمة بيهز كل ١.٥ ثانية وبيتجاهل وضع الصامت

**واضح**: المستخدم بيشوفه غلط.

call_ringer.dart:43-45: Timer.periodic(1500ms) بيفجّر heavyImpact في لوب طول الرن، لحد ٢٠ مرة. وبيتجاهل صامت/اهتزاز الجهاز لأن HapticFeedback بيمشي على View.performHapticFeedback اللي مش بيحترم بروفايل الرن. تليفون على صامت هيفضل يهز كل ١.٥ ثانية من التطبيق ده. وkIsWeb بيلغي الاهتزاز تماماً (call_ringer.dart:42)، فنسخة الويب بترن ساكتة لو التاب مكتوم.

الكود: `call_ringer.dart:42` · `call_ringer.dart:43`

### 141. تبديل التحديد المتعدد بدون هزاز

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:5447-5451: التحديد بيتغيّر بدون أي هزاز.

الكود: `chat_screen.dart:5447`

### 142. زرار "القفز لآخر رسالة" بدون هزاز

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:6820-6828: بيمسح عدّاد الرسايل الفايتة بدون هزاز.

الكود: `chat_screen.dart:6820`

### 143. تشغيل وإطفاء تقليل الحركة بدون أي تأكيد

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

appearance_screen.dart:160-161: تغيير المستخدم بيعمله عشان يحس أقل، ومفيش لا هزاز ولا فيدباك.

الكود: `appearance_screen.dart:160`

### 144. مانيفست أندرويد بدون صلاحية VIBRATE

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

android/app/src/main/AndroidManifest.xml مش بيعرّف android.permission.VIBRATE (اتفحص السطور ١-٤٤). HapticFeedback مش محتاجها، بس flutter_local_notifications بـenableVibration: true وflutter_callkit_incoming محتاجينها. ممكن تكون مدمجة من مانيفست بلجن، وده محتاج تأكيد على المانيفست المدموج قبل الشحن، لأن لو ناقصة اهتزاز الإشعارات هيعمل ولا حاجة في صمت.

الكود: `android/app/src/main/AndroidManifest.xml:1`

### 145. مفيش صوت إرسال ولا صوت استلام

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

مفيش أي حاجة بتتسمع لما الرسالة تتبعت (chat_screen.dart:2578، _sendNow) ولا لما توصل على مسار الـrealtime (chat_screen.dart:1037). واتساب بيشغّل whoosh قصير للصادر وpop للوارد، والتطبيق ده مفيش. ونتيجة طبيعية: مفيش توگل «أصوات الرسايل» في الإعدادات، لأن مفيش أصوات رسايل، والإعدادات الصوتية الوحيدة هي تلات توگلات إشعارات في notifications_settings_screen.dart:104-130.

الكود: `chat_screen.dart:2578` · `chat_screen.dart:1037` · `notifications_settings_screen.dart:104`

### 146. مفيش صوت توصيل ولا إنهاء مكالمة

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

call_service.dart:2894-2901 (_applyRinger) بيشغّل الرنر على incoming/outgoing وبيوقفه على أي حاجة تانية، فالانتقال لـactive ساكت والانتقال لـended ساكت.

الكود: `call_service.dart:2894`

### 147. مفيش صوت خطأ ولا هزاز خطأ

**واضح**: المستخدم بيشوفه غلط.

كل فشل في التطبيق SnackBar (_toast): chat_screen.dart:5675 (_voiceProblem) و5895، وcall_screen.dart:126. الأخطاء بصرية بالكامل.

الكود: `chat_screen.dart:5675` · `chat_screen.dart:5895` · `call_screen.dart:126`

### 148. الإشعارات بصوت النظام مش بصوت التطبيق

**واضح**: المستخدم بيشوفه غلط.

notification_service.dart:266-283 بيعمل أربع قنوات بـplaySound: sound وبدون باراميتر sound:، و786-799 نفس الحكاية لكل إشعار. النغمة هي الافتراضية بتاعة التليفون، ومش متعمّلة، ومش هتتغيّر بعد كده غير بـchannel id جديد.

الكود: `notification_service.dart:266` · `notification_service.dart:786`

### 149. مفيش مسار إشعار لـiOS خالص

**واضح**: المستخدم بيشوفه غلط.

notification_service.dart فيه صفر DarwinNotificationDetails، فـnotificationDetails بتشيل إعدادات أندرويد بس. ومفيش مجلد ios/ في الريبو، فهو متسق مع أندرويد وويب بس، وأي بناء iOS مستقبلي هيطلع إشعارات بدون إعداد صوت.

الكود: `notification_service.dart:1`

### 150. نفس نغمة الرن للوارد والصادر

**واضح**: المستخدم بيشوفه غلط.

call_ringer.dart:29 بيحمّل assets/sounds/ring.wav للاتنين، والفرق في الصوت بس (outgoing ? 0.55 : 1.0 في 31). اللي بيتصل بيسمع نغمة رن كاملة بدل ringback، ومفيش فرق مسموع بين «أنا بتصل» و«حد بيتصل بيا».

الكود: `call_ringer.dart:29` · `call_ringer.dart:31`

### 151. النغمة واطية بدرجة مش هتتسمع في جيب

**واضح**: المستخدم بيشوفه غلط.

قياس الملف: ٣.٠٠٠ ثانية، مونو، ١٦ كيلوهرتز، ١٦-بت PCM، الذروة −٩.٢ dBFS والـRMS −١٧.٥ dBFS. على مكبّر الصادر 0.55 الذروة الفعلية حوالي −١٤.٤ dBFS. نغمة رن بتتعمل عادة على −١ لـ−٣ dBFS.

الكود: `assets/sounds/ring.wav`

### 152. النغمة على مسار الميديا مش مسار الرن

**واضح**: المستخدم بيشوفه غلط.

just_audio على أندرويد بيستخدم music audio session افتراضي وcall_ringer.dart مش بيحط AudioContext ولا AudioSession، فالنغمة محكومة بمستوى الميديا ومش بتتسكّت مع بروفايل الرن. تليفون على صامت هيفضل يرن من التطبيق وهو في المقدمة.

الكود: `call_ringer.dart:29`

### 153. أرقام قنوات الإشعار عربية

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

call_kit_service.dart:21-22 و98-99 بيستخدموا «المكالمات» و«مكالمات فائتة» كـchannel ids. قانوني، بس الـids دائمة وهي نفسها أسماء القنوات الظاهرة، والعربي فيها تعب في الترحيل. قناة الرسايل بالعكس messages_channel_v2 (notification_service.dart:44).

الكود: `call_kit_service.dart:21` · `call_kit_service.dart:98` · `notification_service.dart:44`

### 154. احتمال نغمتين في نفس الوقت

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

CallKitService.showIncoming (call_kit_service.dart:72-111) بيعرض واجهة المكالمة النظامية بنغمتها، وCallRinger (call_service.dart:2896) بيشغّل ring.wav على phase == incoming. الاتنين مدفوعين بنفس المكالمة. لو العملية حية وقت وصول الـpush، ممكن الاتنين يرنوا مع بعض. محتاج تجربة والتطبيق في الخلفية.

الكود: `call_kit_service.dart:72` · `call_service.dart:2896`

### 155. صوت اللمس الوحيد الموجود هو صوت النظام

**تحسين**: صغير، بس العدد بيفرق.

Material بيشغّله من Feedback.forTap جوّه InkWell وListTile وIconButton. يعني مش موجود على الويب خالص، وبيختفي لو المستخدم طفّى «أصوات اللمس» في إعدادات النظام، ومش موجود في ٢٥ كنترول GestureDetector في القسم ده، ومش ملف صوت أصلاً.

الكود: `pressable.dart:1`

## 4) الحركة والتوقيت

الحركة هنا أقوى حاجة في التطبيق: كل المدد في AppMotion، واللينت بيفشل البناء على أي Duration خام، والانتقالات ٢٠٠ للدخول و١٢٠ للخروج. اللي تحت ده الاستثناءات والعمل اللي بيوقف الواجهة.

**25 بند: 4 حاسم · 8 واضح · 7 متوسط · 6 تحسين**

### 156. تقليل الحركة مش موصول بإعدادات النظام

**واضح**: المستخدم بيشوفه غلط.

AppMotion.disabled بيوصلها سويتش جوّه التطبيق بس (appearance_screen.dart:156-162)، محفوظ على الجهاز. وMediaQuery.disableAnimations مقروء في مكان واحد في التطبيق كله: stagger_in.dart:78-81. اللي بيفعّل «إزالة الحركة» في إعدادات أندرويد لسه بياخد كل انتقال صفحة وكل شيت وكل تصغير زرار وكل نبضة، إلا لو دوّر على سويتش التطبيق كمان.

الكود: `appearance_screen.dart:156` · `stagger_in.dart:78`

### 157. زوم الصورة في العارض مش بيحترم تقليل الحركة

**واضح**: المستخدم بيشوفه غلط.

media_viewer.dart:98-101: _zoomAnim بـduration: AppMotion.base.normal، نسخة توكن ثابتة مش context.motion، وlate final فمش بتتحدّث أبداً. الزوم بالضغط المزدوج بيفضل ٢٠٠ مللي وتقليل الحركة شغال. والكيرف في 113 بيقرا context.motion، فنفس الأنيميشن بتحترم الإعداد نصها.

الكود: `media_viewer.dart:98` · `media_viewer.dart:113`

### 158. تابات المعرض ٣٠٠ مللي، وده أطول تفاعل في التطبيق

**واضح**: المستخدم بيشوفه غلط.

media_gallery_screen.dart:60-61: TabController(length: 4) بدون animationDuration، فبياخد الافتراضي ٣٠٠ مللي، ومفيش مسار لتقليل الحركة. ونفس الحكاية للمؤشر.

الكود: `media_gallery_screen.dart:60`

### 159. الحوارات بتقفل في ٢٠٠ مللي والباقي في ١٢٠

**واضح**: المستخدم بيشوفه غلط.

app_motion.dart:363-372: showAppDialog بيحط transitionDuration: motion.normal (٢٠٠) وبدون reverse duration، فالحوارات بتقفل في ٢٠٠ بينما الصفحات والشيتات بتقفل في ١٢٠. منيو الرسالة (chat_screen.dart:3315-3320) وكل حوار تأكيد بيقفل أبطأ من أي حاجة تانية.

الكود: `app_motion.dart:363` · `chat_screen.dart:3315`

### 160. دخول الفقاعة الجديدة بيتجاهل إعداد النظام

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

bubble_enter.dart:43-46: AnimationController(duration: activeMotion.normal) بدون أي فحص MediaQuery، عكس StaggerIn. فقاعات الرسايل الجديدة بتتحرك ٢٠٠ مللي مهما كان الإعداد.

الكود: `bubble_enter.dart:43`

### 161. أربع ودجتز بتقرا activeMotion مرة واحدة ومش بتتحدّث

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

collapse_away.dart:24-27، collapsible_bar.dart:26-30، pulse_dot.dart:21-24، swipe_to_reply.dart:59-62: كلهم بيقروا activeMotion في field initializer. لو المستخدم قلّب سويتش تقليل الحركة وشاشة فيها واحد منهم حية، بيفضل على المدد القديمة لحد ما الودجت تتبني من الأول. وpulse_dot.dart:31 و51 بيعيدوا قراءة motionLocked في build، فالتناقض جوّه نفس الملف.

الكود: `collapse_away.dart:24` · `collapsible_bar.dart:26` · `pulse_dot.dart:21` · `swipe_to_reply.dart:59`

### 162. حركات فوق ٣٠٠ مللي على تفاعل عادي

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

slow = ٣٢٠ مللي مستخدمة في انتقال لون حلقة الحالة (user_avatar.dart:263-266، بتشتغل كل ما حالة تتعلّم كمشاهدة) وفي تغيير خلفية كاتب الحالة (status_composer_screen.dart:523-525). وكمان themeAnimationDuration: slow (app.dart:80)، فتغيير الثيم بيتحرك ٣٢٠ مللي. skeleton ١٢٠٠ وcallPulse ١٦٠٠ لوبات وده عادي.

الكود: `user_avatar.dart:263` · `status_composer_screen.dart:523` · `app.dart:80`

### 163. Hero على أفاتار المحادثة بدون أي تحكم

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_list_screen.dart:1901-1916: بدون مدة ولا مسار لتقليل الحركة، بياخد ٢٠٠ مللي من انتقال المسار.

الكود: `chat_list_screen.dart:1901`

### 164. بادج غير المقروء بيعيد أنيميشن مع كل رسالة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:1951-1957: TweenAnimationBuilder مفتاحه العدد، فكل تغيير في العدد بيعيد تشغيل scale من 0.6 في ١٢٠ مللي. في جروب مشغول البادج بيعيد الحركة مع كل رسالة.

الكود: `chat_screen.dart:1951`

### 165. أيقونة المايك/الإرسال بترجّع مع كل حرف

**تحسين**: صغير، بس العدد بيفرق.

chat_composer_bar.dart:324-335: AnimatedSwitcher(duration: motion.fast) بـscale من 0.70، وبيشتغل على أول حرف وعلى كل تفريغ، فالأيقونة بترجّع كل ما الحقل يعدي بين فاضي ومش فاضي. وreverseDuration مش محدد، فالأيقونة الخارجة كمان بتاخد ١٢٠.

الكود: `chat_composer_bar.dart:324`

### 166. نصفي الضغطة بيوصلوا ٢٠ مللي ورا بعض

**تحسين**: صغير، بس العدد بيفرق.

pressable.dart:108 بيحرّك التلوين في motion.fast (١٢٠) و138 بيحرّك التصغير في motion.pressIn (١٠٠). نصفي ضغطة واحدة بيقعوا ٢٠ مللي متباعدين.

الكود: `pressable.dart:108` · `pressable.dart:138`

### 167. التوست بسِتّ أعمار

**واضح**: المستخدم بيشوفه غلط.

الافتراضي ٤ ثواني (و٣٢ نداء SnackBar في البروفايل لوحده من غير مدة)، وchat_snack ست ثواني بـmargin وزرار، وsettings_screen وupdate_banner تلات ثواني، وشاشة عرض الحالة بتستخدم ٢ و٢.٥ و٣ و٤ ثواني و٥ دقايق. نفس التوست، ست أعمار.

الكود: `profile_screen.dart:111` · `chat_snack.dart:64` · `settings_screen.dart:151` · `status_viewer_screen.dart:480`

### 168. فتح القفل بالـPIN بيحسب ٣٠ ألف دورة على الـUI thread

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

app_lock_service.dart:444-469 مع :46 (_iterations = 30000)، بينادى من verifyPin (:329-342)، اللي بينادى من unlockWithPin (:310) بشكل متزامن، ومستنى في lock_screen.dart:104 جوّه _submitPin. ٣٠٠٠٠ دورة PBKDF2 بـHMAC-SHA256 على الـisolate الرئيسي في اللحظة اللي المستخدم بيدوس فيها "دخول". الـsetState(_checking = true) اللي فوقه (100-103) مش قادر يرسم لحد ما الهاش يرجع، فالفيدباك بتاع الضغطة نفسه مستني الكريبتو. من الخوارزمية وعدد الدورات ده تقديري حوالي ٦٠-١٥٠ مللي على أندرويد متوسط في AOT وكذا مية مللي على الويب، ومش مقيس على جهاز. محتاج compute() أو Isolate.run، وcontact_match_service.dart:147 بيعمل كده أصلاً لهاش جهات الاتصال. ونفس النداء في enableWithPin (:242)، فتحديد الـPIN بيعمل نفس التوقف.

الكود: `app_lock_service.dart:444` · `app_lock_service.dart:46` · `app_lock_service.dart:329` · `lock_screen.dart:104` · `contact_match_service.dart:147`

### 169. زرار المايك بيفضل ساكت لحد ما getUserMedia يرد

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_screen.dart:5648-5681: الضغط بستنى حوار الإذن (:5650) وبعدها بستنى VoiceService.instance.startDetailed() (:5667) قبل setState(() => _recording = true) في 5678. لحد ما getUserMedia يرد مفيش شريط تسجيل ولا مؤقت ولا أي تغيير، والزرار لسه مايك. على مايك بارد أو متصفح بطيء ده من ٣٠٠ مللي لـ٢ ثانية من زرار شكله عمل ولا حاجة، والضغطة التانية بتدخل نفس المسار. بيدي على الأقل هزاز impact عند اللمس.

الكود: `chat_screen.dart:5648` · `chat_screen.dart:5667` · `chat_screen.dart:5678`

### 170. الريأكشن بيستنى جولتين شبكة قبل أي تغيير

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_screen.dart:1667-1675 (_react): الضغط بستنى toggle على السيرفر وبعدها بستنى _loadReactions() كامل، وبعد كده بس بيغيّر حاجة على الشاشة. جولتين ورا بعض بدون تحديث تفاؤلي وبدون سبينر، وصف الريأكشن نفسه بدون هزاز، فالمستخدم مش قادر يفرّق بينه وبين زرار ميّت طول المدة.

الكود: `chat_screen.dart:1667`

### 171. زرار "قبول" المكالمة بيستنى الشبكة قبل ما الشاشة تتغيّر

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

call_service.dart:1157-1166 (acceptIncoming): await _repo.updateStatus(...) في 1163 بيشتغل قبل _setState(phase: connecting) في 1164. لما بتدوس "قبول" النغمة بتقف بس الشاشة بتفضل على واجهة الوارد بـaccept و decline ظاهرين لحد ما الشبكة ترد. مع غياب الهزاز، أهم زرار في التطبيق هو أقلهم استجابة.

الكود: `call_service.dart:1157` · `call_service.dart:1163`

### 172. سويتشات الخصوصية بتستنى السيرفر قبل ما تتحرك

**واضح**: المستخدم بيشوفه غلط.

privacy_settings_screen.dart:78-95 مع :228-235: كل سويتش بستنى savePrivacySettings قبل ما يعيّن _privacy = next، وأثناء الحفظ السويتش معطّل (onChanged: _saving ? null). فالسويتش مش بيتحرك، بيبقى رمادي، وبينط للمكان الجديد لما السيرفر يرد. قارن بـnotifications_settings_screen.dart:104-130 اللي بيحدّث ValueNotifier محلي فوراً. شاشتين إعدادات، سلوكين.

الكود: `privacy_settings_screen.dart:78` · `privacy_settings_screen.dart:228` · `notifications_settings_screen.dart:104`

### 173. كتم الحالة بستنى السيرفر

**واضح**: المستخدم بيشوفه غلط.

status_tray.dart:230-233: _toggleMute بستنى setAuthorMuted قبل ما يحدّث _muted، فحالة الكتم مش بتتغيّر على الشاشة غير لما السيرفر يأكد.

الكود: `status_tray.dart:230`

### 174. النجمة والتثبيت بيستنوا السيرفر وإعادة الجلب

**واضح**: المستخدم بيشوفه غلط.

chat_screen.dart:1687-1703 (_toggleStar) و2049-2065 (_togglePin): الاتنين بستنوا السيرفر وإعادة جلب قبل ما يلمسوا الحالة المحلية. المنيو بيقفل الأول، فالمستخدم بيشوف منيو اختفى وبعدها، بعدين، توست. وحالة النجمة أو التثبيت اللي بيرجع لها قديمة لحد ما الجلب يوصل.

الكود: `chat_screen.dart:1687` · `chat_screen.dart:2049`

### 175. نسخ للحافظة بـawait قبل التوست

**تحسين**: صغير، بس العدد بيفرق.

chat_screen.dart:3469-3473 وprofile_screen.dart:407-414: معالجين async بستنوا Clipboard.setData قبل ما يعرضوا «اتنسخ» (وفي البروفايل قبل ما يقفل الحوار). قصير، بس هما الوحيدين في التطبيق اللي متعرّفين async عشان نداء حافظة.

الكود: `chat_screen.dart:3469` · `profile_screen.dart:407`

### 176. اختيار من شيت بيعمل كتابة شبكة بدون أي مؤشر

**تحسين**: صغير، بس العدد بيفرق.

settings_widgets.dart:783-786: onTap: () async { pop(); await onPicked(option); }. القفل بيحصل الأول فالشيت بيختفي، والكتابة بتحصل بدون مؤشر في أي مكان، ولو فشلت المستخدم سايب الشيت خلاص ومش شايف حاجة.

الكود: `settings_widgets.dart:783`

### 177. هاش صورة الخلفية بيتحسب على الـUI thread

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_wallpaper_store.dart:123-137: sha256.convert(bytes) في 127 بيهاش الصورة كلها متزامن على الـisolate الرئيسي بعد readAsBytes(). لخلفية بميجابايتات ده frame drop باين بعد ما المنتقي يقفل. جوه _pickImage (chat_wallpaper_sheet.dart:57) اللي بيعرض حالة شغل، فالشيت مش متجمّد في نص التفاعل، بس التقطيع حقيقي.

الكود: `chat_wallpaper_store.dart:127` · `chat_wallpaper_sheet.dart:57`

### 178. ضغط الصورة على الويب بيقفل التاب كله

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

image_compress_web.dart:93-102 وvideo_probe_web.dart:89-94: canvas.toDataURL() وbase64Decode() للصورة المشفّرة كلها بيتنفذوا متزامن على الـisolate الرئيسي. لصورة تليفون ١٢ ميجابكسل ده حجب لمئات المللي ثانية أثناء «إرسال ميديا»، وعلى الويب بيجمّد التاب كله مش الودجت بس. convertToBlob (async) مش مستخدم عن قصد حسب الكومنت في 91-92، فهو مقايضة معروفة مش سهو.

الكود: `image_compress_web.dart:93` · `video_probe_web.dart:89`

### 179. تأخير ٨٠٠ مللي بيحتفظ بمعالج الضغطة مفتوح

**تحسين**: صغير، بس العدد بيفرق.

chat_screen.dart:5907: await Future.delayed(800ms) جوّه مسار تشغيل الصوت. مقصود (الكومنت بيشرح تأخير الـsigned URL على 4G) ومش بيوقف الواجهة، بس حالة «بيشتغل» بتتمسك بمؤقت مش بالمشغل.

الكود: `chat_screen.dart:5907`

### 180. DESIGN-HANDOFF.md ناقص سبع صفوف من جدول الحركة

**تحسين**: صغير، بس العدد بيفرق.

DESIGN-HANDOFF.md:126-135 بيوثّق جدول الحركة بدون pressIn وpulse وcallPulse وstaggerStep وpopCurve وenterCurve وpressedScale. أي حد بيتبع الهاندوف عشان يغيّر توقيت ضغطة هيعدّل الصف الغلط.

الكود: `DESIGN-HANDOFF.md:126`

## 5) العربي وRTL

قراءة كل نص عربي في lib/ على 0da9576 (٢٠٦٦ نص، ١٥٤٧ منهم مختلف)، وكل نص إنجليزي ممكن يوصل لودجت، ومسح لكل واجهة حساسة للاتجاه. أرقام السطور هنا على 0da9576 تحديداً، مش على أي كوميت تاني.

**42 بند: 1 حاسم · 11 واضح · 20 متوسط · 10 تحسين**

### 181. كائن الاستثناء بيتطبع جوّه جملة عربية

**واضح**: المستخدم بيشوفه غلط.

update_sheet.dart:184: _error = "التنزيل مكملش: $error". المستخدم بيقرا «التنزيل مكملش: Instance of DownloadException» أو خطأ HTTP إنجليزي. المطلوب: جملة مفهومة، والخطأ في اللوج.

الكود: `update_sheet.dart:184`

### 182. تلات قيم تقنية في جملة واحدة

**واضح**: المستخدم بيشوفه غلط.

update_downloader.dart:127: «التنزيل وقف بعد $attempt محاولات (نزل $size بايت). جرّب تاني وهيكمّل من نفس المكان. ${lastError ?? ""}». المطلوب: «التنزيل وقف. جرّب تاني وهيكمّل من نفس المكان».

الكود: `update_downloader.dart:127`

### 183. سبب فشل الصوت بيتعرض بالإنجليزي

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:5897: "مش بتشتغل: ${why.substring(0, 90)}" وwhy هي VoiceService.lastPlaybackError، خطأ منصة/ميديا بالإنجليزي. المطلوب: سيب «الرسالة الصوتية مش بتشتغل على الجهاز ده» والسبب في اللوج.

الكود: `chat_screen.dart:5897`

### 184. كود النشر جوّه الرسالة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

status_composer_screen.dart:397: «النشر فشل ($code)، جرّب تاني». المطلوب: «النشر فشل، جرّب تاني».

الكود: `status_composer_screen.dart:397`

### 185. كود حالة HTTP في رسالة الحذف

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

auth_service.dart:169: «السيرفر رفض الحذف (كود $status)». المطلوب: «السيرفر رفض الحذف. جرّب تاني بعد شوية».

الكود: `auth_service.dart:169`

### 186. كود حالة في رسالة رفع الصورة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

avatar_service.dart:200: «الرفع فشل ($status). جرّب تاني».

الكود: `avatar_service.dart:200`

### 187. أكواد HTTP في رسايل تنزيل التحديث

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

update_downloader.dart:203 و207: «السيرفر رفض تنزيل التحديث (${response.statusCode})» و«السيرفر رجّع ${response.statusCode}».

الكود: `update_downloader.dart:203` · `update_downloader.dart:207`

### 188. أرقام بايتات في جملة المستخدم مش قادر يتصرف بيها

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

update_downloader.dart:263: «حجم الملف مش مطابق: نزل $length بايت والمفروض $expectedSize». المطلوب: «الملف نزل ناقص، جرّب تاني».

الكود: `update_downloader.dart:263`

### 189. مسار ساندبوكس كامل في سنيكبار، و«تم الحفظ» في تطبيق عامي

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

supabase_status_repository.dart:372: «تم الحفظ في ${file.path}». مسار كامل مش مفيد للمستخدم، وفصحى في مكان بيقول «اتحفظت». المطلوب: «اتحفظت الصورة في المعرض».

الكود: `supabase_status_repository.dart:372`

### 190. مصطلحات بروتوكول إنجليزي في شاشة عادية

**تحسين**: صغير، بس العدد بيفرق.

call_diagnostics.dart:300-303: «زمن الإشارات (offer→answer)»، «التذبذب (jitter)»، «فقد الباكت». مقبول لشاشة تشخيص، بس الشاشة مفيش فيها أي تحذير إنها تقنية. المطلوب: تتعلّم «تشخيص متقدّم» أو تتعرب.

الكود: `call_diagnostics.dart:300`

### 191. اسم صيغة لاتيني في نص عربي متوسّط

**تحسين**: صغير، بس العدد بيفرق.

chat_screen.dart:4061: «PDF، Word، Excel، نص أو صوت». الأسماء نفسها مفيهاش مشكلة، بس دي الحالة الوحيدة اللي فيها سلسلة LTR طويلة جوّه فقرة عربية متوسّطة. المطلوب: تحيط بـU+2066/U+2069 زي ما التطبيق بيعمل في settings_screen.dart:333.

الكود: `chat_screen.dart:4061` · `settings_screen.dart:333`

### 192. «مفتدرناش» مش كلمة، ولسه موجودة بعد التنظيف

**واضح**: المستخدم بيشوفه غلط.

auth_service.dart:302: «مفتدرناش نفتح صفحة جوجل.» المطلوب: «مقدرناش نفتح صفحة جوجل». ودي أول رسالة في مسار تسجيل الدخول بجوجل.

الكود: `auth_service.dart:302`

### 193. «ملها» بدل «ملهاش»

**واضح**: المستخدم بيشوفه غلط.

chats_settings_screen.dart:140: «الخلفية دي على الجهاز ده، وكل محادثة ملها خلفية خاصة.» المطلوب: «ملهاش».

الكود: `chats_settings_screen.dart:140`

### 194. «اتحفظ ٣، و١ فشلوا»: أرقام بدون معدود

**واضح**: المستخدم بيشوفه غلط.

chat_screen.dart:2006: "اتحفظ ${Ar.number(ids.length)}، و${Ar.number(failed)} فشلوا". المطلوب: «اتحفظ $ok من $total، و$failed فشلوا».

الكود: `chat_screen.dart:2006`

### 195. «اتحوّلت لـ٣ محادثة»: أرقام لاتينية ولام ملزوقة

**واضح**: المستخدم بيشوفه غلط.

chat_screen.dart:3078 و3082: «اتحوّلت لـ$sent محادثة» و«اتحوّلت لـ$sent وفشلت في $failed». أرقام لاتينية بتفوت Ar، و«لـ» ملزوقة في رقم، والتانية بدون مفعول. المطلوب: «اتحوّلت لـ${Ar.number(sent)} محادثات» و«اتحوّلت ${Ar.number(sent)} وفشلت ${Ar.number(failed)}».

الكود: `chat_screen.dart:3078` · `chat_screen.dart:3082`

### 196. «اتضاف ٣ ملصق»: جمع غلط

**واضح**: المستخدم بيشوفه غلط.

sticker_import.dart:261: «اتضاف ${Ar.number(added)} ملصق، واترفض ${Ar.number(rejected)}». الشق التاني بدون اسم، و«٣ ملصق» جمع غلط لـ٣-١٠. المطلوب صيغ: ملصق / ملصقين / ملصقات / ملصق.

الكود: `sticker_import.dart:261`

### 197. «باقي ٥ يوم» في مكانين

**واضح**: المستخدم بيشوفه غلط.

change_username_dialog.dart:199 وaccount_settings_screen.dart:71: «باقي ${Ar.number(daysLeft)} يوم وتقدر تغيّره»، و«باقي ${Ar.number(left.inDays)} يوم». مع ٣-١٠ أيام بتقرا «باقي ٥ يوم». المطلوب صيغ يوم / يومين / أيام / يوم، ومساعد واحد للجملة الاتنين.

الكود: `change_username_dialog.dart:199` · `account_settings_screen.dart:71`

### 198. «حذف ٣ رسالة؟»

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:2016: «حذف ${Ar.number(ids.length)} رسالة؟». المطلوب «حذف ٣ رسائل؟» بقاعدة ١ / ٢ / ٣-١٠ / ١١+.

الكود: `chat_screen.dart:2016`

### 199. «٣ مثبتة» صفة بدون موصوف

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:2278: «${Ar.number(_pinned.length)} مثبتة». المطلوب: «٣ رسايل مثبتة».

الكود: `chat_screen.dart:2278`

### 200. «٣ محدد» صفة بدون موصوف

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:6685: «${Ar.number(_selection.length)} محدد». المطلوب: «٣ رسايل محددة».

الكود: `chat_screen.dart:6685`

### 201. «١١ أعضاء» لجروب فاضي

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_list_screen.dart:1877: «${Ar.number(chat.members.length)} أعضاء». مع ١١+ بتقرا «١١ أعضاء». المطلوب: عضو / عضوان / أعضاء / عضو.

الكود: `chat_list_screen.dart:1877`

### 202. «فاضل ١ محاولات»

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

lock_screen.dart:126: «الرقم غلط. فاضل ${Ar.number(left)} محاولات.» مع محاولة واحدة بتقرا «فاضل ١ محاولات». المطلوب: محاولة واحدة / محاولتين / محاولات.

الكود: `lock_screen.dart:126`

### 203. «٣ محادثة» في شاشة التحويل

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

forward_picker.dart:72: «${Ar.number(_picked.length)} محادثة»، ولازم «محادثات» مع ٣-١٠.

الكود: `forward_picker.dart:72`

### 204. تنفيذ تاني لعمر الحالة، والنسخة الصح موجودة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

status.dart:298-300: «قبل ${Ar.number(diff.inMinutes)} د / قبل … س / قبل … يوم»، بدون معالجة جمع، وهي نسخة تانية من اللي موجود صح في status_tokens.dart:242-248. المطلوب: واحد يتشال والتاني يتشارك.

الكود: `status.dart:298` · `status_tokens.dart:242`

### 205. «الجهاز ده و٢ أجهزة تانية»

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

settings_screen.dart:52-53: «الجهاز ده و$others أجهزة تانية» و«الجهاز ده و$others جهاز تاني». رقم خام، ومع ٢ المفروض «جهازين تانيين».

الكود: `settings_screen.dart:52` · `settings_screen.dart:53`

### 206. المصطلحات بتتبدّل: مايك، شات، اضغط

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

«الميكروفون» ٢٧ مرة و«مايك» لسه في أربع نصوص في شاشة المكالمات وخدمة المكالمة. و«شات» لسه في شاشة التخزين مقابل ٥٠١ «محادثة». و«اضغط» لسه في شيت الملصقات مقابل ٩٥ «دوس»، و«اضغط مطوّل» مش تعبير مصري. المطلوب: ميكروفون، محادثة، ودوس مطوّل عشان تحذف الحزمة.

الكود: `call_diagnostics.dart:263` · `call_screen.dart:399` · `call_service.dart:739` · `data_storage_screen.dart:241` · `sticker_picker_sheet.dart:484`

### 207. قاعدة اسم المستخدم مكتوبة بأربع طرق

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

profile_setup_screen.dart:154 «حروف إنجليزي صغيرة وأرقام و _ (٣ لـ ٢٠ حرف)»، و:160 «٣ لـ ٢٠ حرف: a-z و 0-9 و _ بس»، وsign_in_screen.dart:526 «من ٣ لـ ٢٠ حرف: حروف إنجليزي صغيرة وأرقام و _ بس»، وprivacy_contacts_screen.dart:97 «من ٣ لـ ٢٠ حرف إنجليزي صغير أو أرقام أو _». أربع نصوص لقاعدة واحدة، و«حروف إنجليزي» بتمزج جمع بصفة مفرد. المطلوب: ثابت واحد مشترك.

الكود: `profile_setup_screen.dart:154` · `profile_setup_screen.dart:160` · `sign_in_screen.dart:526` · `privacy_contacts_screen.dart:97`

### 208. سجل اللغة مخلوط: فصحى جوّه فلو عامي، وشرطات طويلة

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

فصحى «تم» و«تعذّر» جوّه فلو بيقول «اتحوّلت» و«اتحفظ»: تلات رسايل في شاشة عرض الحالة، و«تم التحويل» في المحادثة بينما نفس الفعل في مكان تاني «اتحوّلت»، و«تعذّر تحميل الحالات» و«تعذّر فحص التحديث». وكمان شرطات طويلة في نصوص الواجهة («مفيش رسايل لسه»، «ابدأ الكلام»، «معنديش حساب»، «أعمل واحد»). المطلوب: عامية مصرية واحدة، و«مقدرناش»، وشرطة تتشال.

الكود: `status_viewer_screen.dart:426` · `status_viewer_screen.dart:581` · `chat_screen.dart:5558` · `status_tray.dart:168` · `settings_screen.dart:134`
الصور: `04-chatlist-empty.png` · `23-settings-help.png` · `57-group-chat.png`

### 209. موجة الصوت بتشتغل من الشمال لليمين في تطبيق RTL

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

voice_waveform.dart:156 و210-216: السحب بيحوّل details.localPosition.dx / widget.width لنسبة تقدم مباشرة، والرسام بيمشي x = i \* (barWidth + gap) من الحافة الشمال وi < cutoff هو اللون المتشغّل. CustomPaint مش بيتعكس مع Directionality، فالرسالة الصوتية بتتشغّل وتتسحب من الشمال لليمين وكل حاجة حواليها من اليمين للشمال. ده عيب الاتجاه الحقيقي الوحيد الفاضل في الكود. المطلوب: الرسم من size.width لورا مع قلب نسبة اللمس، أو transform معكوس مع قلب اللمس.

الكود: `voice_waveform.dart:156` · `voice_waveform.dart:210`

### 210. حقل أعضاء الجروب LTR بمثال لاتيني

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_list_screen.dart:2585: حقل «أعضاء» بـtextDirection: TextDirection.ltr، وأسماء الأعضاء عربية، فالمؤشر بيبدأ من الشمال والنص بيكبر في الاتجاه الغلط. وفي 2587: helperText: "افصل بينهم بفاصلة: ali, sara"، مثال لاتيني في آخر جملة عربية. المطلوب: شيل textDirection (الحقل إدخال عربي)، و«افصل بينهم بفاصلة، مثال: ali, sara» مع عزل المثال.

الكود: `chat_list_screen.dart:2585` · `chat_list_screen.dart:2587`
الصور: `38-newgroup-dialog.png` · `56-newgroup-filled.png`

### 211. TextAlign.right في أربع مواضع بدل start

**تحسين**: صغير، بس العدد بيفرق.

profile_screen.dart:821، media_preview_screen.dart:219، chat_composer_bar.dart:184، link_preview_card.dart:139. كلهم بيرسموا صح اليوم لأن الاتجاه الجوهر RTL (أو الحقل مفروض LTR)، بس TextAlign.start مستخدم صفر مرة في الكود، فمفيش حاجة بتعيش لو الاتجاه اتغيّر.

الكود: `profile_screen.dart:821` · `media_preview_screen.dart:219` · `chat_composer_bar.dart:184` · `link_preview_card.dart:139`

### 212. اسم مستخدم لاتيني ملزوق في جملة عربية بدون عزل

**تحسين**: صغير، بس العدد بيفرق.

account_settings_screen.dart:82: "اسم المستخدم بقى @$next". التطبيق بيعمل ده صح في مكان تاني بـU+2066/U+2069 (settings_screen.dart:333، update_banner.dart:127، call_diagnostics_screen.dart:70).

الكود: `account_settings_screen.dart:82` · `settings_screen.dart:333`

### 213. سهم الصف بيشاور في اتجاهين في تطبيق RTL

**واضح**: المستخدم بيشوفه غلط.

صفوف الإعدادات بتستخدم chevron_left مع textDirection: ltr، وsettings_kit بيستخدم Transform.flip على chevron_right، وصفوف البروفايل chevron_right خام. في واجهة من اليمين للشمال سهم لليمين بيشاور لورا. شاشتين، اتجاهين، لنفس «روح جوّه».

الكود: `settings_widgets.dart:563` · `settings_kit.dart:181` · `profile_screen.dart:852` · `permissions_screen.dart:369` · `chat_screen.dart:3441`

### 214. swipe_to_reply بيتعامل مع اتجاه السحب الفيزيائي (متغيّروش)

**تحسين**: صغير، بس العدد بيفرق.

swipe_to_reply.dart:143-145: alignment: dx > 0 ? Alignment.centerLeft : Alignment.centerRight، وهو الوحيد في التطبيق. بيعتمد على اتجاه السحب الفيزيائي، وده الصح لكشف بيتبع الإصبع، فده مش عيب. مسجّل هنا عشان ما حدش «يصلّحه» لـAlignmentDirectional في تنضيف بعدين.

الكود: `swipe_to_reply.dart:143`

### 215. طبقة الأرقام العربية بتتفوّت في ١٢ موضع

**واضح**: المستخدم بيشوفه غلط.

test/numerals_test.dart بيفحص النصوص الحرفية بس، فأرقام لاتينية بتتسرّب في ١٢ موضع: عدد أرقام الـPIN، وعدد الأجهزة، و«لـ$sent» في التحويل، وعدد أعضاء الجروب، ونسخة التحديث وحجم الملف، ونسبة تقدم الحالة. المطلوب: كلهم يعدّوا على Ar.number / Ar.digits، والاختبار يتوسّع عشان يمسك "$identifier جوّه نص عربي.

الكود: `lock_screen.dart:309` · `app_lock_settings_screen.dart:297` · `group_info_screen.dart:538` · `update_sheet.dart:429` · `status_viewer_screen.dart:499`

### 216. عداد فيديو الحالة بأرقام لاتينية

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

status_tokens.dart:359-361: statusDurationLabel بيرجّع "$minutes:$seconds" بدون Ar.digits، ففيديو حالة بيبان «1:05» بينما نفس النوع من العدّاد في video_bubble.dart:364 بيمشي على Ar.digits. المطلوب: return Ar.duration(...) اللي موجودة أصلاً.

الكود: `status_tokens.dart:359` · `video_bubble.dart:364`

### 217. «الـ٢٤ ساعة»: لام ملزوقة في رقم

**تحسين**: صغير، بس العدد بيفرق.

status_viewer_screen.dart:370: «هيظهر هنا كل اللي يشاهد حالتك خلال الـ٢٤ ساعة الجاية.» بادئة «الـ» الملزوقة في رقم هي خطر الاتجاه الوحيد اللي الأرقام العربية مش بتحله. المطلوب: «خلال ٢٤ ساعة من نشرها».

الكود: `status_viewer_screen.dart:370`

### 218. اختصارات الوحدات مختلفة بين الشاشات

**تحسين**: صغير، بس العدد بيفرق.

خمس شاشات بخمس عادات: «د / س» في توكنز الحالة، و«دقايق / ساعات / أيام» في الحضور، و«ث» في المعرض، و«مللي ثانية» في تشخيص الإشعارات، و«ث / مللي» في تشخيص المكالمات. المطلوب: مجموعة واحدة أو كلهم مكتوبين بالكامل.

الكود: `status_tokens.dart:242` · `presence_status.dart:56` · `media_gallery_screen.dart:394` · `push_diagnostics.dart:63` · `call_diagnostics.dart:287`

### 219. اسم الاعتمادات برموز مخلوطة

**تحسين**: صغير، بس العدد بيفرق.

settings_screen.dart:546 و565: «❄✪✦الإمبراطور✦✪❄» و«الإمبراطور» جوّه بلوك الاعتمادات. على شاشة ضيقة سلسلة RTL ممكن تنكسر حوالين الرموز. المطلوب: الاسم لوحده، أو معزول بـU+2066/U+2069.

الكود: `settings_screen.dart:546` · `settings_screen.dart:565`

### 220. letterSpacing: 4 على نص عربي بيكسر الوصل

**واضح**: المستخدم بيشوفه غلط.

profile_screen.dart:395 بيطبّق letterSpacing: 4 على texts.titleLarge لكود الدعوة. وchat_text_bubble.dart:62-63 بيوثّق القاعدة العكسية لنفس اللغة: «tracking صفر (أي tracking بيقطع الوصل العربي)». لو الكود فيه حرف عربي الحروف هتنفصل. كامن اليوم لأن أكواد الدعوة لاتينية.

الكود: `profile_screen.dart:395` · `chat_text_bubble.dart:62`

### 221. EdgeInsets.fromLTRB خمسة عشر مرة

**تحسين**: صغير، بس العدد بيفرق.

كلهم متماثلين أفقياً (u12/u12، u16/u16، u8/u8)، فمفيش حاجة بتتكسر في RTL، بس ده افتراض LTR صلب في كود غير كده بيستخدم EdgeInsetsDirectional.

الكود: `chat_text_bubble.dart:310`

### 222. دخول الهيدر مش واعي للاتجاه

**تحسين**: صغير، بس العدد بيفرق.

app_header.dart:510 بيحرّك بـOffset(-Space.u8 \* (1 - t), 0) دايماً، بينما انتقال البحث في نفس الودجت (210-216) بيفرّع على Directionality صح. في RTL العنوان بيزحف من الناحية الغلط.

الكود: `app_header.dart:510` · `app_header.dart:210`

## 6) الإتاحة

أهداف اللمس، وأسماء العناصر، وتكبير الخط. الحد اللي التطبيق بيقوله لنفسه ٤٨dp، والحد اللي بيسمح بيه لتكبير الخط ٢.٠.

**13 بند: 8 حاسم · 3 واضح · 2 متوسط**

### 223. الملصقات مش قابلة للوصول

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

كل الملصقات exposed كـimage بدون دور button وكلها بنفس الاسم «ملصق». مستحيل توصلها بالكيبورد أو قارئ الشاشة، ومفيش طريقة تعرف ملصق من ملصق. مع إن الشيت نفسه مفيش فيه إغلاق (شوف أول القسم الأول)، فالمستخدم ده محبوس في شيت مش قادر يقراه ولا يقفله.

الصور: `25-sticker-sheet.png`

### 224. ٨ أزرار ألوان في كاتب الحالة بدون أي اسم

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

status_composer_screen.dart:990-992: اتناشر مربع لون (٨ ظاهرين في الجولة بمقاس ٣٩٠) كلهم GestureDetector بدون label ولا pressed state، والاستجابة الوحيدة حلقة تحديد ٢٠٠ مللي بعد ما الضغطة تخلص. مش عارف لون إيه ولا أي واحد متحدد.

الكود: `status_composer_screen.dart:990`
الصور: `31-status-composer.png`

### 225. ليبلات مكررة وأزرار بدون اسم في قايمة المحادثات

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

ليبل زرار «محادثة جديدة» مكرر مرتين في شجرة الوصول، وفيه زرار إضافة حالة بدون أي اسم.

الصور: `04-chatlist-empty.png` · `33-chatlist-with-status.png`

### 226. الهيدر بيمنع تكبير الخط وبيقطع الأسماء

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

app_header.dart:186-187 بيقيّد تكبير النص على maxScaleFactor: 1.3 للهيدر كله، والعنوان والعنوان الفرعي في 277-282 و296-303 بـmaxLines: 1 مع ellipsis. عند تكبير ٢.٠ (وapp_text_scale.dart:27 بيدعمه صريح) الهيدر بيرسم على ١.٣ وأسماء المحادثات الطويلة بتتقص. يعني اللي محتاج خط كبير مش هيقرا اسم اللي بيكلمه.

الكود: `app_header.dart:186` · `app_header.dart:277` · `app_text_scale.dart:27`

### 227. صندوق ٣٠٠×١١٠ ثابت حوالين حقل نص

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

account_settings_screen.dart:173-174: SizedBox(width: 300, height: 110) حوالين ArabicCountedField(maxLength: 40)، و227-228 (300, 190) حوالين حقل ٣ سطور. حشو AlertDialog ٤٠dp لكل ناحية، فعلى شاشة ٣٢٠ المتاح ٢٤٠ والصندوق بيتقص، وده اللي بيخلي ارتفاع ١١٠ يفيض. عند ١.٦× الليبل والحقل والمساعدة والعداد العربي مش بيدخلوا في ١١٠dp.

الكود: `account_settings_screen.dart:173` · `account_settings_screen.dart:227`

### 228. صفوف نص بارتفاع ثابت مش قادرة تكبر

**واضح**: المستخدم بيشوفه غلط.

status_viewers_sheet.dart:100 (height 52) و124 (height 22) حوالين نص، chat_composer_bar.dart:387 (height 44) حوالين مؤقت التسجيل وليبل الحد، status_tray.dart:594 و727 (height 1.33) وهو ارتفاع سطر مستخدم كصندوق. كله بيفيض عند تكبير الخط.

الكود: `status_viewers_sheet.dart:100` · `chat_composer_bar.dart:387` · `status_tray.dart:594`

### 229. «اقرأ المزيد» هدفه ١٨dp ومفيش فيه فيدباك

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_text_bubble.dart:154-167: GestureDetector عريان وPadding(top: u2) حوالين Text بـ12sp، الارتفاع حوالي ١٨dp، وبدون أي استجابة للضغط. ونفس الحكاية على ضغط الرابط (196-197) والإشارة (323-325). والرسالة الطويلة بتتقص عند ١٠ سطور (47-49)، فالوصول لباقي النص معتمد على ده.

الكود: `chat_text_bubble.dart:154` · `chat_text_bubble.dart:196` · `chat_text_bubble.dart:323` · `chat_text_bubble.dart:47`

### 230. شريحة الريأكشن ٢٤dp، وهي الطريق الأساسي للتفاعل

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_text_bubble.dart:327-335: BoxConstraints(minHeight: Space.u24) في 329 مع EdgeInsets.symmetric(horizontal: u8, vertical: u1) حوالين ليبل 12sp، جوّه GestureDetector بدون ConstrainedBox. الارتفاع حوالي ٢٤dp، أقل من ٤٨. (البطء والهزاز الناقص في قسم الحركة واللمس.)

الكود: `chat_text_bubble.dart:327`

### 231. إعادة المحاولة ٣٢dp، وهي طريق الاسترجاع الوحيد

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

chat_screen.dart:7187-7191 و7208-7212: minimumSize: const Size(0, 32) مع tapTargetSize: MaterialTapTargetSize.shrinkWrap. دي الوسيلة الوحيدة لاسترجاع رسالة فشلت أو في الطابور.

الكود: `chat_screen.dart:7187` · `chat_screen.dart:7208`

### 232. كنترولات الفيديو ٣٠dp

**حاسم**: بيمنع الاستخدام أو بيضيّع معلومة أساسية.

video_bubble.dart:674 و702: BoxConstraints(minWidth: 30, minHeight: 30) على IconButton.

الكود: `video_bubble.dart:674` · `video_bubble.dart:702`

### 233. كثافة بصرية مضغوطة بتقصّر الصفوف

**واضح**: المستخدم بيشوفه غلط.

settings_widgets.dart:500: VisualDensity(vertical: -2) بيحوّل صف ٦٤ لـ~٤٨، وsticker_picker_sheet.dart:479 و488: VisualDensity.compact. صفوف الإعدادات بتقصّر تحت الحد اللي التطبيق بيقوله لنفسه.

الكود: `settings_widgets.dart:500` · `sticker_picker_sheet.dart:479`

### 234. نجمة المفضلة في شيت الملصقات ~٢٨dp

**واضح**: المستخدم بيشوفه غلط.

sticker_picker_sheet.dart:509-511: GestureDetector بـHitTestBehavior.opaque وEdgeInsets.all(Space.u4)، فالحجم حوالي ٢٨×٢٨، تحت الـ٤٨ اللي التطبيق بيحدده لكل حاجة تانية، وبدون فيدباك.

الكود: `sticker_picker_sheet.dart:509`

### 235. زرار "المزيد" على الفقاعة في الويب ٢٨dp

**متوسط**: تعارض ملحوظ بين شاشتين أو مكانين.

chat_screen.dart:7494-7495: زرار hover على الفقاعة بحجم ٢٨×٢٨ بدون فيدباك. خاص بالويب، بس نفس الحد.

الكود: `chat_screen.dart:7494`

## اللي سليم ومتغيّروش

ده مش شكر، ده جزء من التقرير: الحاجات اللي لو اتلمست في نفس موجة الإصلاح هتكسر حاجة شغالة.

- لينت التصميم شغال فعلاً: ١٧ قاعدة صارمة و٣ قواعد ratchet، وإعادة تنفيذ design_lint_test.dart بالحرف طلعت خضرا. الفجوات اللي فوق كلها في القيم اللي اللينت مش شايفها، مش في اللينت نفسه.
- الباليت الأساسية متظبطة: كل أزواج النص بتعدّي AA ما عدا الأربعة اللي فوق، وأقل نسبة في الباقي ٥.١٢:١. الفشل كله في الطبقة اللي بتعيد اشتقاق الألوان بره الباليت.
- Pressable هو الموديل الصح: بيبدأ من onPointerDown، وتصغير ١٠٠ مللي ورجوع ١٢٠، ونسبة 0.97. الباقي محتاج يتبعه، مش يتصلّح.
- طبقة AppMotion: كل المدد والكيرفات في توكنز، والبناء بيفشل على أي Duration خام بره theme/ و design/. دي أقوى حاجة في الكود.
- مسار الإرسال تفاؤلي صح: الحقل بيتفضى والفقاعة بتتحط قبل أي await.
- الانتقالات ٢٠٠ للدخول و١٢٠ للخروج، والـStaggerIn بيفحص إعداد التطبيق وMediaQuery مع بعض.
- العربي: كل نصوص Material الأساسية متعرّبة، والـlocale وsupportedLocales مضبوطين، وطبقة الأرقام في ملف واحد مع اختبار بيفشل على أي محوّل تاني، وأخطاء السيرفر متعرّبة (حوالي ٣٠ رسالة) مع fallback عربي.
- الجمع صح في الأربع حالات (المفرد، والمثنى، ومن ٣ لـ١٠، و١١ فأكتر) في أربع ملفات: الحضور، وتوكنز الحالة، والإشعارات، والإعدادات. البنود اللي فوق المفروض تتبع نفس الموديل ده.
- RTL: ٢٩ EdgeInsetsDirectional، وصفر EdgeInsets.only بيمين أو شمال، وصفر Positioned بيمين أو شمال، وكل الأيقونات الحساسة للاتجاه بـmatchTextDirection. والويب متعرّف عليه إنه عربي ومن اليمين للشمال، بعنوان ووصف ومانيفست عربي.

## حدود التقرير

- التوقيتات كلها مقروءة من المصدر، مش مقيسة على جهاز. مفيش قياس أداء حقيقي في المستند ده.
- تكلفة هاش الـPIN (٣٠ ألف دورة) تقدير من الخوارزمية وعدد الدورات، مش قياس.
- الكاميرا والميك واختيار الملفات والـpush ماتجربوش في المتصفح السحابي، فمش عيوب. شاشات الخطأ بتاعة التطبيق نفسها اتشافت ومسجّلة في القسم الأول.
- أرقام سطور تدقيق العربي على 0da9576. باقي الأقسام على نفس النسخة عند 883eee1 اللي هي دمج PR #98، والفرق بينهم مش بيغيّر أي بند هنا.
- الجولة اتشغلت على نسخة الويب 0.3.139، بناء 171، بمقاس ٣٩٠ عرض في ٨٤٤ طول، فكل عيب مقاس على شاشة أوسع أو أضيق مش مغطى.
