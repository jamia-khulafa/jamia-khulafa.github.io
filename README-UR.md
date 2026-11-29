# جامعہ خلفائے راشدین — Firebase ایڈمن پینل

فائلیں:
- `index.html`: عوامی ویب سائٹ
- `admin.html`: ایڈمن لاگ اِن اور مواد کا انتظام
- `firestore.rules`: Firestore کے سکیورٹی اصول
- `storage.rules`: تصویر اپ لوڈ کرنے کے سکیورٹی اصول

## سکیورٹی کا طریقہ
یہ ورژن Firebase Authentication کے ای میل/پاس ورڈ لاگ اِن کے ساتھ **ایک مخصوص Firebase UID** کو ایڈمن بناتا ہے۔ صرف صفحے میں UID بدلنا کافی نہیں؛ وہی UID دونوں Firebase Rules فائلوں میں بھی درج ہونا چاہیے۔ قواعد Firebase کے سرور پر نافذ ہوتے ہیں، اس لیے دوسرے لاگ اِن صارفین مواد تبدیل نہیں کر سکیں گے۔

## موبائل پر مرحلہ وار سیٹ اپ
1. `https://console.firebase.google.com/` کھولیں اور نیا Firebase project بنائیں۔
2. Project settings → Your apps → Web app (</>) بنائیں۔ Firebase کی `firebaseConfig` نقل کریں۔
3. `index.html` اور `admin.html` دونوں میں `PASTE_FIREBASE_API_KEY`، `PASTE_PROJECT_ID` وغیرہ کو اپنی config کی اصل values سے بدلیں۔ `storageBucket` سمیت ہر value بالکل Firebase Console والی رکھیں؛ نئی اور پرانی projects میں bucket کا نام مختلف ہو سکتا ہے۔
4. Firebase Console → Authentication → Get started → Sign-in method میں **Email/Password** فعال کریں۔
5. Authentication → Users میں صرف اپنا ایڈمن اکاؤنٹ بنائیں۔ عام صارفین کے لیے ایڈمن اکاؤنٹ نہ بنائیں۔
6. Authentication → Users میں اپنے صارف کو کھولیں اور اس کا **UID** کاپی کریں۔
7. `admin.html` میں `const ADMIN_UID = "PASTE_ADMIN_UID";` کی جگہ اپنا UID رکھیں۔
8. `firestore.rules` اور `storage.rules` دونوں میں موجود `"PASTE_ADMIN_UID"` کو اسی UID سے بدلیں۔ دونوں جگہ ایک ہی UID ہونا چاہیے۔
9. Firebase Console → Firestore Database بنائیں → Rules ٹیب کھولیں۔ `firestore.rules` کا مکمل مواد وہاں پیسٹ کرکے Publish کریں۔
10. Firebase Console → Storage فعال کریں → Rules ٹیب میں `storage.rules` کا مواد پیسٹ کرکے Publish کریں۔ اگر Firebase Console billing/plan مانگے تو اس کی موجودہ شرائط دیکھیں؛ Storage دستیابی منصوبے کے لحاظ سے مختلف ہو سکتی ہے۔
11. GitHub کی `jamia-khulafa` repository کے root میں `index.html` اور `admin.html` اپ لوڈ/replace کریں اور Commit changes کریں۔
12. اپنی لائیو ویب سائٹ کے ایڈریس کے آخر میں `/admin.html` لگائیں، مثلاً `https://YOUR-USERNAME.github.io/YOUR-REPO/admin.html`۔
13. اپنے ایڈمن ای میل/پاس ورڈ سے لاگ اِن کریں۔ تصویر اپ لوڈ، اساتذہ، داخلے اور نتائج کی تبدیلی کے بعد عوامی ویب سائٹ پر نتیجہ دیکھیں۔

## اہم حفاظتی باتیں
- `firebaseConfig` ویب ایپ کی شناخت کی معلومات ہیں، یہ admin password نہیں۔ کبھی Firebase service-account private key یا اپنا پاس ورڈ HTML/GitHub میں نہ ڈالیں۔
- Firebase Rules میں UID درست لگائے بغیر اسے محفوظ سمجھ کر استعمال نہ کریں؛ placeholders کو بدلنا ضروری ہے۔
- عوامی ویب سائٹ پر `gallery`, `teachers`, `results`, اور admission کی معلومات ہر شخص پڑھ سکتا ہے۔ طلبہ کے نجی یا حساس ریکارڈ شائع نہ کریں۔
- کسی بھی عام صارف کو Firebase Authentication میں اکاؤنٹ مل بھی جائے، تو Rules میں درج مخصوص UID کے بغیر وہ ڈیٹا نہیں بدل سکتا۔
- حذف کرنے سے پہلے پینل تصدیق پوچھتا ہے۔ گیلری کی تصویر حذف کرنے کے لیے Firestore ریکارڈ کے ساتھ Storage فائل بھی ہٹانے کی کوشش ہوتی ہے۔
