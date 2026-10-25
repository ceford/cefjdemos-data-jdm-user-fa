<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla_on_a_Raspberry_Pi",
    "title": "\u0646\u0635\u0628 \u0631\u0632\u0628\u0631\u06cc \u067e\u0627\u06cc",
    "description": " ",
    "author": ""
}
-->

## پیشگفتار

**توجه: این سند هنوز کامل و به‌طور کامل آزمایش نشده است.**

<a href="https://www.raspberrypi.org/"
rel="nofollow noreferrer noopener">رزبری پای</a> یک
رایانهٔ کوچک تک‌بردی است که در ابتدا برای ترویج آموزش علوم پایهٔ
رایانه در مدارس و کشورهای در حال توسعه ساخته شد.
به‌دلیل انعطاف‌پذیری آن، بسیار محبوب شده و به‌عنوان پخش‌کنندهٔ رسانه،
سرور کوچک مستقل و غیره استفاده می‌شود. می‌توانید از آن به‌عنوان
وب‌سرور استفاده کنید و جوملا! را روی آن نصب کنید. این صفحه نحوهٔ راه‌اندازی
وب‌سایت جوملا! روی رزبری پای را نشان می‌دهد.

## سخت‌افزار

- **رزبری پای نسخهٔ ۳ مدل B** - مدل‌های مختلفی از
  رزبری پای وجود دارد. می‌توانید از بیشتر مدل‌هایی که درگاه اترنت دارند
  (انواع مدل B) استفاده کنید. بااین‌حال برای عملکرد بهتر، از جدیدترین نسخه
  با بیشترین حافظهٔ RAM استفاده خواهیم کرد.
- **کارت micro SD** - برای سیستم‌عامل + وب‌سرور + جوملا.
  (رزبری پای نسخهٔ ۳ مدل B از micro SD استفاده می‌کند؛ نسخه‌های دیگر ممکن است
  از کارت‌های SD معمولی استفاده کنند)
- **آداپتور ۵ ولت (۱ آمپر)** - برای تأمین برق رزبری پای، باید
  برق شهر (۲۳۰ یا ۱۱۰ ولت) را به ۵ ولت تبدیل کنید. رزبری پای
  به حدود ۱ آمپر نیاز دارد و اگر دستگاه‌های USB به آن متصل کنید، ممکن است
  به جریان بیشتری نیاز داشته باشد.
- **کابل اترنت استاندارد** - برای اتصال RPi به شبکهٔ محلی
  / روتر / اینترنت.

## نصب سیستم‌عامل

سیستم‌عامل Raspbian نسخه‌ای از لینوکس دبیان است که به‌طور ویژه
برای رزبری پای کامپایل شده است. دو نسخه از
<a href="https://www.raspberrypi.com/software/"
rel="nofollow noreferrer noopener">Raspbian</a> در دسترس است: **Raspbian
Jessie with Pixel Lite** (نسخه‌ای با میزکار PIXEL مبتنی بر دبیان
Jessie) و **Raspbian Jessie Lite** (نسخهٔ حداقلی مبتنی بر دبیان
Jessie). ازآنجاکه از رزبری پای به‌عنوان وب‌سرور جوملا استفاده می‌کنیم،
به رابط کاربری گرافیکی نیاز نخواهیم داشت.

<a href="https://www.raspberrypi.org/downloads/raspbian/"
rel="nofollow noreferrer noopener">Raspbian Jessie Lite</a> را **بارگیری**
کنید و فایل بارگیری‌شده، برای مثال **2016-09-23-raspbian-jessie-lite.zip** (306
MB) را به **2016-09-23-raspbian-jessie-lite.img** (1.4 GB) از حالت فشرده خارج کنید.

اکنون باید فایل .img را روی کارت SD (یا micro SD) کپی کنیم. می‌توانید از
ابزاری با رابط گرافیکی مانند
<a href="https://unetbootin.github.io/"
rel="nofollow noreferrer noopener">UNetbootin</a> (برای
Windows، Mac OS X و Linux) استفاده کنید یا این کار را از خط فرمان انجام دهید).

هنگام نوشتن تصویر دیسک *.img* روی دیسکی دیگر **احتیاط کنید**. اگر
دیسک مقصد نادرستی را مشخص کنید، آن دیسک را با فایل *.img* بازنویسی
خواهید کرد و دیسک غیرقابل‌استفاده می‌شود که در نتیجه به از دست رفتن داده‌ها
منجر خواهد شد.

### ویندوز

در یک پایانه (CMD) بررسی کنید کدام دستگاه متناظر با کارت SD است و
کاری مشابه زیر انجام دهید:

```
    dd bs=1M if=c:\temp\2016-09-23-raspbian-jessie-lite.img od=[the device of your SD Card]
```

همچنین <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/windows.md"
rel="nofollow noreferrer noopener">نصب تصاویر سیستم‌عامل
با استفاده از ویندوز</a> را ببینید.

### Apple OSX

بررسی کنید کدام دستگاه برای کارت SD شما استفاده می‌شود. در مورد ما *disk1s1*
است و در Terminal این کار را انجام می‌دهیم:

```
    sudo dd bs=1M if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/disk1s1
```

همچنین <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/mac.md"
rel="nofollow noreferrer noopener">نصب تصاویر سیستم‌عامل روی
MacOS</a> را ببینید.

### لینوکس

یک کارت‌خوان SD را به‌همراه کارت SD (یا micro SD) به رایانه متصل می‌کنیم. با
*dmesg* می‌توانیم نام دستگاه کارت SD را پیدا کنیم. در مورد ما dmesg
چیزی شبیه `[xxxxxx.xxxxxxx]  sdd: sdd1 sdd2` نشان می‌دهد؛ یعنی یک
کارت SD با ۲ پارتیشن داریم. تصویر Raspbian را روی یک پارتیشن ننویسید، بلکه
روی کل دیسک **sdd** بنویسید.

برای نوشتن یک فایل ورودی (*if*) در یک
فایل خروجی (*of*) با استفاده از اندازهٔ بلوک مشخص (*bs*)، از *dd*
(«تخلیهٔ دیسک») استفاده خواهیم کرد.

**احتیاط کنید**: *dd* بدون هیچ هشداری روی یک دستگاه می‌نویسد.
دوباره بررسی کنید که روی دستگاه درست می‌نویسید! اگر روی دیسک اشتباه
بنویسید، دستور *dd* را همیشه به‌عنوان «نابودگر دیسک» به یاد خواهید سپرد.

```bash
    sudo dd if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/sdd bs=4M
```

همچنین <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/linux.md"
rel="nofollow noreferrer noopener">نصب تصاویر سیستم‌عامل روی
لینوکس</a> را ببینید.

**هشدار برای نسخهٔ Raspbian Stretch** : برای فعال بودن
سرور SSH از زمان راه‌اندازی، باید یک فایل خالی با نام *ssh* در پارتیشن ریشه ایجاد کنید.

## اتصال رزبری پای به شبکه محلی

وقتی سیستم‌عامل رزبین را روی کارت SD نصب کردیم، اقدامات زیر را انجام
می‌دهیم:

- کارت micro SD را در شکاف کارت SD روی رزبری پای قرار می‌دهیم.
- یک کابل اترنت را به رزبری پای و شبکه محلی وصل می‌کنیم (آن را به
  روترمان متصل می‌کنیم).
- منبع تغذیه ۵ ولت را به رزبری پای وصل می‌کنیم.

راه‌اندازی رزبری پای تقریباً ۳۰ ثانیه طول می‌کشد. باید آدرس IP را پیدا
کنیم تا با استفاده از SSH به آن متصل شویم. برای این کار می‌توانیم از
روش‌های مختلفی استفاده کنیم:

- وارد رابط وب روتر خود شویم و دستگاه‌های متصل را بررسی کنیم؛
- از یک تلفن همراه متصل به روتر وای‌فای، با استفاده از برنامه اسکن شبکه‌ای
  به نام **Fing Overlook** استفاده کنیم؛
- از فرمانی مانند **nmap** استفاده کنیم. با فرض اینکه رایانه ما آدرس IP
  **192.168.0**.25 را دارد، می‌توانیم با انجام مراحل زیر همه دستگاه‌های
  دیگر را در همان محدوده شبکه پیدا کنیم:
```
    sudo nmap -sP 192.168.0/24
```

که ممکن است جزئیات زیر را نمایش دهد:

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-10-22 17:42 CEST
    Nmap scan report for 192.168.0.35
    Host is up (0.00042s latency).
    MAC Address: 42:42:42:42:42:42 (Raspberry Pi Foundation)

برای ورود به رزبری پای، از فرمان **ssh** استفاده می‌کنیم.

```
    ssh pi@192.168.0.35
```

اولین باری که به آن متصل می‌شوید، چیزی شبیه این نمایش داده می‌شود:

    The authenticity of host '192.168.0.35 (192.168.0.35)' can't be established.
    ECDSA key fingerprint is 42:42:42:42:42:42:42:42:42:42:42:42:42:42:42:42.
    Are you sure you want to continue connecting (yes/no)?

**بله** را انتخاب می‌کنیم

    Warning: Permanently added 192.168.0.35 (ECDSA) to the list of known hosts.
    pi@192.168.0.35's password:

و از *رمز عبور پیش‌فرض*: *raspberry* استفاده می‌کنیم که پس از ورود
موفقیت‌آمیز، موارد زیر را نمایش می‌دهد:

    The programs included with the Debian GNU/Linux system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
    permitted by applicable law.
    pi@raspberrypi:~ $

می‌توانیم رزبری پای را با استفاده از یک رابط متنی، از طریق فرمان زیر
پیکربندی کنیم:

    sudo raspi-config

### ابزار پیکربندی نرم‌افزاری رزبری پای (raspi-config)

با این ابزار پیکربندی، فقط تنظیمات زیر را تغییر می‌دهیم.

#### ۱ گسترش سیستم فایل

به‌طور پیش‌فرض، فضای دیسک روی کارت SD با اندازه فایل ‎.img‎ یک‌گیگابایتی
که برای ایجاد کارت SD رزبری پای خود استفاده کرده‌اید، برابر است. با
استفاده از این گزینه می‌توانید از باقی‌مانده فضای دیسک استفاده کنید.

#### ۲ تغییر رمز عبور کاربر

به دلایل امنیتی بهتر است **رمز عبور پیش‌فرض**
"raspberry" را در اسرع وقت **تغییر دهید**.

#### ۳ گزینه‌های راه‌اندازی

می‌خواهیم رزبری پای کنسول متنی را راه‌اندازی کند

##### B2 ورود خودکار به کنسول، کنسول متنی، ورود خودکار با کاربر «pi»

#### ۹ گزینه‌های پیشرفته

##### A3 تقسیم حافظه

از آنجا که رزبری پای را به‌عنوان سروری بدون نمایشگر و بدون اتصال به
مانیتور استفاده خواهیم کرد، می‌توانیم حافظه استفاده‌شده برای GPU را از
۶۴ به **۱۶** کاهش دهیم.

#### ۵ گزینه‌های بین‌المللی‌سازی

##### I2 تغییر منطقه زمانی

منطقه زمانی را به منطقه زمانی خودمان تغییر می‌دهیم (برای مثال،
Europe/Amsterdam)

پس از اعمال همه تغییرات، رزبری پای را راه‌اندازی مجدد می‌کنیم و دوباره
با رمز عبور جدید خود وارد می‌شویم.

    ssh pi@192.168.0.35

اکنون زمان نصب سایر موارد فرا رسیده است.

## به‌روزرسانی نرم‌افزار

پیش از نصب هر چیز دیگری، اقدامات زیر را انجام می‌دهیم:

- فهرست نسخه‌های نرم‌افزار را از همه مخزن‌های خارجی **به‌روزرسانی**
  می‌کنیم
    sudo apt-get update

- همه نرم‌افزارهای نصب‌شده را **ارتقا** می‌دهیم
    sudo apt-get upgrade

**به‌روزرسانی فهرست نسخه‌ها و ارتقای همه نرم‌افزارها کاری است که باید
به‌طور منظم انجام شود.**

## وب‌سرور Nginx

یک جایگزین سریع و سبک برای وب‌سرور آپاچی، وب‌سرور **Nginx** است که
محبوبیت آن روزبه‌روز بیشتر می‌شود.

### نصب Nginx

nginx و همه وابستگی‌های آن (یعنی نرم‌افزارهایی که nginx برای کار کردن
به آن‌ها نیاز دارد) را با دستور زیر نصب می‌کنیم:

    sudo apt-get install nginx

پیامی مشابه پیام زیر دریافت خواهیم کرد:

    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    The following extra packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx-common nginx-full
    Suggested packages:
     libgd-tools fcgiwrap nginx-doc ssl-cert
    The following NEW packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx nginx-common nginx-full
    0 upgraded, 12 newly installed, 0 to remove and 0 not upgraded.
    Need to get 3,550 kB of archives.
    After this operation, 8,666 kB of additional disk space will be used.
    Do you want to continue? [Y/n] y

با انتخاب گزینهٔ «y»، nginx و همهٔ بسته‌های موردنیاز نصب خواهند شد.

می‌توانید نصب را با استفاده از یک مرورگر بررسی کنید. به نشانی IP
رزبری پای خود بروید؛ در مورد ما این نشانی
<a href="http://192.168.0.35/"
rel="nofollow noreferrer noopener">http://192.168.0.35/</a> است. باید
پیامی مشابه پیام زیر ببینیم:

    Welcome to nginx on Debian!
    If you see this page, the nginx web server is successfully installed and working on Debian. Further configuration is required.
    For online documentation and support please refer to nginx.org
    Please use the reportbug tool to report bugs in the nginx package with Debian.
    However, check existing bug reports before reporting a  new bug.
    Thank you for using debian and nginx.

#### راه‌اندازی و متوقف کردن Nginx

پس از نصب، Nginx به‌صورت خودکار راه‌اندازی خواهد شد. می‌توانید:

- توقف Nginx: sudo service nginx stop
- راه‌اندازی Nginx: sudo service nginx start
- راه‌اندازی مجدد Nginx: sudo service nginx restart

### پیکربندی Nginx

#### پیکربندی سراسری Nginx

در پیکربندی سراسری Nginx می‌توانیم کش پیش‌فرض و موارد دیگر را
تنظیم کنیم. رزبری پای ۳ از پردازندهٔ ARM Cortex-A53 با فرکانس ۱٫۲
گیگاهرتز و **چهار هسته** استفاده می‌کند. اگر نسخهٔ قدیمی‌تری با هسته‌های
پردازشی کمتر دارید، باید از دستور زیر استفاده کنید:

    sudo nano /etc/nginx/nginx.conf

تا مقدار «worker_processes» را متناسب با تعداد پردازنده‌های دستگاه خود
تغییر دهید. این مقدار به‌صورت پیش‌فرض به شکل زیر تنظیم شده است:

    worker_processes 4;

بنابراین برای رزبری پای ۳ نیازی به تغییر آن ندارید.

پس از تغییر پیکربندی Nginx یا پیکربندی دامنهٔ مجازی، باید دستور زیر را
اجرا کنید:

    sudo nginx reload

تا تغییرات اعمال شوند.

#### دامنه‌های مجازی

با استفاده از دامنه‌های مجازی می‌توان چندین وب‌سایت جوملا را روی یک
سرور اجرا کرد.

هر وب‌سایت را در پوشه‌ای جداگانه در ریشهٔ وب پیش‌فرض ‎/var/www/‎ قرار
دهید؛ برای مثال:

- /var/www/example.com/
- /var/www/voorbeeld.nl/
    sudo mkdir /var/www/example.com
    sudo mkdir /var/www/voorbeeld.nl

برای هر سایت، یک دامنهٔ مجازی ایجاد می‌کنیم که اساساً یک فایل متنی
حاوی اطلاعات اختصاصی دامنه است:

- /etc/nginx/sites-available/example.com
    server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;

    access_log /var/log/nginx/example.com.access_log;
    error_log /var/log/nginx/example.com.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

- /etc/nginx/sites-available/voorbeeld.nl
    server {
    listen 80;
    server_name voorbeeld.nl www.voorbeeld.nl;
    root /var/www/voorbeeld.nl;

    access_log /var/log/nginx/voorbeeld.nl.access_log;
    error_log /var/log/nginx/voorbeeld.nl.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

برای فعال کردن هر سایت، از ‎/etc/nginx/sites-enabled/‎ به دامنهٔ مجازی
موجود در «sites-available» پیوند ایجاد می‌کنیم. برای هر دامنهٔ مجازی،
یک پیوند نمادین ایجاد می‌کنیم:

    sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com
    sudo ln -s /etc/nginx/sites-available/voorbeeld.nl /etc/nginx/sites-enabled/voorbeeld.nl

برای اعمال پیکربندی این دامنهٔ مجازی، دستور زیر را اجرا می‌کنیم:

    sudo nginx reload

و اگر همه‌چیز به‌درستی پیکربندی شده باشد، پاسخ زیر نمایش داده خواهد شد:

    Reloading nginx configuration: nginx.

## پایگاه داده

می‌توانیم MariaDB یا MySQL را نصب کنیم؛ جوملا با هر دو کار می‌کند. بیایید
MariaDB را با دستور زیر نصب کنیم:

    sudo apt-get install mariadb-server

در طول نصب، باید یک گذرواژه برای کاربر **root** اضافه کنید.
بیایید یک **گذرواژهٔ پایگاه داده** ایجاد کنیم؛ برای مثال
**correcthorsebatterystaple**.

در نهایت، با حذف حساب‌های root که از خارج میزبان محلی قابل دسترسی هستند،
حساب‌های کاربران ناشناس و پایگاه دادهٔ آزمایشی، امنیت نصب MariaDB خود را
بهبود می‌دهیم. این کار را می‌توانیم با دستور زیر انجام دهیم:

    mysql_secure_installation

## PHP

برای PHP، **php-fpm** (مدیر پردازش FastCGI) را نصب می‌کنیم که
به‌صورت یک daemon اجرا می‌شود و درخواست‌های Fast/CGI را دریافت می‌کند. علاوه بر این،
**php5-mysql** را نصب می‌کنیم که ماژولی برای اتصال به پایگاه داده MySQL
مستقیماً از اسکریپت‌های PHP است.

نسخه جدیدتر php7 باید با دستور زیر نصب شود:

    sudo apt-get install php-fpm php-mysql

اکنون باید به Nginx اطلاع دهیم که برای فایل‌های ‎.php از php-fpm استفاده کند.
چند خط به دامنه‌های مجازی خود اضافه می‌کنیم:

    sudo nano /etc/nginx/sites-available/example.com

اضافه کنید:

    location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
    fastcgi_index index.php;
    include fastcgi_params;
    }

با ایجاد فایل PHP زیر آن را آزمایش کنید:

    sudo nano /var/www/example.com/test.php

با استفاده از مرورگر بررسی می‌کنیم که آیا صفحه پیکربندی PHP را در نشانی زیر
مشاهده می‌کنیم یا خیر:
<a href="http://192.168.0.35/example.com/test.php"
rel="nofollow noreferrer noopener">http://192.168.0.35/example.com/test.php</a>

## جوملا!

- در دست اقدام
```
    sudo wget https://github.com/joomla/joomla-cms/releases/download/3.6.3/Joomla_3.6.3-Stable-Full_Package.zip
    sudo unzip -x Joomla_3.6.3-Stable-Full_Package.zip
```

## اتصال Raspberry Pi به اینترنت

می‌خواهیم کاربران اینترنت بتوانند از وب‌سایت جوملای ما
روی Raspberry Pi بازدید کنند. برای انجام این کار باید **روتر اینترنت خود را پیکربندی کنیم**
تا همه **ترافیک ورودی** روی پورت ۸۰ را **به Raspberry Pi ما** هدایت کند.

با استفاده از مرورگر وب خود به رابط وب روتر متصل شوید. روتر معمولاً در اولین
شماره از محدوده IP شما قرار دارد؛ در مورد ما، در 192.168.0.1. در روتر خود
**Port Forwarding** را پیکربندی می‌کنیم:

- نشانی IP خارجی: 0.0.0.0
- پورت شروع خارجی: 80
- پورت پایان خارجی: 80
- نشانی IP داخلی: 192.168.0.35 ( = Raspberry Pi ما)
- پورت شروع داخلی: 80
- پورت پایان داخلی: 80
- پروتکل: TCP

مطمئن شوید که این گزینه فعال باشد.

اگر همه‌چیز به‌درستی کار کند، با مراجعه به نشانی IP خارجی خود باید وب‌سایت جوملای
خود را روی Raspberry Pi مشاهده کنید (نشانی IP خارجی خود را با ابزاری مانند
<a href="http://www.whatsmyip.org/"
rel="nofollow noreferrer noopener">whatsmyip.org</a> پیدا کنید).

### استفاده از نام دامنه

فرض کنیم نشانی IP خارجی ما 42.42.42.42 باشد. همچنین فرض کنیم نام دامنه‌ای
با عنوان example.com ثبت کرده‌ایم. می‌خواهیم سایت جوملای خود را روی Raspberry Pi
برای بازدیدکنندگانی که به example.com مراجعه می‌کنند ارائه کنیم. اگر ثبت‌کننده نام
دامنه شما امکان پیکربندی سرور **سیستم نام دامنه (DNS)** را در اختیار ما بگذارد،
باید یک **رکورد MX** در DNS ایجاد کنیم که **نام دامنه ما را به**
**نشانی IP** 42.42.42.42 هدایت کند. توجه داشته باشید که ممکن است تا ۲۴ ساعت طول بکشد
تا همه ارائه‌دهندگان اینترنت، ترافیک مشتریان خود را به رکورد MX پیکربندی‌شده هدایت کنند.

### نشانی IP ایستا

بیشتر روترها همچنان همان نشانی IP داخلی را به Raspberry Pi شما اختصاص می‌دهند.
گاهی بهتر است Raspberry Pi خود را برای استفاده از یک نشانی IP ایستا پیکربندی کنید:

    sudo nano /etc/network/interfaces

تغییر دهید:

    iface eth0 inet static

به:

    iface eth0 inet static
    address 192.168.0.35
    netmask 255.255.255.0
    gateway 192.168.0.1

دروازه، نشانی IP روتر شماست. همچنین می‌توانید آن را با استفاده از دستور زیر پیدا کنید:

    route

# پیوندهای خارجی

- <a href="https://raspberrypi.org"
  rel="nofollow noreferrer noopener">بنیاد Raspberry Pi</a> (RPF) -
  وب‌سایت و انجمن‌های رسمی
- <a href="http://elinux.org/RaspberryPiBoard"
rel="nofollow noreferrer noopener">ویکی Raspberry Pi</a>،
  با پشتیبانی RPF
- ویدئوی ارائه
  <a href="https://youtu.be/u2MFQCoexD0"
  rel="nofollow noreferrer noopener">جوملا روی Raspberry
  Pi (با Nginx)</a> در Joomladay آلمان ۲۰۱۳ در نورنبرگ، آلمان

*ترجمه‌شده توسط openai.com*