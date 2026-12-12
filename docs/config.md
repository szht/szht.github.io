# تنظیمات کلی

فایل مربوطه: `hugo.yaml`

## تغییر عنوان سایت، توضیحات و ...

```yaml
title: "زهرا حسنی"

params:
  description: "پورتفولیو شخصی، بلاگ و رزومه"
  author: "زهرا حسنی"
  email: "your.email@example.com"
  github: "https://github.com/szht"
```

- `title`: نام سایت (در لوگو و تب مرورگر)
- `description`: توضیحات کوتاه
- `email` و `github`: راه‌های تماس

## تغییر ظاهر (رنگ‌ها و استایل)

فایل `static/style.css` رو ویرایش کن. متغیرهای رنگ در اول فایل قرار دارند:

```css
:root {
  --bg: #0f1117;          /* پس‌زمینه */
  --card: #1a1d27;        /* رنگ کارت‌ها */
  --text: #e8eaed;        /* رنگ متن */
  --accent: #7c5cfc;      /* رنگ اکسنت (دکمه‌ها و ...) */
}
```