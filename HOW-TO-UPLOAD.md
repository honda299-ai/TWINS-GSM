# رفع التعديلات على GitHub (مهم)

1. فك الضغط عن `TWINS-GSM-upload.zip`. هتلاقي الملفات مباشرة (index.html و control.html ...) من غير فولدر بره.
2. افتح الريبو على GitHub ← Add file ← Upload files.
3. اسحب كل الملفات والفولدرات اللي جوه (`tools` و`.github` كمان) مش فولدر واحد بره. لازم index.html يبقى في جذر الريبو.
4. اضغط Commit changes.
5. افتح تبويب Actions وانتظر العلامة الخضرا (حوالي دقيقة).
6. افتح الموقع واضغط Ctrl+F5 (أو امسح الكاش).

## إزاي تتأكد إن التعديل اتنشر
- في أول الموقع هتلاقي كلمة «السيرفر» في القايمة واللوجو الجديد (TG) جنب اسم TWINS GSM.
- افتح `control.html`: هتلاقي القايمة الجانبية الجديدة، وتحت فيها «نسخة اللوحة: 2026.12.06-r2».
- افتح `server.html`: صفحة اشتراك السيرفر.
- لو ظهر رقم نسخة مختلف أو مفيش رقم: الملفات القديمة لسه منشورة.

## بعد الرفع
- انشر قواعد Firestore (firestore.rules) من الكونسول أو `firebase deploy --only firestore:rules`، عشان أقسام السيرفر الجديدة تشتغل.
- للمعاينة بأمثلة: `server.html?demo`.

## ملفات جديدة
server.html, server.css, server.js, server-data.js, security.js, admin-start.js, logo-tile.png, logo-tile-192.png, logo-tile-64.png

## ملفات اتعدلت
index.html, account.html, admin.html, control.html, control.css, control.js, styles.css, app.js, account.js, account-requests.js, admin-requests.js, twins-extra.js, firestore.rules, storage.rules, firebase.json, .github/workflows/static.yml
