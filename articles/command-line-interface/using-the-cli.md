<!--
{
    "source": "https://docs.joomla.org/J4.x:Using_the_CLI",
    "title": "\u0627\u0633\u062a\u0641\u0627\u062f\u0647 \u0627\u0632 CLI",
    "description": " ",
    "author": ""
}
-->

## رابط خط فرمان (CLI)

اگر به ترمینال سروری که وب‌سایت شما روی آن اجرا می‌شود دسترسی دارید، می‌توانید
از CLI جوملا برای انجام کارهای معمول، بدون نیاز به استفاده از اطلاعات ورود
کاربر جوملا، استفاده کنید. حتی بدون دسترسی به ترمینال، مانند برخی حساب‌های
میزبانی اشتراکی، می‌توانید با استفاده از وظایف cron، فرمان‌های CLI را اجرا کنید.
فرمان‌های CLI اغلب سریع‌تر یا راحت‌تر از معادل آن‌ها هستند که از طریق رابط
مدیریت جوملا (یا cPanel) انجام می‌شوند. پشتیبان‌گیری از سایت و آفلاین یا آنلاین
کردن سایت، نمونه‌هایی هستند که ممکن است ترجیح دهید برای آن‌ها از CLI استفاده کنید.

هسته جوملا حدود ۳۰ فرمان مفید دارد و می‌توانید با افزونه‌های اضافی، فرمان‌های
بیشتری به آن اضافه کنید. برای مثال، می‌توانید داده‌های خارجی مانند داده‌های
موقعیت جغرافیایی یا نرخ تبدیل ارز را برای یک کامپوننت سفارشی دریافت کنید.

## استفاده از CLI

CLI با فراخوانی فایل اجرایی php خط فرمان استفاده می‌شود. این فایل اغلب با فایل
اجرایی مورد استفاده وب‌سروری مانند Apache متفاوت است. اگر از یک وظیفه cron
استفاده می‌کنید، ممکن است لازم باشد مسیر کامل فایل اجرایی php را مانند زیر
ارائه دهید:

    /usr/local/bin/php /home/username/public_html/[optional subfolder]/cli/joomla.php

در غیر این صورت، هنگام استفاده از خط فرمان ترمینال، به پوشه cli جوملا بروید و
با اجرای فرمان بدون پارامتر شروع کنید:

    cd /home/username/public_html/[optional subfolder]/cli
    php joomla.php

![فهرست فرمان‌ها](../../../en/images/command-line-interface/using-the-cli/01-cli-command-list.png)

همچنین برای آشنایی با آنچه باید انتظار داشته باشید، برخی فرمان‌های راهنما را امتحان کنید:

    php joomla.php help
    php joomla.php list
    php joomla.php help cache:clean
    php joomla.php help config:get

هر یک از توضیحات راهنما و رشته‌های نحوه استفاده، در فایل‌های کتابخانه Console
یا افزونه‌های شخص ثالث به‌صورت hard-code ثبت شده‌اند.

برخی فرمان‌های ساده عملیاتی را امتحان کنید:

    php joomla.php config:get debug
    php joomla.php cache:clean
    php joomla.php site:down
    php joomla.php site:up

## گزینه‌ها

اگر فرمان‌ها را از یک cron فراخوانی می‌کنید، ممکن است نخواهید هیچ خروجی‌ای ببینید:

    php joomla.php -q cache:clean

توجه داشته باشید که گزینه‌ها می‌توانند از فاصله یا علامت = استفاده کنند، اما متغیرها
باید از علامت = استفاده کنند:

    php joomla.php session:gc --application administrator
    php joomla.php session:gc --application=administrator

    php joomla.php config:set debug=true

## فرمان‌ها

توضیحی کوتاه درباره هر یک از فرمان‌های هسته.

### کش

ورودی‌های منقضی‌شده را از کش سیستم پاک کنید:

    php joomla.php cache:clean --help
    php joomla.php cache:clean

![خروجی پاک‌سازی کش](../../../en/images/command-line-interface/using-the-cli/02-cli-cache-clean.png)

php joomla.php cache:clean expired

![خروجی پاک‌سازی کش منقضی‌شده](../../../en/images/command-line-interface/using-the-cli/03-cli-cache-clean-expired.png)

### پیکربندی

یک متغیر پیکربندی، یکی از متغیرهای موجود در configuration.php، یا یک گروه از
متغیرها را دریافت یا تنظیم کنید. گروه‌های معتبر عبارت‌اند از db، session،
mail،

    php joomla.php config:get debug --help
    php joomla.php config:get debug

![خروجی دریافت اشکال‌زدایی پیکربندی](../../../en/images/command-line-interface/using-the-cli/04-cli-get-debug.png)

php joomla.php config:set debug=true

![خروجی تنظیم اشکال‌زدایی پیکربندی](../../../en/images/command-line-interface/using-the-cli/05-cli-set-debug.png)

php joomla.php config:get --group session

![خروجی دریافت گروه نشست پیکربندی](../../../en/images/command-line-interface/using-the-cli/06-cli-config-get-group-session.png)

### هسته

وجود به‌روزرسانی‌ها را بررسی کنید یا جوملا را به‌روزرسانی کنید.

    php joomla.php core:check-updates --help
    php joomla.php core:check-updates

![خروجی بررسی به‌روزرسانی‌های هسته](../../../en/images/command-line-interface/using-the-cli/07-cli-check-updates.png)

php joomla.php core:update --help
    php joomla.php core:update

![خروجی به‌روزرسانی هسته](../../../en/images/command-line-interface/using-the-cli/08-cli-core-update.png)

### پایگاه داده

پایگاه داده را صادر یا وارد کنید. می‌توانید همه جدول‌ها یا یک جدول انتخاب‌شده را
صادر یا وارد کنید. از این قابلیت برای وارد کردن همه جدول‌های یک سایت چندزبانه
استفاده نکنید. مشکلی وجود دارد که ممکن است باعث شود جست‌وجوی هوشمند به‌طور کامل
کار نکند.

    php joomla.php database:export --help
    php joomla.php database:export --table f4rc2_banners --folder /home/username/tmp/mydb (one table)
    php joomla.php database:export --folder /home/username/tmp/mydb (all tables)

    php joomla.php database:import --help
    php joomla.php database:import --table /home/username/tmp/mydb/f4rc2_banners (one table)
    [ERROR] The /home/username/tmp/mydb/f4rc2_banners.xml file does not exist.
    php joomla.php database:import --folder /home/username/tmp/mydb (all tables in this folder)

### افزونه

افزونه‌ها را فهرست، کشف، نصب یا حذف می‌کند.

    php joomla.php extension:list --help
    php joomla.php extension:list
    php joomla.php extension:list --type component
    php joomla.php extension:list --type file
    php joomla.php extension:list --type language
    php joomla.php extension:list --type library
    php joomla.php extension:list --type module
    php joomla.php extension:list --type package
    php joomla.php extension:list --type plugin
    php joomla.php extension:list --type template

    php joomla.php extension:discover --help
    php joomla.php extension:discover
    php joomla.php extension:discover:list
    php joomla.php extension:discover:install --eid=

    php joomla.php extension:install --help
    php joomla.php extension:install --path=
    php joomla.php extension:install --url=

    php joomla.php extension:remove --help
    php joomla.php extension:remove

### جست‌وجوگر

نمایه را پاک‌سازی و بازسازی می‌کند (فیلترهای جست‌وجو حفظ می‌شوند).

    php joomla.php finder:index --help
    php joomla.php finder:index
    php joomla.php finder:index purge

![خروجی پاک‌سازی نمایه جست‌وجوگر](../../../en/images/command-line-interface/using-the-cli/09-cli-finder-index-purge.png)

### زمان‌بندی‌کننده

کارهای زمان‌بندی‌شده را فهرست می‌کند، وضعیت آن‌ها را تغییر می‌دهد یا اجرا می‌کند.

    php joomla.php scheduler:list --help
    php joomla.php scheduler:list

    php joomla.php scheduler:state --help
    php joomla.php scheduler:state (اعلان تعاملی برای شناسه کار)

    php joomla.php scheduler:run --help
    php joomla.php scheduler:run --id ID
    php joomla.php scheduler:run --all

### نشست

جمع‌آوری زباله نشست را انجام می‌دهد.

    php joomla.php session:gc --help
    php joomla.php session:gc
    php joomla.php session:gc --application administrator

    php joomla.php session:metadata:gc --help
    php joomla.php session:metadata:gc

### سایت

سایت را آفلاین یا آنلاین می‌کند.

    php joomla.php site:down --help
    php joomla.php site:down

    php joomla.php site:up --help
    php joomla.php site:up

### به‌روزرسانی

به‌روزرسانی‌های معلق افزونه‌ها را بررسی می‌کند. فایل‌های قدیمی‌ای را که
باید هنگام به‌روزرسانی جوملا حذف می‌شدند، حذف می‌کند.

    php joomla.php update:extensions:check --help
    php joomla.php update:extensions:check

    php joomla.php update:joomla:remove-old-files --help
    php joomla.php update:joomla:remove-old-files

![خروجی حذف فایل‌های قدیمی جوملا در به‌روزرسانی](../../../en/images/command-line-interface/using-the-cli/10-cli-update-remove-old-files.png)

### کاربر

کاربران را فهرست و مدیریت می‌کند.

    php joomla.php user:list --help
    php joomla.php user:list

    php joomla.php user:add --help
    php joomla.php user:add --username cinderella --name Cinderella --email cinders@localhost --usergroup Manager (اعلان برای گذرواژه)
    php joomla.php user:add (اعلان برای ورود داده‌ها)

![خروجی افزودن کاربر با اعلان‌ها](../../../en/images/command-line-interface/using-the-cli/11-cli-add-user.png)

php joomla.php user:addtogroup --help
    php joomla.php user:addtogroup (اعلان برای ورود داده‌ها)
    php joomla.php user:addtogroup --usernam=cinderella --group=Manager

    php joomla.php user:removefromgroup --help
    php joomla.php user:removefromgroup (اعلان برای ورود داده‌ها)
    php joomla.php user:removefromgroup --usernam=cinderella --group=Manager

    php joomla.php user:reset-password --help
    php joomla.php user:reset-password (اعلان برای ورود داده‌ها)
    php joomla.php user:reset-password --username=cinderella (اعلان برای گذرواژه)

    php joomla.php user:delete --help
    php joomla.php user:delete (اعلان برای نام کاربری)
    php joomla.php user:delete --username=cinderella (اعلان برای تأیید - برای تأیید y را وارد کنید)

*ترجمه‌شده توسط openai.com*