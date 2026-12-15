# LittleStars · ليتل ستارز

تطبيق المدرّسة ولوحة الإدارة لحضانة — نسخة تجريبية (Prototype) بتشتغل على أي موبايل أو تابلت أو لابتوب.
A nursery teacher app and management dashboard — a working prototype for any phone, tablet or laptop.

## التجربة على الموبايل
1. افتحي الرابط من الموبايل: `https://<اسم-المستخدم>.github.io/<اسم-الريبو>/`
2. **آيفون (Safari):** زرار المشاركة ← «إضافة إلى الشاشة الرئيسية».
   **أندرويد (Chrome):** القايمة ⋮ ← «تثبيت التطبيق» أو «إضافة للشاشة الرئيسية».
3. التطبيق بيفتح زي أي أبلكيشن، وبيشتغل من غير نت بعد أول مرة.

## النشر على GitHub Pages
1. اعملي Repository جديد على GitHub (مثلاً `littlestars`) وخلّيه **Public**.
2. «Add file» ← «Upload files» وارفعي كل الملفات اللي في الفولدر ده (بما فيهم فولدر `icons`).
3. Settings ← Pages ← Source: **Deploy from a branch** ← Branch: `main` و `/ (root)` ← Save.
4. بعد دقيقة أو اتنين الرابط بيظهر فوق في نفس الصفحة.

## ملاحظات
- البيانات تجريبية ومحفوظة على الجهاز نفسه بس (localStorage)، ومفيش سيرفر لسه.
- الشريط الأسود فوق فيه: تبديل بين **تطبيق المدرّسة** و**لوحة الإدارة**، ووقت تجريبي ⏰ لتجربة أوقات اليوم المختلفة.
- الكتابة بالصوت (الميكروفون) بتشتغل جوه Claude بس؛ هنا الأوامر الصوتية بتتكتب.

## Files
- `index.html` — the whole app (single file)
- `manifest.webmanifest`, `icons/` — install to home screen
- `sw.js` — offline support
- `.nojekyll` — serve files as-is on GitHub Pages
