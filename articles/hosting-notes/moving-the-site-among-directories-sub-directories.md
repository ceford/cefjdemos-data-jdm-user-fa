<!--
{
    "source": "https://docs.joomla.org/Moving_the_site_among_directories",
    "title": "\u0627\u0646\u062a\u0642\u0627\u0644 \u067e\u0648\u0634\u0647\u0654 \u0646\u0635\u0628",
    "description": " ",
    "author": ""
}
-->

اغلب جوملا را در یک زیرپوشه نصب می‌کنید و سپس می‌خواهید آن را به پوشه‌ای
در سطح بالاتر منتقل کنید؛ در اینجا آموزش کوتاهی دربارهٔ نحوهٔ انجام این کار ارائه می‌شود.

فرض کنید جوملا را در پوشهٔ زیر نصب کرده‌اید:
public_html/tryjoomla. اکنون که از سایت راضی هستید، می‌خواهید آن را
به public_html منتقل کنید.

1. همهٔ فایل‌ها را از زیرپوشه (یعنی
    public_html/tryjoomla) به پوشهٔ سطح بالاتر (یعنی public_html) منتقل کنید.
    می‌توانید از کلاینت FTP مورد علاقهٔ خود یا کنترل‌پنلی که سرویس
    میزبانی شما ارائه می‌دهد استفاده کنید.
2. فایل configuration.php را دانلود کرده و در یک ویرایشگر متن باز کنید.
3. نام پوشهٔ tryjoomla را به‌سادگی از مسیر حذف کنید. خطوط زیر را پیدا کنید:
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/tryjoomla/administrator/logs';
    var $tmp_path = '/home/username/public_html/tryjoomla/tmp';
    var $ftp_root = 'public_html/tryjoomla';
    ```

    آن را به شکل زیر تغییر دهید:
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/administrator/logs';
    var $tmp_path = '/home/username/public_html/tmp';
    var $ftp_root = 'public_html';
    ```

    توجه: متغیر \$live_site به‌ندرت نیاز دارد مقداری داشته باشد؛ اما اگر
    هنگام نصب مقداری برای آن تعیین شده است، آن مسیر را نیز ویرایش کنید.
    ```
    var $live_site = 'http://www.example.com/tryjoomla';
    ```

    آن را به شکل زیر تغییر دهید:
    ```
    var $live_site = 'http://www.example.com';
    ```

4. فایل .htaccess سایت خود را بررسی کنید. زیرپوشه باید در آنجا نیز حذف
    شود. دستور RewriteBase باید به‌صورت توضیح (comment) درآورده شود. همچنین
    به دنبال RewriteRuleای بگردید که شامل زیرپوشهٔ قدیمی باشد.
5. بررسی کنید که هیچ دستور تغییرمسیری به زیرپوشهٔ قدیمی در کنترل‌پنل
    میزبانی شما وجود نداشته باشد.
6. اگر کش را فعال کرده‌اید، وارد بخش مدیریت شوید (که اکنون در نشانی
    `http://www.example.com/administrator` قرار دارد، نه در
    `http://www.example.com/tryjoomla/administrator`). به
    System / Cache بروید و همهٔ فایل‌های کش را حذف کنید.

*ترجمه‌شده توسط openai.com*