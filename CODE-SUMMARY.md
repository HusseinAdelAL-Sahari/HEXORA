# ملخص كود موقع HEXORA Technology

> مرجع للمراجعة والمناقشة. أرقام الأسطر تخص `index.html` (508 سطرًا) و`style.css` (407 أسطر).

## 1) الفكرة في سطرين

موقع ثابت **HTML5 + CSS3 فقط**. الصفحة الرئيسية قسّمتها إلى 12 قسمًا (A–L)، وملف CSS واحد مقسّم إلى 20 جزءًا مرقّمًا. كل التفاعل (قائمة الهاتف، الأسئلة، التمرير، الحركات) يتم بعناصر HTML وخصائص CSS بدون JavaScript.

## 2) الملفات

| الملف                                       | الدور                                            |
| ------------------------------------------- | ------------------------------------------------ |
| `index.html` / `en.html`                    | الصفحة الرئيسية بالعربية (RTL) والإنجليزية (LTR) |
| `pages/cyro.html`, `uniflow.html` (+ `-en`) | صفحة تفاصيل لكل مشروع                            |
| `style.css`                                 | التنسيق الوحيد للصفحات كلها                      |
| `assets/`                                   | الصور (WebP) والخطوط والشعار                     |
| `404.html`, `robots.txt`, `.nojekyll`       | ملفات النشر                                      |

## 3) خريطة `index.html`

| القسم       | السطر | العنصر الرئيسي                  | الفكرة                                         |
| ----------- | ----- | ------------------------------- | ---------------------------------------------- |
| أيقونات SVG | ~6    | `<svg class="sprite"><symbol>`  | تُعرَّف مرة وتُستدعى بـ `<use href="#i-code">` |
| A الرأس     | 48    | `header` > `nav`                | قائمة حاسوب + `details` للهاتف + زر اللغة      |
| B الواجهة   | 87    | `section.hero`                  | `h1` + أزرار + شعار الفريق                     |
| C من نحن    | 113   | `details.qa` ×4 + `aside`       | أسئلة قابلة للطي، ثم الرؤية والرسالة والقيم    |
| D التخصصات  | 173   | `article.spec` ×5               | شبكة متنوعة الأحجام والألوان                   |
| E القيادة   | 215   | `article.leader` + `blockquote` | بطاقة القائد                                   |
| F المهارات  | 243   | `article.skill` ×6              | بدون نسب أو مستويات                            |
| G الأدوات   | 286   | `ul.tools-grid`                 | روابط للمواقع الرسمية                          |
| H المشاريع  | 305   | `article.project` + `table`     | بطاقتان وجدول مقارنة                           |
| I المعرض    | 370   | `figure` + `figcaption` ×4      | الصورة تفتح بحجمها الكامل                      |
| J المنهجية  | 408   | `ol.workflow`                   | الأرقام يولّدها CSS                            |
| K التواصل   | 426   | `form`                          | تحقق بخصائص HTML فقط                           |
| L التذييل   | 476   | `footer`                        | روابط + حقوق + `time`                          |

## 4) خريطة `style.css`

| الجزء | السطر   | المحتوى                                                |
| ----- | ------- | ------------------------------------------------------ |
| 01    | 11      | `@font-face` والمتغيرات `:root` (ألوان Chrome Storm)   |
| 02    | 42      | تصفير `*`، الطباعة، `::selection`, `:focus-visible`    |
| 03    | 72      | `.container`, `.btn`, `.badge`, `.card` (مكونات مكررة) |
| 04    | 102     | الرأس اللاصق وقائمة الهاتف                             |
| 05    | 132     | الواجهة الرئيسية والخلفية السداسية والشعار الدوّار     |
| 06–08 | 155–217 | من نحن، التخصصات، القيادة                              |
| 09–11 | 217–252 | المهارات، الأدوات، المشاريع                            |
| 12–14 | 252–286 | الجدول، المعرض، المنهجية                               |
| 15–16 | 286–317 | التواصل، التذييل                                       |
| 17    | 317     | صفحات المشاريع                                         |
| 18    | 342     | `@keyframes`                                           |
| 19    | 354     | `@media` (1100 / 900 / 640 بكسل)                       |
| 20    | 398     | زر اللغة وقواعد LTR                                    |

## 5) أهم التقنيات (مع مكانها)

1. **متغيرات الألوان** — `--bg #101316`, `--bg-2 #282D32`, `--surface #505961`, `--muted #858F99`, `--silver #C1CAD2`, `--text #F1F4F6`. تغيير قيمة واحدة يغيّر الموقع.
2. **نص الكروم** — `background: var(--chrome-text); background-clip: text; color: transparent`.
3. **قائمة الهاتف بلا JS** — `<details>` يفتح ويغلق أصلًا؛ أيقونة الهامبرغر من `::before/::after`؛ والتبديل بين قائمة الحاسوب والهاتف بـ `@media (max-width:1100px)`.
4. **الأسئلة القابلة للطي** — `details.qa[open]` يغيّر الأيقونة `+` إلى `×` بتدوير `::after`.
5. **شبكة التخصصات** — `grid-template-columns: repeat(6,1fr)` مع `span 3` للبطاقتين الأوليين و`span 2` لبقية البطاقات، وكل بطاقة لها شكل خاص بـ `:nth-child(n)`.
6. **عدّاد المنهجية** — `counter-reset: step` على `ol`، و`counter-increment` و`content: counter(step)` على `li::before`.
7. **الخلفية السداسية** — نمط SVG داخل `url("data:image/svg+xml,…")` يتكرر بـ `background-size` ويتلاشى بـ `mask-image`.
8. **دعم RTL** — خصائص منطقية (`inset-inline-start`, `margin-inline`, `padding-inline`) تنعكس تلقائيًا؛ و`letter-spacing` للإنجليزية فقط لأنه يفصل الحروف العربية.
9. **التحقق في النموذج** — `required`, `type="email"`, `minlength`; والتلوين بـ `:placeholder-shown`, `:valid`, `:invalid`.
10. **إمكانية الوصول** — `aria-label`, `aria-labelledby`, `alt` وصفي، `:focus-visible`، و`prefers-reduced-motion` لإيقاف الحركة.
11. **الأداء** — صور WebP، `loading="lazy"`، و`width/height` لمنع قفز الصفحة.

## 6) أين تظهر كل مفاهيم المقرر

| المفهوم    | مثال في الكود                                                                        |
| ---------- | ------------------------------------------------------------------------------------ |
| Semantic   | `header nav main section article aside footer`                                       |
| Text       | `h1–h3 p span strong em mark small br hr`                                            |
| Lists      | `ul` (قوائم)، `ol` (المنهجية)                                                        |
| Media      | `img figure figcaption` (لا `video` لعدم وجود ملف حقيقي)                             |
| Table      | `table caption thead tbody tr th[scope] td`                                          |
| Forms      | `form label input select option textarea button`                                     |
| Extra      | `div details summary time blockquote code`                                           |
| Selectors  | `.class`, `#id`, `a[aria-current]`, `li + li`, `>`, `:not()`                         |
| Pseudo     | `:hover :focus-visible :valid :nth-child ::before ::after ::selection ::placeholder` |
| Layout     | Flexbox (الرأس، الأزرار)، Grid (التخصصات، المعرض)، `sticky/absolute`                 |
| Box model  | `padding`, `border`, `border-radius`, `box-sizing: border-box`                       |
| Animation  | `@keyframes spin / float / pulse / rise / drop`                                      |
| Responsive | `@media` عند 1100 و900 و640                                                          |

## 7) أسئلة قد تُطرح وإجاباتها

- **لماذا `details` بدل JS؟** القيد يمنع JS، وهو عنصر أصلي بإمكانية وصول مدمجة.
- **لماذا `figure`؟** الصورة وشرحها وحدة واحدة دلالية.
- **`section` أم `article`؟** `section` تجميع موضوعي، و`article` محتوى مستقل يصح عرضه وحده.
- **لماذا `scope="col"`؟** ليربط قارئ الشاشة كل خلية بعنوانها.
- **كيف تمنع التمرير الأفقي؟** الجدول داخل `.table-wrap{overflow-x:auto}` والعناصر الزخرفية داخل حاويات `overflow:hidden`.
- **كيف تعمل النسخة الإنجليزية؟** ملفات مستقلة `*-en.html` بـ `lang="en" dir="ltr"`، تشارك نفس `style.css`، وبينها وبين العربية زر `EN / عربي`.
- **هل النموذج يرسل؟** لا؛ لا يوجد Backend، وهذا مذكور في الصفحة.

## 8) قيود معروفة

- قائمة الهاتف لا تُغلق تلقائيًا بعد اختيار رابط (يتطلب JS).
- لا فيديو ولا صوت لعدم وجود ملفات حقيقية.
- شعارات الأدوات أيقونات عامة وليست شعارات رسمية.
- لقطات ناقصة: تسجيل دخول CYRO وSOC، وتسجيل دخول UniFlow وخريطة الحرم.
