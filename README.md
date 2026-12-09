# متابعة الإغلاق اليومي – SAP

تطبيق ويب (ملف واحد) لمتابعة مهام الإغلاق اليومي والشهري لأوامر الإنتاج في مزارع الدجاج اللاحم.

## محتويات المستودع
| الملف | الوصف |
|---|---|
| `index.html` | التطبيق، مرتبط بـ Supabase عند لصق الرابط والمفتاح في أعلى الملف |
| `sql/supabase-schema.sql` | جداول Supabase وسياسات الصلاحيات (RLS) والبيانات الأولية |
| `sql/02-supabase-patch.sql` | تحديث للمخطط ليتوافق مع التطبيق (أعمدة أسماء المستخدمين وتعديل سياسة مهام المزرعة) |
| `sql/03-grants.sql` | منح صلاحيات الوصول للمستخدمين المسجّلين (يحل خطأ permission denied) |
| `sql/seed_farms.sql` | المزارع الـ21 وبيوتها الـ230 بأكوادها |

## 1) إعداد Supabase
1. أنشئ مشروعاً في Supabase.
2. افتح **SQL Editor** ← شغّل `sql/supabase-schema.sql` كاملاً.
3. ثم شغّل `sql/02-supabase-patch.sql`.
4. ثم شغّل `sql/03-grants.sql`.
5. ثم شغّل `sql/seed_farms.sql`.
6. من **Authentication ← Users** أنشئ أول مستخدم وانسخ الـ UUID.
7. اربطه بدور المدير:
   ```sql
   insert into public.profiles(id, full_name, role_id)
   values ('UUID-المستخدم', 'مدير النظام', 'r_ops');
   ```

## 2) الرفع إلى GitHub
1. أنشئ مستودعاً جديداً (يفضّل **Private**).
2. ارفع محتويات هذا المجلد (Add file ← Upload files) أو:
   ```bash
   git init && git add . && git commit -m "init"
   git branch -M main
   git remote add origin https://github.com/<user>/<repo>.git
   git push -u origin main
   ```

## 3) الاستضافة
- **Vercel / Netlify:** Import من GitHub واختر المستودع، ولا حاجة لأمر بناء (موقع ثابت). المجلد الجذر هو `/`.
- **GitHub Pages:** Settings ← Pages ← Deploy from branch ← `main` / root. (المستودع الخاص يحتاج خطة مدفوعة.)

## 4) لصق رابط Supabase في index.html
افتح `index.html` بأي محرر نصوص (حتى المفكرة) وابحث عن `SUPABASE_URL` — ستجده في **أول سطور وسم `<script>`**:
```js
const SUPABASE_URL  = 'https://xxxx.supabase.co';  // Project Settings ← API ← Project URL
const SUPABASE_ANON = 'eyJ...';                     // anon public key
```
اتركهما فارغين إن أردت تشغيل التطبيق محلياً بدون Supabase.

## 5) ضبط Supabase للموقع المنشور
- في Supabase ← Authentication ← URL Configuration أضف رابط الموقع المنشور في **Site URL** و**Redirect URLs**.
- عند ربط التطبيق استخدم **Project URL** و**anon key** فقط.
- **لا تضع `service_role` key في الصفحة أو في المستودع أبداً.**

## ملاحظات
- عند الربط: تسجيل الدخول بالبريد وكلمة المرور من Supabase Auth، وتُقرأ الصلاحيات من جدول `profiles`. لإضافة مستخدم: أنشئه من Authentication ثم أضف سطره في تبويب «الصلاحيات» بلصق الـ UUID الخاص به.
- لا توجد مزامنة لحظية بين المستخدمين؛ زر «تحديث» في أسفل الشريط الجانبي يجلب آخر البيانات.
- لم تُجرَّب ملفات SQL على قاعدة حقيقية؛ شغّلها أولاً على مشروع تجريبي.
- الحماية الفعلية للبيانات تتم عبر سياسات RLS في Supabase؛ والواجهة تُخفي التبويبات وتمنع الأزرار حسب الدور.
