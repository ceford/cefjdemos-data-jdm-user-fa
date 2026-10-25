<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_CLI_Installation",
    "title": "\u0646\u0635\u0628 Joomla \u0627\u0632 \u0637\u0631\u06cc\u0642 CLI",
    "description": " ",
    "author": ""
}
-->

## مقدمه

سیستم مدیریت محتوای Joomla معمولاً از طریق رابط مرورگر وب نصب می‌شود. بااین‌حال،
کاربران باتجربه ممکن است بخواهند Joomla را با استفاده از فرمان‌ها در یک رابط
ترمینال نصب کنند. این کار امکان استقرار سریع چندین نمونه Joomla را فراهم می‌کند.

## الزامات سیستم

Joomla به PHP، یک پایگاه داده و یک وب‌سرور نیاز دارد. برای دریافت جدیدترین
اطلاعات درباره نرم‌افزارهای پشتیبانی‌شده و نسخه‌های حداقل و پیشنهادی،
لطفاً به صفحه
<a href="https://manual.joomla.org/docs/next/get-started/technical-requirements/"
rel="noreferrer noopener">الزامات فنی</a> مراجعه کنید.

نصب را می‌توان به دو روش متفاوت انجام داد:

1.  نصب دستی
2.  نصب خودکار مبتنی بر اسکریپت

## نصب دستی

نصب دستی کنترل خوبی در طول فرایند نصب فراهم می‌کند. هر مرحله در ترمینال قابل
مشاهده است و در صورت وارد کردن اطلاعات نادرست می‌توان با `Ctrl+C` آن را متوقف کرد.

### مراحلی که باید انجام شوند

1.  فایل فشرده zip یا tar بسته نصب را در وب‌سرور بارگذاری کنید.
2.  فایل zip یا tar را از حالت فشرده خارج کنید.
3.  نام پوشه از حالت فشرده خارج‌شده را تغییر دهید و آن را به مکان مناسبی در
    ریشه اسناد وب‌سرور منتقل کنید.
4.  به پوشه حاوی کد Joomla بروید و فرمان زیر را اجرا کنید:<br>
    `php installation/joomla.php install`
5.  پارامترهای موردنیاز برای نصب، مانند متن نمونه زیر، از شما درخواست خواهند شد:
```bash
php installation/joomla.php install

Install Joomla
==============

Checking system requirements...OK
Collecting configuration...

 Enter the name of your Joomla site:
 > J51
 Enter the real name of your Super User:
 > John Doe
 Set the username for your Super User account:
 > johndoe
 Set the password for your Super User account:
 >
 Enter the email address of the website Super User:
 > johndoe@example.com
 Database type. Supported: mysql, mysqli, pgsql [mysqli]:
 >
 Database host [localhost]:
 >
 Database username:
 > j4
 Database password:
 >
 Database name [joomla_db]:
 > j51
 Prefix for the database tables [u5dke_]:
 >
 Encryption for the database connection. Values: 0=None, 1=One way, 2=Two way [0]:
 >
 Relative or absolute path to the public folder []:
 >
OK
Validating DB connection...OK
Creating and populating the database...OK
Writing configuration.php and additional setup ...OK
Deleting /installation folder...OK
 [OK] Joomla has been installed
```

پس از تکمیل موفقیت‌آمیز اسکریپت، وب‌سایت جدید از طریق مرورگر وب شما قابل دسترسی است.

### یادداشت‌ها

*   به ورودی‌های خود دقت زیادی داشته باشید. امکان بازگشت به مرحله قبل در
    اسکریپت وجود ندارد. اگر ورودی نادرست باشد، باید اسکریپت متوقف شود.
*   نام سایت Joomla شما در نوار عنوان مدیر نمایش داده می‌شود؛ بنابراین آن را
    کوتاه و متمایز انتخاب کنید. این نام را می‌توان بعداً تغییر داد.
*   نام واقعی کاربر ارشد شما را می‌توان بعداً تغییر داد.
*   نام کاربری حساب کاربر ارشد خود را مشابه *admin* انتخاب نکنید. این کار
    بالقوه ناامن است، زیرا یک هکر می‌تواند آن را به‌آسانی حدس بزند.
*   گذرواژه کاربر باید ۱۲ نویسه داشته باشد.
*   نوع پایگاه داده به‌طور پیش‌فرض *mysqli* است. انواع پایگاه داده پشتیبانی‌شده
    شامل MySQL (mysql) و PostgreSQL (pgsql) و انواع سازگار مانند MariaDB هستند.
*   میزبان پایگاه داده تقریباً همیشه `localhost` است. فقط در صورتی باید یک
    نشانی IP یا نام میزبان در این قسمت وارد شود که سرور پایگاه داده مربوطه
    روی میزبان دیگری نصب شده باشد. بااین‌حال، کاربر ترمینال باید مجوز نوشتن
    در میزبان انتخاب‌شده را داشته باشد. این اطلاعات را از ارائه‌دهنده خدمات
    اینترنتی خود (ISP) دریافت خواهید کرد.
*   نام کاربری پایگاه داده معمولاً با نام کاربر ارشد متفاوت است.
*   گذرواژه پایگاه داده Joomla تقریباً همیشه با گذرواژه کاربر ارشد متفاوت است.
*   نام پایگاه داده به‌طور پیش‌فرض `joomla_db` است، اما اغلب از نام‌های دیگری
    استفاده می‌شود.
*   پیشوند جدول‌های پایگاه داده به‌صورت تصادفی از پنج نویسه انتخاب می‌شود.
    اگر پایگاه داده توسط برنامه‌های دیگر نیز استفاده شود، این مقدار برای
    جدا کردن جدول‌های Joomla از سایر جدول‌های موجود در پایگاه داده به کار می‌رود.
*   تنظیم رمزگذاری اتصال پایگاه داده به‌ندرت استفاده می‌شود. مگر اینکه
    ارائه‌دهنده خدمات اینترنتی شما توصیه دیگری کرده باشد، این مقدار را روی
    مقدار پیش‌فرض [0] باقی بگذارید.

## نصب خودکار مبتنی بر اسکریپت

نصب Joomla توسط فایل *joomla.php* کنترل می‌شود که پس از باز کردن بسته Joomla،
در زیرپوشه *installation* قرار دارد. هر زبان برنامه‌نویسی که امکان فراخوانی
و اجرای فایل‌های PHP را داشته باشد، به شما اجازه می‌دهد اسکریپتی ایجاد کنید
که آماده‌سازی‌های لازم و نصب واقعی را با استفاده از متغیرهای سفارشی خودکار کند.
فهرستی از پارامترها را می‌توان با فرمان زیر دریافت کرد:
```bash
php installation/joomla.php help install
```

در اینجا نمونه‌ای از یک اسکریپت پوسته با نام jinstall.sh آمده است که در پوشه
ریشه Joomla ایجادشده برای یک نصب ساده Joomla قرار گرفته است:
```
#!/bin/bash

php installation/joomla.php install \
--site-name=SITE-NAME \
--admin-user=ADMIN-USER \
--admin-username=ADMIN-USERNAME \
--admin-password=ADMIN-PASSWORD \
--admin-email=johndoe@example.com \
--db-type=mysqli \
--db-host=localhost \
--db-user=j51 \
--db-pass=Garbage1n0ut \
--db-name=j51 \
--db-prefix=xyz12_ \
--db-encryption=0 \
--public-folder=j51
```

با تنظیم مجوزهای آن روی 700، فراخوانی اسکریپت از خط فرمان با
`./jinstall.sh` بسیار ساده است و Joomla در چشم‌برهم‌زدنی نصب می‌شود.
می‌توان اسکریپت را برای تغییر مقادیر جای‌نگهدار ویرایش کرد، یا این مقادیر
را بعداً پس از ورود مدیر تغییر داد.

اگر از این روش استفاده می‌کنید، به یاد داشته باشید اسکریپت jinstall.sh را
حذف کنید یا برای استفاده مجدد در آینده، آن را از درخت وب خارج کنید. پوشه
installation در پایان فرایند نصب حذف می‌شود. بنابراین اجرای دوباره اسکریپت
jinstall.sh کار نخواهد کرد.
*ترجمه‌شده توسط openai.com*