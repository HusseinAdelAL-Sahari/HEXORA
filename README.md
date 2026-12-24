# HEXORA Technology — الموقع الرسمي

موقع ثابت مبني بـ **HTML5 + CSS3 فقط** (بدون JavaScript أو أي مكتبات)، بهوية **Chrome Storm**.

## الهيكل
```
index.html / en.html          الصفحة الرئيسية (عربي / English)
style.css           ملف التنسيق الوحيد (مفهرس بأرقام الأقسام)
pages/cyro.html, cyro-en.html        تفاصيل CYRO
pages/uniflow.html, uniflow-en.html  تفاصيل UniFlow
404.html  robots.txt  .nojekyll       ملفات النشر
CODE-SUMMARY.md                      ملخص الكود للمراجعة
assets/images/      logo/  cyro/  uniflow/
assets/fonts/       Noto Sans Arabic
assets/videos/      (فارغ: أضف فيديوهات حقيقية عند توفرها)
```
افتح `index.html` مباشرة في المتصفح؛ لا حاجة لخادم.

## ما ينقص (لم يُختلق)
| الملف المطلوب | مكانه |
|---|---|
| لقطة تسجيل الدخول CYRO | `assets/images/cyro/cyro-login.webp` |
| لقطة مركز العمليات SOC | `assets/images/cyro/cyro-soc.webp` |
| لقطة تسجيل الدخول UniFlow | `assets/images/uniflow/uniflow-login.webp` |
| لقطة الخدمات الأكاديمية / خريطة الحرم | `assets/images/uniflow/` |
| فيديو/صوت | `assets/videos/` ثم أضف `<video controls>` في قسم المعرض |

أماكن الإضافة موسومة بتعليقات HTML داخل الصفحات. كما يمكن استبدال أيقونات الأدوات بشعاراتها الرسمية.

## ملاحظات
- نموذج التواصل واجهة عرض فقط: لا يوجد Backend، ولا تُرسل الرسائل.
- قائمة الهاتف تعمل بـ `details/summary`، ولا تُغلق تلقائيًا بعد اختيار رابط (قيد من منع JavaScript).
- لقطات الصور محوّلة إلى WebP بالأبعاد الأصلية 1920×1080 مع الحفاظ على ألوانها.

## النشر على الإنترنت (GitHub Pages — مجاني)
1. أنشئ مستودعًا على GitHub وارفع **محتويات** مجلد `HEXORA-Website` (يجب أن يكون `index.html` في الجذر).
2. من **Settings → Pages** اختر الفرع `main` والمجلد `/ (root)`.
3. بعد دقائق يظهر الموقع على `https://<اسم-المستخدم>.github.io/<اسم-المستودع>/`.
4. بدائل مجانية مماثلة: Netlify Drop وCloudflare Pages (اسحب المجلد فقط).

### قبل النشر
- أضف صورة حسين الشخصية واللقطات الناقصة (الجدول أعلاه).
- لتفعيل نموذج التواصل اربطه بخدمة استقبال نماذج (لا تحتاج JavaScript) وضع رابطها في `action`.
- بعد معرفة الدومين النهائي أضف `sitemap.xml` ووسمي `canonical` و`og:image` بروابط مطلقة.

## الخطوط
- **النص والواجهة:** Noto Sans Arabic (عربي + لاتيني) للنص والعناوين.
- عائلة واحدة للعناوين والنص لتناسق الشكل.
- كلها مستضافة محليًا بصيغة woff2 (276KB تقريبًا) وبدون طلبات خارجية.
- لتغيير الخطوط عدّل `--font` و`--font-display` في أعلى `style.css`.
