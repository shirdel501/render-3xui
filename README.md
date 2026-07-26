# 3x-ui (Sanai Panel) on Render

## 🚀 راهنمای دیپلوی

### مرحله ۱: آماده‌سازی ریپو
1. یک ریپو جدید در GitHub بسازید
2. فایل‌های `Dockerfile` و `render.yaml` رو کپی کنید

### مرحله ۲: اتصال به Render
1. به [render.com](https://render.com) برید
2. با GitHub لاگین کنید
3. روی **"New +"** کلیک کنید
4. **"Web Service"** رو انتخاب کنید
5. ریپوی GitHub خود رو انتخاب کنید

### مرحله ۳: تنظیمات
- **Name:** `3x-ui` (یا هر اسمی)
- **Runtime:** Docker
- **Port:** `2053`
- **Plan:** Free

### مرحله ۴: Environment Variables
در بخش Environment اضافه کنید:
```
XUI_USERNAME=your_username
XUI_PASSWORD=your_password
```

### مرحله ۵: Deploy
روی **"Create Web Service"** کلیک کنید.

## ⚠️ نکات مهم

### Cold Start
- پلن رایگان بعد از ۱۵ دقیقه عدم فعالیت، سرویس رو متوقف می‌کنه
- هر بار ری‌استارت ~۳۰ ثانیه طول می‌کشه

### TCP Ports
- Render از TCP پورت پشتیبانی می‌کنه
- پورت 2053 (HTTPS) و 443 در دسترسه

### Persistent Storage
- پلن رایگان حافظه پایدار نداره
- تنظیمات بعد از ری‌استارت پاک می‌شه
- برای حافظه پایدار، پلن Starter ($7/ماه) لازمه

### Security
- رمز عبور رو در Environment Variables ذخیره کنید
- هرگز رمز رو در کد نذارید

## 🔧 دسترسی به پنل
بعد از دیپلوی:
1. آدرس سرویس رو از Render dashboard بگیرید
2. به `https://your-app.onrender.com:2053` برید
3. با نام کاربری و رمز عبور لاگین کنید

## 📝 مشکل‌یابی
- اگه پنل بالا نیومد، لاگ‌ها رو در Render dashboard چک کنید
- مطمئن بشید پورت 2053 درست تنظیم شده
- اگه رمز عبور رو فراموش کردید، می‌تونید از طریق ترمینال ریستش کنید
