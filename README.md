# موقع اللغات — اتعلم ألماني وإنجليزي

الموقع كامل وجاهز. مفيش أي بناء ولا أوامر — الملفات دي هي الموقع نفسه.

## الملفات
- `index.html` — الصفحة اللي بتفتح الموقع
- `app.js` — كود الموقع
- `app.css` — التنسيق
- `words.mp3` — كل أصوات الكلمات واسم كل درس (ملف واحد)
- `lesson1.mp4` — فيديو الدرس الأول
- `lesson1-poster-*.jpg` — صورة الفيديو قبل التشغيل
- `.nojekyll` — ملف فاضي بيخلي GitHub يخدم الملفات زي ما هي

## النشر على GitHub Pages (من الموبايل)
1. افتح github.com وسجل دخول، واضغط **+** فوق يمين ← **New repository**.
2. الاسم: `languages` (أو أي اسم)، واختار **Public**، واضغط **Create repository**.
3. في الصفحة اللي هتفتح، اضغط **uploading an existing file** (أو **Add file ← Upload files**).
4. لو الملفات جالك مضغوطة في zip: افتح تطبيق **Files** على الأندرويد، اضغط على الـ zip ← **Extract**، وهتلاقي الملفات في فولدر `language-site-github-pages`.
5. من الموبايل: **choose your files** ← اختار كل الملفات دي مرة واحدة (index.html, app.js, app.css, words.mp3, lesson1.mp4, والصورة). لو مش عارف تختار كذا ملف مرة واحدة، ارفعهم على دفعات: كل دفعة **Commit changes** وبعدها **Add file ← Upload files** تاني.
6. `.nojekyll` مش هيبان في اختيار الملفات غالباً. لو مش قادر ترفعه، اضغط **Add file ← Create new file** واكتب اسمه `.nojekyll` وسيبه فاضي، واضغط **Commit changes**.
7. بعد ما كل الملفات ترفع: **Settings** (من تابات الريبو) ← من القايمة الشمال **Pages**.
8. تحت **Build and deployment** ← **Source**: اختار **Deploy from a branch**.
9. تحت **Branch**: اختار **main**، والفولدر **/(root)**، واضغط **Save**.
10. استنى دقيقة، وبعدين اعمل Refresh للصفحة: هتلاقي اللينك فوق: `https://<اسم-حسابك>.github.io/languages/`.

اللينك ده هو موقعك، وبيشتغل على أي موبايل أو لابتوب.

## ملاحظات
- أي تعديل بعد كده: ارفع الملف الجديد مكان القديم بنفس الاسم، وGitHub هيعمل نشر لوحده بعد دقيقة.
- لو عايز الموقع على `https://<اسم-حسابك>.github.io/` من غير `/languages`، سمّي الريبو `<اسم-حسابك>.github.io` بدل `languages`.
- في ملف اختياري اسمه `pages-workflow-optional.yml` — مش محتاجه لو مشيت على الخطوات اللي فوق. لو حبيت تستخدم **GitHub Actions** بدل الـ branch، حط الملف ده في `.github/workflows/pages.yml` واختار **Source: GitHub Actions**.
