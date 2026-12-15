# گام دوم | آماده‌سازی داده‌ها

علیرضا بهرامی | گروه ۱۰

دو فایل `books.csv` و `ratings.csv` از مجموعه [Goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k) برای اجرای برنامه لازم‌اند. فایل‌های خام در پوشه `data/raw/` قرار می‌گیرند. برای پردازش برچسب‌ها، هر دو فایل `book_tags.csv` و `tags.csv` لازم‌اند. فایل `to_read.csv` اختیاری است.

## اجرا از پوشه اصلی پروژه

```bash
python -m pip install -r requirements.txt
python src/prepare_data.py
```

برای نصب با Conda هم می‌توان از `environment.yml` استفاده کرد. خروجی‌ها در `data/processed/` ذخیره می‌شوند. فایل‌های حجیم در مخزن نیستند و با اجرای برنامه ساخته می‌شوند. جزئیات پاک‌سازی و آمار نهایی در `report_step2.md` آمده است.
