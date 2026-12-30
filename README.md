# موقع جمعية المستقبل للتمويل الأصغر

موقع ثابت (HTML / CSS / JS) جاهز للرفع على **GitHub Pages** مجانًا.
الموقع يعمل بالكامل بدون أي خدمات خارجية عدا خريطة جوجل ونماذج التقديم.

## محتويات المجلد

```
fam-website/
├── index.html          ← الصفحة الرئيسية (كل الأقسام)
├── .nojekyll           ← ملف مطلوب لـ GitHub Pages (اتركه كما هو)
└── assets/
    ├── css/style.css   ← التصميم
    ├── js/main.js      ← القائمة المتحركة والموبايل
    ├── fonts/          ← خط IBM Plex Sans Arabic (محلي)
    ├── img/            ← الصور وشعارات الشركاء
    └── favicon.svg     ← أيقونة الموقع
```

## طريقة الرفع على GitHub Pages (بدون أوامر)

1. ادخل على [github.com](https://github.com) وسجّل الدخول.
2. اضغط **New repository** (مستودع جديد):
   - الاسم: أي اسم، مثلاً `fam-website`
   - اختر **Public**
   - اضغط **Create repository**.
3. من صفحة المستودع اضغط **uploading an existing file**.
4. اسحب **كل محتويات هذا المجلد** (index.html و .nojekyll ومجلد assets) إلى صفحة الرفع.
   - مهم: ارفع *محتويات* المجلد وليس المجلد نفسه، بحيث يكون `index.html` في جذر المستودع.
5. اضغط **Commit changes**.
6. من تبويب **Settings** ثم **Pages** (في القائمة الجانبية):
   - تحت **Build and deployment** اختر **Deploy from a branch**.
   - Branch: اختر `main` والمجلد `/ (root)` ثم **Save**.
7. انتظر دقيقة أو دقيقتين، ثم حدّث صفحة Pages هيظهر رابط الموقع:
   `https://USERNAME.github.io/fam-website/`

> لو سمّيت المستودع `USERNAME.github.io` (بدل USERNAME اسم حسابك)، الموقع هيشتغل مباشرة على `https://USERNAME.github.io/`.

## طريقة الرفع بأوامر Git (اختياري)

```bash
cd fam-website
git init
git add .
git commit -m "موقع الجمعية"
git branch -M main
git remote add origin https://github.com/USERNAME/fam-website.git
git push -u origin main
```

ثم فعّل Pages من Settings كما في الخطوات 6 و7.

## التعديل على الموقع

- **النصوص والأسعار والشروط:** كلها داخل `index.html` مباشرة، افتحه بأي محرر نصوص وعدّل.
- **روابط نماذج التقديم:** ابحث في `index.html` عن `docs.google.com` واستبدل الرابط لو اتغير النموذج.
- **الصور:** استبدل الملفات في `assets/img/` بنفس الأسماء.
- **الألوان:** عدّل المتغيرات في أول `assets/css/style.css` (مثل `--accent`).
- بعد أي تعديل، ارفع الملف المعدل مرة أخرى على المستودع (Add file → Upload files) والموقع هيتحدث تلقائيًا خلال دقيقة.

## ملاحظات

- أرقام التمويل والشروط والوظائف منقولة من موقع الجمعية الحالي، راجعها دوريًا وحدّثها عند التغيير.
- خريطة جوجل تعرض منطقة كوبري عرابي بشبرا الخيمة. لو عندك إحداثيات أدق للمقر، استبدل رابط `iframe` في قسم «تواصل معنا».