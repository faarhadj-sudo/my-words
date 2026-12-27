# My words — Android APK Build Package

این بسته شامل تمام فایل‌های لازم برای تبدیل اپلیکیشن **My words** به فایل نصبی اندروید (**`My-words.apk`**) از طریق **GitHub Actions** است (بدون نیاز به نصب Android Studio روی کامپیوتر).

## مراحل ساخت APK در گیت‌هاب (فقط ۳ دقیقه)

1. فایل `my-words-apk-github.zip` را از حالت فشرده خارج (Extract) کنید.
2. وارد حساب [GitHub](https://github.com) خود شوید و یک مخزن (Repository) جدید بسازید (مثلاً با نام `my-words`).
3. همه‌ی فایل‌ها و پوشه‌ها (شامل پوشه‌ی مخفی `.github/workflows/build-apk.yml`، پوشه‌ی `www`، پوشه‌ی `resources` و فایل‌های `package.json` و `capacitor.config.json`) را داخل مخزن آپلود یا Push کنید.
4. در صفحه‌ی مخزن گیت‌هاب، وارد تب **Actions** شوید.
5. روی ورک‌فلوی **Build My words Android APK** کلیک کنید (خودکار با اولین Push شروع می‌شود؛ اگر نشد دکمه‌ی **Run workflow** را بزنید).
6. حدود ۲ تا ۳ دقیقه صبر کنید تا تیک سبز ✅ نمایش داده شود.
7. پایین همان صفحه در بخش **Artifacts** روی **`My-words-APK`** کلیک کنید تا فایل `My-words.apk` دانلود شود و مستقیم روی گوشی اندرویدی خود نصب کنید!
