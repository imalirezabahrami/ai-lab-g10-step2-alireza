# فایل‌های خام Goodbooks-10k

راهنمای خلاصه‌شده از [Goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k)، اثر Zygmunt Zajac، با مجوز [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

| فایل | محتوا |
|---|---|
| `ratings.csv` | شناسه کاربر، شناسه کتاب و امتیاز ۱ تا ۵ |
| `books.csv` | عنوان، نویسنده، سال انتشار و شناسه‌های کتاب |
| `book_tags.csv` | شناسه کتاب در Goodreads، شناسه برچسب و تعداد دفعات استفاده |
| `tags.csv` | شناسه و نام هر برچسب |
| `to_read.csv` | کتاب‌هایی که هر کاربر برای مطالعه بعدی انتخاب کرده است |

کلید مشترک امتیازها، فهرست مطالعه و مشخصات کتاب `book_id` است. برای اتصال برچسب‌ها به کتاب از `goodreads_book_id` و برای پیدا کردن نام برچسب از `tag_id` استفاده می‌شود. ستون `work_id` شناسه اثر در Goodreads است.
