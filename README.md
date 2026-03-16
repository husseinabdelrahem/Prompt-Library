# مكتبة البروميتات الاحترافية — PWA

**باشمهندس حسين عبدالرحيم — مدير المشاريع الأول**

تطبيق ويب تقدمي (PWA) لإدارة البروميتات الاحترافية.

---

## 🚀 النشر على Vercel (خطوات سريعة)

### الطريقة 1 — عبر GitHub (الأفضل)

1. **أنشئ مستودع جديد على GitHub:**
   - اذهب إلى https://github.com/new
   - سمّه `prompt-library`
   - اضغط Create

2. **ارفع الملفات:**
   ```bash
   cd prompt-library-pwa
   git init
   git add .
   git commit -m "Initial commit - Prompt Library PWA"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/prompt-library.git
   git push -u origin main
   ```

3. **انشر على Vercel:**
   - اذهب إلى https://vercel.com
   - سجل بحساب GitHub
   - اضغط "Add New Project"
   - اختر مستودع `prompt-library`
   - اضغط Deploy
   - ✅ خلاص! ستحصل على رابط مثل: `prompt-library-xxx.vercel.app`

### الطريقة 2 — عبر Vercel CLI

```bash
npm i -g vercel
cd prompt-library-pwa
vercel
```

---

## 📱 تثبيت التطبيق على أجهزتك

بعد النشر على Vercel:

### الآيفون / الآيباد:
1. افتح الرابط في Safari
2. اضغط زر المشاركة ⬆️
3. اختر "إضافة إلى الشاشة الرئيسية"

### أندرويد:
1. افتح الرابط في Chrome
2. ستظهر رسالة "تثبيت التطبيق" — اضغط Install

### الكمبيوتر (Windows/Mac):
1. افتح الرابط في Chrome
2. اضغط أيقونة التثبيت في شريط العنوان (⊕)
3. أو: النقاط الثلاث ← تثبيت التطبيق

---

## 📁 هيكل المشروع

```
prompt-library-pwa/
├── vercel.json          ← إعدادات Vercel
├── README.md            ← هذا الملف
└── public/
    ├── index.html       ← التطبيق الرئيسي
    ├── manifest.json    ← إعدادات PWA
    ├── sw.js            ← Service Worker (للعمل بدون إنترنت)
    ├── icon-192.png     ← أيقونة صغيرة
    └── icon-512.png     ← أيقونة كبيرة
```

---

## ✨ المميزات

- 🏗️ **مشروع JTL** — بروميتات إدارة المشروع
- 🚀 **التطوير الشخصي** — القيادة والشهادات والعلامة الشخصية
- 🤖 **الذكاء الاصطناعي** — هندسة البروميتات والأتمتة
- 👤 **المساعد الشخصي** — إدارة الوقت والمالية والصحة
- 🔧 تعبئة ذكية للمتغيرات
- ★ مفضلة وعداد استخدام
- 🔍 بحث وفلترة متقدمة
- 📦 تصدير JSON
- 📱 يعمل بدون إنترنت (PWA)
- 💾 حفظ تلقائي في localStorage

---

© 2025 باشمهندس حسين عبدالرحيم
