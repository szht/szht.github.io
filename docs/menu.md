# منوی سایت

فایل مربوطه: `hugo.yaml`

## اضافه / حذف / تغییر منو

بخش `menu` در فایل `hugo.yaml` رو پیدا کن:

```yaml
menu:
  main:
    - name: "خانه"
      url: "/"
      weight: 1
    - name: "درباره من"
      url: "/about/"
      weight: 2
    - name: "پروژه‌ها"
      url: "/projects/"
      weight: 3
    - name: "بلاگ"
      url: "/blog/"
      weight: 4
    - name: "CV"
      url: "/cv/"
      weight: 5
```

- `name`: متنی که در منو نمایش داده می‌شود
- `url`: آدرس صفحه
- `weight`: ترتیب نمایش (عدد کوچک‌تر = اول‌تر)

برای حذف یه آیتم، همان خط رو پاک کن. برای اضافه کردن، یه آیتم جدید مشابه بقیه اضافه کن.