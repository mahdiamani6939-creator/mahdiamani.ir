# 🌟 سایت Portfolio حرفه‌ای - مهدی امانی

یک سایت portfolio مدرن و حرفه‌ای برای نمایش پروژه‌ها و مهارت‌ها.

## ✨ ویژگی‌ها

✅ **طراحی حرفه‌ای و مدرن** - Gradient رنگ‌ها و انیمیشن‌های زیبا  
✅ **Responsive Design** - عملکرد کامل در موبایل، تبلت و دسکتاپ  
✅ **RTL Support** - پشتیبانی کامل برای فارسی و زبان‌های راست‌به‌چپ  
✅ **Smooth Animations** - انیمیشن‌های صاف و جذاب  
✅ **Fast Loading** - بدون هیچ وابستگی خارجی (Pure HTML/CSS/JS)  
✅ **SEO Friendly** - بهینه‌شده برای موتورهای جستجو  
✅ **Dark/Light Support** - پشتیبانی برای تم‌های مختلف  

---

## 📁 ساختار فایل‌ها

```
mahdiamani.ir/
├── index.html          # صفحه اصلی (HTML)
├── style.css           # استایل‌ها و طراحی
├── script.js           # JavaScript و تعاملات
└── README.md           # این فایل
```

---

## 🚀 نحوه استفاده

### 1. شخصی‌سازی اطلاعات

**فایل:** `index.html`

جایی‌های زیر را ویرایش کنید:

```html
<!-- Hero Section -->
<h1 class="hero-title">سلام، من <span class="gradient-text">مهدی</span> هستم</h1>
<p class="hero-subtitle">طراح و برنامه‌نویس وب با تخصص در...</p>

<!-- Contact Section -->
<a href="mailto:your-email@example.com">your-email@example.com</a>
<a href="tel:+989000000000">0900 000 0000</a>

<!-- Social Links -->
<a href="https://linkedin.com/in/yourname">LinkedIn</a>
<a href="https://github.com/yourname">GitHub</a>
```

### 2. تغییر پروژه‌ها

هر کارت پروژه در `index.html`:

```html
<div class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"></div>
    <div class="project-content">
        <h3>نام پروژه شما</h3>
        <p>توضیح پروژه...</p>
        <div class="project-tags">
            <span class="tag">تکنولوژی 1</span>
            <span class="tag">تکنولوژی 2</span>
        </div>
        <a href="https://link-to-your-project.com" class="project-link">مشاهده پروژه →</a>
    </div>
</div>
```

### 3. تغییر رنگ‌ها

**فایل:** `style.css`

بخش `:root` را ویرایش کنید:

```css
:root {
    --primary: #667eea;        /* رنگ اصلی */
    --secondary: #764ba2;      /* رنگ ثانویه */
    --accent: #f093fb;         /* رنگ تاکید */
    --text-dark: #1a1a1a;      /* متن تیره */
    --text-light: #666;        /* متن روشن */
    --bg-light: #f8f9fa;       /* پس‌زمینه روشن */
}
```

### 4. شخصی‌سازی مهارت‌ها

```html
<div class="skill-category">
    <h3>مهارت 1</h3>
    <ul>
        <li>مهارت 1.1</li>
        <li>مهارت 1.2</li>
        <li>مهارت 1.3</li>
    </ul>
</div>
```

---

## 🎨 رنگ‌های پیشنهادی برای Gradient

### Blue-Purple (پیش‌فرض)
```
#667eea → #764ba2
```

### Pink-Red
```
#f093fb → #f5576c
```

### Cyan-Blue
```
#4facfe → #00f2fe
```

### Orange-Yellow
```
#fa709a → #fee140
```

### Green-Teal
```
#a8edea → #fed6e3
```

---

## 📱 سازگاری

- ✅ Chrome/Edge (آخرین نسخه)
- ✅ Firefox (آخرین نسخه)
- ✅ Safari (آخرین نسخه)
- ✅ موبایل (iOS و Android)

---

## 🔧 نکات فنی

### HTML5
- معنایی و صحیح ساختار‌بندی
- پشتیبانی کامل RTL

### CSS3
- Flexbox و Grid
- Gradients و Animations
- Media Queries برای Responsive Design
- Backdrop Filter برای اثرات مدرن

### JavaScript (Vanilla)
- Smooth Scrolling
- Intersection Observer برای Lazy Loading
- Form Validation
- Dynamic Animations
- Mobile Detection

---

## 📤 آپلود به GitHub Pages

### مرحله 1: ایجاد Repository

1. برید `github.com`
2. دکمه `+` → `New Repository`
3. نام: `mahdiamani-ir`
4. انتخاب `Public`
5. `Create Repository`

### مرحله 2: آپلود فایل‌ها

**روش 1 - وب GitHub:**
1. دکمه `Add file` → `Upload files`
2. انتخاب `index.html`, `style.css`, `script.js`
3. `Commit changes`

**روش 2 - Git (پیشرفته):**
```bash
cd mahdiamani-ir
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/mahdiamani-ir.git
git push -u origin main
```

### مرحله 3: تنظیمات GitHub Pages

1. برید `Settings` → `Pages`
2. `Branch`: انتخاب `main`
3. `Folder`: انتخاب `/ (root)`
4. `Save`

### مرحله 4: دامنه Custom

1. برید `Settings` → `Pages`
2. `Custom domain`: `mahdiamani.ir`
3. `Save`

---

## 🌐 تنظیمات Cloudflare

### DNS Records

```
Type    Name           Value
A       @              185.199.108.153
A       @              185.199.109.153
A       @              185.199.110.153
A       @              185.199.111.153
CNAME   www            mahdiamani-ir.github.io
```

### Nameservers

```
Primary:   earl.ns.cloudflare.com
Secondary: mia.ns.cloudflare.com
```

---

## 🚀 بهبود و توسعه

### اضافه کردن Blog
```html
<section id="blog" class="blog">
    <!-- Blog posts -->
</section>
```

### اضافه کردن Dark Mode
```javascript
document.body.classList.toggle('dark-mode');
```

### اضافه کردن Language Toggle
```html
<button onclick="changeLanguage('en')">English</button>
<button onclick="changeLanguage('fa')">فارسی</button>
```

---

## 📞 تماس

- 📧 ایمیل: your-email@example.com
- 📱 تلفن: 0900 000 0000
- 🔗 LinkedIn: linkedin.com/in/yourname
- 💻 GitHub: github.com/yourname

---

## 📄 لایسنس

این پروژه تحت لایسنس MIT منتشر شده است.

---

## 🙏 تشکر

ساخته‌شده با ❤️ توسط مهدی امانی

**نسخه:** 1.0.0  
**آخرین بروزرسانی:** ۱۲ آذر ۱۴۰۵

---

## 💡 نکات مهم

✨ **تیپ کردن در HTML:**
- از UTF-8 استفاده کنید
- فاصله‌ها و تب‌ها را درست بکنید
- کد را مینیفای کنید (optional)

⚡ **بهینه‌سازی:**
- تصاویر را فشرده کنید
- CSS و JS را کش کنید
- استفاده کنید از CDN (optional)

🔐 **امنیت:**
- هرگز کلمه عبور در کد قرار ندهید
- از HTTPS استفاده کنید
- Form validation انجام دهید

---

**موفق باشید! 🚀**
