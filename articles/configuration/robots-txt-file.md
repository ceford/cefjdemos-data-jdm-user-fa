<!--
{
    "source": "https://docs.joomla.org/Robots.txt_file",
    "title": "\u0641\u0627\u06cc\u0644 robots.txt",
    "description": " ",
    "author": ""
}
-->

## درباره ربات‌ها

ربات‌های وب که با نام‌های خزنده، وب‌پیمایان یا عنکبوت‌ها نیز شناخته می‌شوند،
برنامه‌هایی هستند که به‌طور خودکار در وب پیمایش می‌کنند. موتورهای جست‌وجو،
از میان کاربردهای متعدد آن‌ها، برای نمایه‌سازی محتوای وب از این ربات‌ها
استفاده می‌کنند.

فایل robots.txt پروتکل [ممانعت از دسترسی ربات‌ها](https://en.wikipedia.org/wiki/Robots_exclusion_standard)
را پیاده‌سازی می‌کند که به مدیر وب‌سایت اجازه می‌دهد مشخص کند کدام بخش‌های
سایت نباید توسط عامل‌های کاربری ربات‌های خاص بررسی شوند. برای مثال، دسترسی
به محتوای صفحات عمومی معمولاً مجاز است، اما دسترسی به دایرکتوری‌های cgi،
خصوصی و موقتی که نباید صفحات آن‌ها نمایه‌سازی شوند، اغلب غیرمجاز است.

## محل قرار دادن فایل *robots.txt*

یک فایل استاندارد *robots.txt* در ریشه جوملای شما قرار دارد. فایل
*robots.txt* باید در ریشه دامنه یا زیردامنه قرار داشته باشد و نام آن باید
`robots.txt` باشد.

### جوملا در یک زیردایرکتوری

فایل robots.txt واقع در یک زیردایرکتوری معتبر نیست. ربات‌ها فقط این فایل را
در ریشه دامنه بررسی می‌کنند. اگر سایت جوملا درون زیردایرکتوری‌ای مانند
*example.com/joomla/* نصب شده باشد، فایل *robots.txt* **باید** به ریشه سایت،
یعنی *example.com/robots.txt*، منتقل شود.

**نکته:** در فایل robots.txt، نام زیردایرکتوری **باید** پیشوند همه مسیرهای
غیرمجاز جوملا باشد. برای مثال، قانون عدم دسترسی برای دایرکتوری `/administrator/`
**باید** به شکل `Disallow: /joomla/administrator/` تغییر کند.

## محتوای *robots.txt* جوملا

این محتوای یک [فایل استاندارد robots.txt جوملا](https://raw.githubusercontent.com/joomla/joomla-cms/refs/heads/5.2-dev/robots.txt.dist) است:

```
# If the Joomla site is installed within a folder
# eg www.example.com/joomla/ then the robots.txt file
# MUST be moved to the site root
# eg www.example.com/robots.txt
# AND the joomla folder name MUST be prefixed to all of the
# paths.
# eg the Disallow rule for the /administrator/ folder MUST
# be changed to read
# Disallow: /joomla/administrator/
#
# For more information about the robots.txt standard, see:
# https://www.robotstxt.org/orig.html

User-agent: *
Disallow: /administrator/
Disallow: /api/
Disallow: /bin/
Disallow: /cache/
Disallow: /cli/
Disallow: /components/
Disallow: /includes/
Disallow: /installation/
Disallow: /language/
Disallow: /layouts/
Disallow: /libraries/
Disallow: /logs/
Disallow: /modules/
Disallow: /plugins/
Disallow: /tmp/
```

## ممانعت از دسترسی ربات‌ها

با افزودن یک قانون Disallow به فایل *robots.txt* می‌توانید دایرکتوری‌ها را
از دسترس خارج کنید یا مانع دسترسی ربات‌ها به سایت خود شوید. برای مثال،
برای جلوگیری از بازدید هر رباتی از دایرکتوری */tmp*، این قانون را اضافه کنید:

    Disallow: /tmp/

همچنین ببینید:

- [مسدود کردن دسترسی به محتوای شما](https://support.google.com/webmasters/topic/4598466?hl=en&amp;ref_topic=9427949)
  در مرکز راهنمای Google.

## بررسی نحو

برای بررسی نحو می‌توانید از یک اعتبارسنج برای فایل‌های *robots.txt* استفاده
کنید. یکی از موارد زیر را امتحان کنید:

- [*robots.txt* خود را با ابزار تست robots.txt آزمایش کنید](https://support.google.com/webmasters/answer/6062598) در Google.
- [بررسی‌کننده *robots.txt*](http://www.searchenginepromotionhelp.com/m/robots-text-tester/robots-checker.php) از Search Engine Promotion Help.

### اطلاعات عمومی

- [صفحات ربات‌های وب](http://www.robotstxt.org/) وب‌سایت اصلی درباره *robots.txt* است.
- [استاندارد ممانعت از دسترسی ربات‌ها](http://www.robotstxt.org/orig.html) استاندارد اصلی است.
- [مشخصات برچسب متای Robots، ویژگی data-nosnippet و X-Robots-Tag](https://developers.google.com/search/docs/advanced/robots/robots_meta_tag)

*ترجمه‌شده توسط openai.com*

