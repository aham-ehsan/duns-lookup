<div dir="rtl">

# السجل الزمني الكامل

كل عملية تمت في طلب D-U-N-S وحسابي Google Play و Apple، مرتّبة بالتاريخ والوقت، من 2026-10-11 إلى 2026-11-24.

**عن الأوقات:**
- كل الأوقات **بتوقيت الرياض (UTC+3)** إلا إذا كُتب غير ذلك.
- **الوقت الدقيق** (مثل `10:35`) مأخوذ من ساعة الشاشة في الصور، أو وقت البريد، أو اسم الملف.
- **«قبل HH:MM»** يعني أن العملية تمت قبل هذا الوقت، لأنه وقت تسجيلها في الريبو (وقت الـ commit). الوقت الفعلي غير معروف بدقة.
- الخانة الفارغة تعني أن الوقت غير معروف.

| التاريخ | الوقت | النظام | العملية | المرجع |
|---|---|---|---|---|
| 2026-10-11 | | السجل التجاري | تجهيز المستندات: السجل التجاري نسخة 3 (عربي وإنجليزي) وشهادة السجل وإثبات العنوان الوطني، وإعادة تسميتها بالإنجليزي | [01](01-documents-and-legal-entity.md) |
| 2026-10-11 | | D&B | بدء الطلب في بوابة D&B لمطوري Apple بالبريد `khaled@ehsan.org.sa`: بيانات التواصل، و User Group: Developer Program | [02](02-dnb-new-duns.md) |
| 2026-10-11 | | D&B | البحث عن الشركة (D-U-N-S Search): **No Match**، ثم رابط طلب رقم جديد | [02](02-dnb-new-duns.md) |
| 2026-10-12 | | D&B | تعبئة نموذج Create D-U-N-S Number: Corporation، و CEO Chairman، و Date Business Started 05/15/2025، و SIC/NAICS فارغ | [02](02-dnb-new-duns.md) |
| 2026-10-12 | | D&B | تجهيز المرفقات الأربعة وملاحظة الكيان القانوني (Additional Details) | [02](02-dnb-new-duns.md) |
| 2026-10-13 | | D&B | تعديل عدد الموظفين من 56 إلى 7، ثم **إرسال الطلب: الحالة 34923947** | [02](02-dnb-new-duns.md) |
| 2026-10-14 | | D&B | بريد ملخص الحالة (Case Summary) 34923947 | [02](02-dnb-new-duns.md) |
| 2026-10-20 | | D&B | ✅ **صدور رقم D-U-N-S 986473058** باسم MADAR ALTAMKEEN COMPANY، صالح لـ Apple بعد 24 إلى 48 ساعة | [02](02-dnb-new-duns.md) |
| 2026-10-22 | | السجل التجاري | قرار تحديث النطاق والبريد في السجل التجاري قبل فتح حساب Google | [README](../README.md) |
| 2026-10-22 | | Workspace | إنشاء المستخدم `info@tmkeen.com.sa` في Google Workspace (تاريخ الإنشاء في صفحة المستخدم بلوحة المدير) | [00](00-account-reference.md) |
| 2026-11-05 | | DNS (dnet.sa) | آخر تعديل لإعدادات DNS للنطاق `tmkeen.com.sa` حسب الرقم التسلسلي للمنطقة (SOA serial 2026110512) | [00](00-account-reference.md) |
| 2026-11-15 | 10:35 | السجل التجاري | طباعة بيانات السجل التجاري **نسخة 4** من المركز السعودي للأعمال: البريد info@tmkeen.com.sa والموقع tmkeen.com.sa، والجوال بدون تغيير | [01](01-documents-and-legal-entity.md) |
| 2026-11-15 | قبل 10:39 | الريبو | إنشاء الريبو ورفع المستندات والتوثيق الأول على GitHub | [README](../README.md) |
| 2026-11-15 | | D&B | فتح ملف D&B للرقم 986473058 من نموذج التحديث: Legal Status = Corporation، والمنطقة **Ash Sharqiyah** خطأ، والرئيس فارغ | [03](03-dnb-update-duns.md) |
| 2026-11-15 | | DNS | فحص النطاق: `tmkeen.com.sa` بدون سجل A (لا يفتح)، و MX على Google (البريد يعمل) | [00](00-account-reference.md) |
| 2026-11-15 | قبل 10:51 | D&B | **إرسال طلب التحديث: الحالة 35015071** بالبريد `info@tmkeen.com.sa` (المنطقة، والرئيس، والموقع والبريد). تاريخ الرد المتوقع 2026-11-30 | [03](03-dnb-update-duns.md) |
| 2026-11-16 | قبل 11:01 | D&B | فحص الحالة: In Progress، ونوع الطلب Change-Update Company Information: Super 7 | [03](03-dnb-update-duns.md) |
| 2026-11-18 | | D&B | فحص ثانٍ: لا تغيير (In Progress) | [03](03-dnb-update-duns.md) |
| 2026-11-21 | 01:42 | D&B | بريد «**DUNS Number Update Completed** - Case #35015071» من globalcustomerservice@dnb.com: State ما زالت Ash Sharqiyah | [03](03-dnb-update-duns.md) |
| 2026-11-21 | 02:13 | D&B | بريد استبيان الرضا من noreply@feedback.dnb.com (اختياري) | [03](03-dnb-update-duns.md) |
| 2026-11-21 | قبل 09:38 | D&B | تجهيز رد على بريد D&B لتصحيح المنطقة (لم يُسجَّل في الريبو أنه أُرسل) | [03](03-dnb-update-duns.md) |
| 2026-11-21 | قبل 09:44 | D&B | قراءة ملف D&B بدون إرسال: أُضيف الرئيس Bader Saleh Ali Alabdulmunim (Chairman)، والمنطقة ما زالت Ash Sharqiyah | [03](03-dnb-update-duns.md) |
| 2026-11-21 | قبل 10:14 | Google Play | قرار البدء في Google Play قبل تصحيح المنطقة، لأن نموذج العنوان السعودي عند Google بدون منطقة | [05](05-google-play-console.md) |
| 2026-11-22 | قبل 17:35 | Google Play | بدء التسجيل في Play Console بحساب info@، وطلب تفعيل التحقق بخطوتين، ورفض التفعيل برسالة «We couldn't verify it's you» | [04](04-google-workspace-2sv.md) |
| 2026-11-22 | قبل 17:53 | Workspace | لوحة المدير: إيقاف «اختبار التحقق من تسجيل الدخول» 10 دقائق، ثم Authenticator (بعد مشكلة الرمز الخاطئ) و**تفعيل التحقق بخطوتين** | [04](04-google-workspace-2sv.md) |
| 2026-11-22 | قبل 17:53 | Google Play | نوع الحساب: مؤسسة ← شركة أو نشاط تجاري، والواجهة بالإنجليزي (`?hl=en`) | [05](05-google-play-console.md) |
| 2026-11-22 | قبل 17:57 | Google Play | اسم المطوّر `Madar alTamkeen`، وإدخال D-U-N-S 986473058، و Google يجلب بيانات D&B بدون منطقة | [05](05-google-play-console.md) |
| 2026-11-22 | قبل 18:02 | Google Play | ✅ إنشاء ملف الدفع **MADAR ALTAMKEEN COMPANY** (منفصل عن ملف Workspace `tmkeen.com.sa`)، وشاشة Your organization | [05](05-google-play-console.md) |
| 2026-11-22 | قبل 18:02 | الريبو | إضافة مجلد `docs/` بمراجع الخطوات | [README](README.md) |
| 2026-11-22 | قبل 18:23 | Google Play | Public profile (التحقق من info@)، و About you، و Apps، و How Google contacts you (تصحيح جوال ناقص رقماً)، و Terms. التوقف عند دفع 25 دولاراً بانتظار المالية | [05](05-google-play-console.md) |
| 2026-11-22 | قبل 18:27 | Apple | قرار البدء في Apple، وتحديد خالد الفوزان صاحباً للحساب، وجوال الشركة | [06](06-apple-developer.md) |
| 2026-11-22 | | Apple | محاولات إنشاء حساب Apple: «Your account cannot be created at this time»، ورمز الإيميل كُتب في شاشة الجوال بالخطأ، و SMS لم يصل إلى +966560509111 | [06](06-apple-developer.md) |
| 2026-11-23 | | Google Play | إعادة التسجيل: اختيار ملف الدفع MADAR ALTAMKEEN COMPANY، وإعادة إدخال الخانات | [05](05-google-play-console.md) |
| 2026-11-23 | | Google Play | رفض بطاقة Visa مسبقة الدفع بالخطأ `OR_CCR_61` | [05](05-google-play-console.md) |
| 2026-11-23 | ≈ 10:03 | Google Play | ✅ **دفع رسوم التسجيل 25 دولاراً** ببطاقة بنكية. مركز الدفع يعرضها «22 نوفمبر 11:03 م» بتوقيت Google (غالباً توقيت المحيط الهادئ الأمريكي، UTC-8)، وهذا يساوي تقريباً 10:03 صباح 23 نوفمبر بتوقيت الرياض. معرّف المعاملة PDS.9012-5319-2267-63316 | [05](05-google-play-console.md) |
| 2026-11-23 | قبل 10:06 | Google Play | ✅ **إنشاء حساب المؤسسة Madar alTamkeen** (8165465758097733916)، و4 إجراءات تحقق مطلوبة | [05](05-google-play-console.md) |
| 2026-11-23 | | Apple | بريد info@ يظهر أن حساب Apple أُنشئ رغم الخطأ: «تم التحقق من عنوان البريد الإلكتروني لحساب Apple» و «تم تحديث معلومات حساب Apple» | [06](06-apple-developer.md) |
| 2026-11-23 | 10:37 | Google Play | الطباعة من مركز الدفع لا تُظهر لوحة التفاصيل، فصُنع `documents/Google-Play-Registration-Receipt.pdf` من لقطتي الشاشة | [05](05-google-play-console.md) |
| 2026-11-23 | 10:38 | Google Play | إثبات الهوية، خطوة المؤسسة: «هل هذه المعلومات المؤكّدة لا تزال صحيحة؟» ← نعم | [05](05-google-play-console.md) |
| 2026-11-23 | قبل 10:44 | Google Play | رفع السجل التجاري بالإنجليزي كـ «مُقتطف من السجلّ التجاري»: **المؤسسة مُرسلة** | [05](05-google-play-console.md) |
| 2026-11-23 | قبل 11:07 | Apple | أول دخول إلى developer.apple.com: **الموافقة على Apple Developer Agreement** (LYL207)، و I'm not interested للملف الشخصي | [06](06-apple-developer.md) |
| 2026-11-23 | قبل 11:12 | Apple | Enroll today ← Continue enrollment on the web ← بيانات خالد ← **Company / Organization** ← MADAR ALTAMKEEN COMPANY و 986473058: ✅ **Apple طابقت D&B وقبلت الكيان القانوني** (Region: SA) | [06](06-apple-developer.md) |
| 2026-11-23 | 11:40 | Workspace | إنشاء مجموعة `bader@tmkeen.com.sa`: معلومات المجموعة | [06](06-apple-developer.md) |
| 2026-11-23 | 11:42 | Workspace | إعدادات المجموعة (النشر من الخارج، والانضمام بالدعوة، والأعضاء الخارجيون) ← ✅ إنشاء المجموعة، وإضافة info@ عضواً | [06](06-apple-developer.md) |
| 2026-11-23 | قبل 11:48 | Apple | صلاحية التوقيع: «My organization has given me the authority»، والمرجع بدر العبدالمنعم (Chairman of the Board) بإيميل bader@ | [06](06-apple-developer.md) |
| 2026-11-23 | قبل 11:57 | Apple | ✅ **إرسال طلب Apple Developer Program: Enrollment ID W25Z4X84PN** | [06](06-apple-developer.md) |
| 2026-11-23 | قبل 11:57 | Apple | بريد Apple بتأكيد الاستلام، والعنوان فيه بالمنطقة الخاطئة Ash Sharqiyah من D&B | [06](06-apple-developer.md) |
| 2026-11-24 | قبل 11:59 | Apple | مراسلة الدعم (Membership and Account ← Program Enrolment ← Email، الهاتف غير متاح): **Case 103023331470** | [06](06-apple-developer.md) |
| 2026-11-24 | 13:06 | Google Play | تصوير الهوية الوطنية لخالد (الوجهان) لإثبات الهوية | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 16:15 | Apple | اكتشاف أن تاريخ الميلاد في حساب Apple لا يطابق الهوية الوطنية | [06](06-apple-developer.md) |
| 2026-11-24 | قبل 16:18 | Google Play | ✅ التفاصيل الشخصية: `ALFOUZAN, KHALID ABDULLAH A` وعنوان الشركة. «**تم التحقق من MADAR ALTAMKEEN COMPANY**» | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 16:24 | Google Play | ✅ الإقرار بأن الحساب **جهة تجارية**، و «تم حفظ تسجيلك كجهة تجارية» | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 16:30 | Search Console | ✅ إضافة النطاق `tmkeen.com.sa`: «**تم التحقق من الملكية تلقائياً**» عبر موفّر اسم النطاق | [05](05-google-play-console.md) |
| 2026-11-24 | 16:31 | Google Play | ✅ إرسال طلب إثبات الملكية: «**تم إثبات ملكية الموقع الإلكتروني**» | [05](05-google-play-console.md) |
| 2026-11-24 | 16:32 | Google Play | تأكيد أرقام الهواتف من تفاصيل جهة الاتصال (رسالة نصية) | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 17:04 | Google Play | ✅ **حساب Google Play مكتمل**: اللوحة تعرض «إنشاء أول تطبيق لك» | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 17:59 | Google Play | إشعار «**تم إثبات هويتك بنجاح**» (التأكيد النهائي)، وإشعار ترويجي اختياري عن رصيد Google Ads | [05](05-google-play-console.md) |
| 2026-11-24 | قبل 18:22 | الريبو | البطاقة المرجعية `docs/00-account-reference.md` وإضافات جدول المشاكل والحلول | [00](00-account-reference.md) |
| 2026-11-24 | 18:31 | الريبو | إضافة صلاحية `git push` المحلية (`.claude/settings.local.json`، خارج الريبو) والرفع على GitHub | [README](../README.md) |
| 2026-11-24 | قبل 20:11 | Apple | ملاحظة: developer.apple.com يقبل أي جهاز برمز OTP، أما account.apple.com فيحتاج موافقة الـ iPhone الموثوق | [06](06-apple-developer.md) |
| 2026-11-25 | | Apple | محاولة الاتصال: Membership and Account ← Program Enrolment. **الهاتف ما زال غير متاح** («Due to high call volumes»). الصفحة تعرض الحالة المفتوحة Case 103023331470 مع زر **Get more help**. لم تُرسل رسالة جديدة حتى لا تتكرر الحالات | [06](06-apple-developer.md) |
| 2026-11-26 | | Apple | توثيق طريقة تصحيح تاريخ الميلاد في حساب Apple (من الـ iPhone الموثوق). لم يُنفَّذ التصحيح بعد | [06](06-apple-developer.md) |
| 2026-11-28 | | Apple | ⚠️ صفحة developer.apple.com/account تعرض **«Join the Apple Developer Program / Enroll today»** بدل حالة الطلب W25Z4X84PN. زر التسجيل فتح نموذجاً جديداً، وأُوقف **قبل Continue** في شاشة صلاحية التوقيع حتى لا يُرسل طلب مكرر. جارٍ التأكد من الحساب المستخدم ومن بريد Apple | [06](06-apple-developer.md) |
| 2026-11-28 | | Apple | ❌ **السبب:** في صندوق `info@` بريد من Apple Developer بتاريخ **2026-11-23**: **«Your enrollment has been withdrawn»** للطلب W25Z4X84PN. لم ننتبه له يوم وصوله. الطلب انتهى، ولا دفع منتظر. جارٍ قراءة سبب السحب قبل طلب جديد | [06](06-apple-developer.md) |
| 2026-11-28 | | Apple | **سبب السحب: الموقع.** «Your organization's website must be publicly available, functional, and its domain name must be associated with your organization... Please resubmit your enrollment». `tmkeen.com.sa` لم يكن يفتح. الخطوة التالية: تشغيل الموقع بمحتوى حقيقي، ثم طلب جديد | [06](06-apple-developer.md) |
| 2026-11-28 | | الموقع | فحص `https://tmkeen.com.sa`: **يعمل** بشهادة صالحة، وفيه اسم الشركة ومشروع Maslak والتواصل والعنوان ونسخة عربية. ملاحظتان: الاتصال متقطع من شبكة المكتب (نصف المحاولات فشلت)، ولا توجد صفحة سياسة خصوصية | [06](06-apple-developer.md#فحص-الموقع-2026-11-28) |
| 2026-11-28 | بعد 12:55 | Apple | ✅ **إعادة التسجيل وإرساله:** Enrollment ID جديد **M5QLJCC34R**، كـ Company / Organization، بنفس البيانات والموقع `https://tmkeen.com.sa` يعمل. المرجع بدر بنفس جوال الشركة 560509111 (قرار الإبقاء عليه). بانتظار تحقق Apple ثم الدفع | [06](06-apple-developer.md#-أُرسل-الطلب-الجديد-2026-11-28) |
| 2026-11-28 | بعد إرسال الطلب | Apple | **تحديث الحالة 103023331470** برسالة على نفس الحالة (Email): الطلب الأول سُحب بسبب الموقع، والموقع يعمل، والطلب الجديد M5QLJCC34R، مع طلب الإسراع في التحقق. النتيجة «Thanks for contacting us». الرد متوقع من الإثنين 2026-11-30 | [06](06-apple-developer.md#-أُرسل-الطلب-الجديد-2026-11-28) |
| 2026-11-28 | 13:03 | Apple | 📄 بريد **«Review your Apple Developer Program enrollment»** للطلب M5QLJCC34R: «We can't verify your identity and your association with the enrolling entity». المطلوب: هوية بصورة لخالد، وإثبات صفته في الشركة، والسجل التجاري، بالإنجليزي، عبر developer.apple.com/contact/file-upload/ | [06](06-apple-developer.md#-apple-تطلب-مستندات-للطلب-m5qljcc34r-2026-11-28-1303) |
| 2026-11-28 | 13:06 | Apple | تأكيد آلي من Apple Support باستلام رسالة الحالة 103023331470 | [06](06-apple-developer.md) |
| 2026-11-28 | | Apple | فحص هوية خالد الوطنية: **ثنائية اللغة** (الاسم والتواريخ بالإنجليزي)، فلا تحتاج ترجمة. الجواز غير متاح. صور الهوية تبقى محلية ومستثناة من git | [06](06-apple-developer.md) |
| 2026-11-29 | 09:35 | Apple | ✅ **تصحيح تاريخ الميلاد** في حساب Apple ليطابق سطر DOB في الهوية الوطنية، قبل رفع المستندات | [06](06-apple-developer.md) |
| 2026-11-29 | قبل 09:44 | Apple | ✅ **رفع المستندات** للطلب M5QLJCC34R عبر developer.apple.com/contact/file-upload/: الهوية (الوجهان) والسجل الإنجليزي، مع Notes لكل ملف. النتيجة «Your documents are being processed» | [06](06-apple-developer.md#-رُفعت-المستندات-2026-11-29) |
| 2026-11-29 | 09:44 | Apple | بريد **«We received your documents»**: «Thank you for providing the documents we requested. We will review them and follow up with you...». بانتظار المراجعة | [06](06-apple-developer.md#-رُفعت-المستندات-2026-11-29) |
| 2026-11-29 | بعد 09:44 | Apple | رسالة متابعة ثانية على الحالة 103023331470: المستندات رُفعت للطلب M5QLJCC34R، وهل يلزم شيء آخر، ونحن جاهزون للدفع. النتيجة «Thanks for contacting us»، ووصل بريد تأكيد آلي من Apple Developer Program Support بنفس رقم الحالة. الهاتف غير متاح (عطلة نهاية الأسبوع) | [06](06-apple-developer.md#-رُفعت-المستندات-2026-11-29) |
| 2026-12-01 | قبل 08:32 | Apple | صفحة الحساب developer.apple.com/account ما زالت تعرض «**Your enrollment is being processed.** Your enrollment ID is M5QLJCC34R»، واسم الفريق «MADAR ALTAMKEEN COMPANY (**Pending**)». لم يُسجَّل رد من Apple على المستندات أو على الحالة 103023331470 بعد | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-01 | 08:51 | Apple | محاولة طلب اتصال من صفحة الحالة 103023331470: «Phone support is currently unavailable». الساعات المرجّحة للسعودية (صف Europe «Other») من الإثنين إلى الجمعة 08:00–17:00 GMT، أي 11:00–20:00 بتوقيت الرياض. إعادة المحاولة بعد 11:00 | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-01 | قبل 21:38 | Apple | **لم يصل بريد الدفع بعد** (يومان عمل بعد رفع المستندات). الخطوة التالية: الاتصال الأربعاء 2026-12-02 بعد 11:00 بتوقيت الرياض من صفحة الحالة 103023331470 | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-01 | بعد 21:38 | Apple | فُحص بريد «**Action required: Please verify your work email address**» من `developer@email.apple.com` (السبت 2026-11-28، 12:58). اتضح أنه **رمز تحقق لمرة واحدة** أُرسل أثناء تعبئة نموذج التسجيل للتحقق من البريد `info@`، والنموذج لا يكتمل بدونه، والطلب M5QLJCC34R أُرسل بعده. فهو **ليس سبب التأخير** ولا يحتاج إجراء. الرمز لا يُحفظ في الريبو | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-01 | 16:54 | Google Workspace | بريد Google Payments «تم استلام الدفعة»: دفعة 2.94 € لاشتراك Google Workspace. لا علاقة له بـ Apple | — |
| 2026-12-02 | 01:45 | Google Workspace | بريد Google Payments «مستنداتك في Google Workspace أصبحت جاهزة»: فاتورة `tmkeen.com.sa` الأخيرة مرفقة PDF (لدفعة 2.94 € في 2026-12-01). لا علاقة له بـ Apple | — |
| 2026-12-02 | قبل 08:48 | Apple | فحص صندوق `info@`: **لا جديد من Apple** منذ 2026-11-29 (لا بريد دفع، ولا طلب إضافي، ولا رفض). الخطوة: الاتصال اليوم بعد 11:00 من صفحة الحالة 103023331470 | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-03 | بعد 11:02 | Apple | **الاتصال صار متاحاً** (الخميس): صفحة الحالة 103023331470 ← **Call** ← «Talk to Apple Developer Support. Request a phone call» (`solution/CONTACT.CALL.C2C/details`). الاسم والحساب معبّآن (Khalid Alfouzan، `info@`)، ورمز الدولة الافتراضي **1** ويُغيَّر إلى **966**. يؤكد تقدير الساعات (بعد 11:00 بتوقيت الرياض) | [06](06-apple-developer.md#الحالة-في-2026-12-01) |
| 2026-12-03 | قبل 11:21 | Apple | ✅ **مكالمة مع Apple Developer Support** (Call me من صفحة الحالة 103023331470، رمز الدولة 966). ردّهم: **الطلب M5QLJCC34R في الطابور (in the queue)** ولا يستطيعون تسريعه أو عمل شيء الآن. لم يذكروا أن شيئاً ناقصاً. الخطوة: الانتظار ومراجعة `info@` يومياً | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-02 | — | Google Play | ⚠️ في `info@` محادثة (رسالتان) عنوانها «**Action Required: Your app is not compliant with Google Play Policies** (مسلك)»، فيها «Forwarded message» من Google Play Support وصورتان مرفقتان. لم تُفتح بعد. حساب Madar alTamkeen لم يكن فيه تطبيقات (2026-11-24)، فيجب التأكد: هل «مسلك» تطبيق على هذا الحساب أم بريد مُحوَّل من حساب آخر | [05](05-google-play-console.md) |
| 2026-12-03 | بعد المكالمة | Apple | بريد Apple Support «**Thanks for contacting us.** Case ID: 103023331470. Thanks for contacting Apple Support...» (بالإنجليزي والعربي). تأكيد للمكالمة، وليس بريد الدفع | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-06 | قبل 08:25 | Apple | فحص `info@` (الأحد): **لم يصل بريد الدفع**، ولا طلب أو رفض جديد. صفحة الحساب (08:27) ما زالت «Your enrollment is being processed» و «MADAR ALTAMKEEN COMPANY (Pending)»، وأيقونة Agreements صارت رسمة توقيع بدل رسمة مستند (يُفتح القسم للتأكد من عدم وجود اتفاقية تنتظر). الخطوة: الانتظار حتى الأربعاء 2026-12-09 ثم الاتصال إن لم يتغير شيء | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-07 | قبل 10:10 | Apple | صفحة الحساب (الإثنين) ما زالت «Your enrollment is being processed. Your enrollment ID is M5QLJCC34R» و «(Pending)». 5 أيام عمل منذ رفع المستندات | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-06 | — | Google Workspace | بريد Google «**تنبيه أمني** - حدثت عملية تسجيل دخول جديدة على جهاز Windows» لحساب `info@tmkeen.com.sa`. في نفس الفترة فُتح البريد من ملف Chrome جديد اسمه «Work» (الرابط صار `mail/u/0`)، فالأرجح أنه نحن. يُؤكَّد، وإلا تُغيَّر كلمة المرور وتُراجع الأجهزة في myaccount.google.com ← الأمان | — |
| 2026-12-07 | قبل 10:11 | Apple | فحص `info@`: لا بريد من Apple بعد 2026-12-03. **مجلد Spam فيه رسالة واحدة** تُفتح للتأكد أنها ليست من Apple. فُحص (10:12): رسالتان، **ولا شيء من Apple**: إعلان ZACA International (2026-11-30)، ورسالة «smsa» (2026-11-18) «يرجى تسوية الرسوم... تم ايقاف عملية توصيله بسبب رسوم التوصيل» وهي **احتيال (تصيّد)** لا تُفتح روابطها | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-07 | بعد 10:12 | Apple | فُتح رابط **طلب استئناف App Review** (`developer.apple.com/contact/request/app-review/appeal/`)، فظهرت صفحة `unauthorized`: «**Your account can't access this page.** If you're a member of a developer program, make sure your Account Holder has agreed the latest license agreement.» السبب: هذا النموذج لاستئناف رفض **تطبيق** في مراجعة App Store، ولأعضاء البرنامج فقط، وحسابنا ما زال Pending. **ليس القناة الصحيحة** لتأخر التسجيل؛ القناة هي الحالة 103023331470 | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-07 | 10:16 | Apple | طلب الاستعجال: فُتحت `contact/topic/select` (تنشئ حالة جديدة، فلا تُستخدم). الخطة: فحص الرسائل المعلّقة في مجموعة `bader@`، وفحص المكالمات الفائتة على `+966 560509111` (جوال المرجع)، ثم الاتصال من الحالة 103023331470 بعد 11:00 | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-07 | بعد 10:16 | Apple | فحص كل أقسام developer.apple.com/account: **Profile** (اختياري: Get started لملف اهتمامات)، **Emails** (رسائل الحساب المهمة تذهب إلى `info@`، وخيارات النشرات التسويقية كلها غير مفعّلة، وهي اختيارية)، **Agreements** («Apple Developer Agreement» و «Accepted on November 23, 2026»). **لا شيء ناقص من جهتنا**؛ اتفاقية Program License تأتي مع خطوة الدفع | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-08 | | Google Play | فتح Play Console ← Manage account ← **Payments profile** (`paymentssettings`). ثلاثة خيارات: `tmkeen.com.sa` (ملف Workspace)، و **MADAR ALTAMKEEN COMPANY** (Organization profile for Play، الملف الأساسي المُتحقَّق منه في 2026-11-24)، و Create payments profile (كان محدداً تلقائياً، و Business location تحته **United States (US)**). **كان سؤالاً فقط، ولم يُغيَّر شيء.** إذا احتجنا البيع لاحقاً نختار **MADAR ALTAMKEEN COMPANY**. إنشاء ملف جديد يعني ملفاً منفصلاً آخر (لا يوجد «حساب فرعي»)، بدولة خاطئة لا تتغير بعد الإنشاء، ويحتاج تحققاً من جديد | [05](05-google-play-console.md#الخطوة-5-ملف-الدفع-payments-profile) |
| 2026-12-08 | | Apple | صفحة الحساب (الثلاثاء) ما زالت «Your enrollment is being processed. Your enrollment ID is M5QLJCC34R» و «MADAR ALTAMKEEN COMPANY (Pending)». 6 أيام عمل منذ رفع المستندات | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-08 | | Apple و Google Play | سؤال: كيف يُكتب اسم الشركة في المتجرين؟ Google: اسم المطوّر العام `Madar alTamkeen` (يتغيّر لاحقاً)، والاسم القانوني `MADAR ALTAMKEEN COMPANY` في «معلومات عن المطوّر». Apple: **Seller** هو الاسم القانوني من D-U-N-S، و **Developer name** يُكتب مرة واحدة عند أول تطبيق ولا يتغيّر. القرار: `Madar alTamkeen` في المتجرين | [06](06-apple-developer.md#اسم-الشركة-في-app-store-خطة-2026-12-08) |
| 2026-12-08 | | Apple | فحص مجموعة `bader@` (خطوة 1 من طلب الاستعجال): groups.google.com ← My groups تعرض **Bader Alabdulmunim** (`bader@tmkeen.com.sa`) بشارة External، و Join date **Nov 23, 2026**، و Subscription **Each email**، فكل رسالة تصل للمجموعة تُرسل فوراً إلى `info@`. فُتحت المجموعة (09:46): عضو واحد، و Conversations ← Approved «No conversations yet»، و **Pending فارغ**. ومجلد Spam في `info@` فيه نفس الرسالتين (ZACA و smsa). **النتيجة: لا رسالة من Apple عالقة، والسبب مستبعد.** الباقي: سؤال خالد عن المكالمات الدولية الفائتة على 560509111، ثم الاتصال بعد 11:00 | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-08 | بعد 09:46 | Apple | خطوة 2 من طلب الاستعجال: **لا مكالمة من Apple** على 560509111. وتوضيح مكالمة 2026-12-03: سُئلوا متى يجهز فقالوا «لا نستطيع التحديد»، والرقم في نموذج المكالمة كان غير رقم خالد (لا يؤثر). **القرار:** لا اتصال يومي، والاتصال القادم الأربعاء 2026-12-09 بعد 11:00 بطلب escalate | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-08 | | Google Play | شاشة «Choose developer account» تعرض `Madar alTamkeen`. سؤال: هل يُضاف Company أو LTD؟ القرار: **يبقى كما هو**. لا LTD أو LLC لأنها ليست في الاسم المسجّل، والاسم القانوني الكامل يظهر في «معلومات عن المطوّر» | [05](05-google-play-console.md#الخطوة-4-اسم-المطوّر-developer-name-2026-11-22-قبل-1757) |
| 2026-12-08 | | Google Play | صفحة **Third-party app stores**: بأمر محكمة أمريكية (من 2026-07-22)، تُشارك بيانات صفحات التطبيقات في **أمريكا فقط** مع متاجر أندرويد أخرى (Aptoide Games و Galaxy Store و Onside Store و Skich Store)، والتنزيل يتم عبر Google Play وبنفس الرسوم. ثلاثة خيارات: نشر للكل، أو قرار لكل متجر (إذا لم نختر خلال 30 يوماً يُنشر تلقائياً)، أو **عدم النشر في أي متجر**. التوصية: عدم النشر. لم يُغيَّر شيء بعد. رسالة «Jul 30» عامة، لأن الحساب أُنشئ في 2026-11-22 بلا تطبيقات | [05](05-google-play-console.md) |
| 2026-12-08 | | Google Play | صفحة **External offers**: برنامج يسمح بوضع روابط داخل التطبيق لعروض الشراء خارج Google Play، **لمستخدمي أوروبا (EEA) فقط**. الشروط: تطبيق مؤهَّل، وحساب منظمة، والموافقة على الشروط والرسوم، وربط external offers API. الحالة: «You're not eligible for external offers at this time» لأن الحساب بلا تطبيقات. **لا يخصّنا**، ولا إجراء | [05](05-google-play-console.md) |
| 2026-12-09 | قبل 10:21 | Apple | صفحة الحساب (الأربعاء) ما زالت «Your enrollment is being processed... M5QLJCC34R» و «(Pending)». 8 أيام عمل منذ رفع المستندات. `info@`: لا بريد من Apple بعد «Thanks for contacting us» (2026-12-03). الجديد إعلانات وأشياء لا تخص Apple (Search Console، و X، وإعلانات شهادات ISO، وسيرة ذاتية). Spam ثلاث رسائل، والجديدة إعلان شهادات الأيزو (08:11)، **ولا شيء من Apple**. الخطوة: الاتصال من الحالة 103023331470 بعد 11:00 بطلب escalate | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-09 | بعد 10:21 | Apple | نموذج المكالمة من الحالة 103023331470 (Country code 966 ورقم جوال خالد) ← Call me ← خطأ «**There was a problem processing your request.**». الأسباب المحتملة: قبل ساعات الاتصال (11:00)، أو انتهاء جلسة الصفحة، أو خطأ مؤقت. الحل: تحديث الصفحة وإعادة المحاولة بعد 11:00 | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-12-09 | 11:33 | Apple | صفحة الحالة: خانة Call تعرض «**Phone support is currently unavailable.** Due to high call volumes, phone support is temporarily unavailable». هذا سبب خطأ النموذج، وليس الرقم. خانة **Email** متاحة داخل نفس الحالة. القرار: إرسال متابعة بالبريد تطلب escalate، والاتصال لاحقاً إذا عاد الهاتف | [06](06-apple-developer.md#مكالمة-الدعم-2026-12-03) |
| 2026-11-26 و 2026-11-29 | 02:25 (الثاني) | Google Play | بريدان من Play Console: «تم قبول الدعوة» و «Invitation accepted». يعني أن شخصاً قبل دعوة للانضمام لحساب Play Console. يُراجع من Play Console ← Users and permissions أنه شخص معروف | [05](05-google-play-console.md) |

## ما لم يحدث بعد

| العملية | الحالة |
|---|---|
| رد D&B على طلب تصحيح المنطقة | لم يُسجَّل إرسال الرد |
| مراجعة Apple للمستندات، ثم التحقق من صلاحية التوقيع، ورابط دفع 99 دولاراً | بانتظار Apple (الطلب M5QLJCC34R). المستندات رُفعت 2026-11-29. الطلب الأول W25Z4X84PN سُحب |
| رد دعم Apple على Case 103023331470 | أُرسل تحديث بالطلب الجديد 2026-11-28، ومتابعة ثانية 2026-11-29، و✅ **مكالمة 2026-12-03**: الطلب في الطابور ولا يمكن تسريعه. لا رسائل أو مكالمات إضافية قبل الأربعاء 2026-12-09 |
| ~~تصحيح تاريخ الميلاد في حساب Apple~~ | ✅ صُحّح 2026-11-29 |
| ~~تشغيل الموقع `tmkeen.com.sa`~~ | ✅ يعمل (فحص 2026-11-28). بقي: سياسة الخصوصية، وفحص الاتصال المتقطع |

</div>
