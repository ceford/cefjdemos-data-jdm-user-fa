<!--
{
    "source": "https://docs.joomla.org/",
    "title": "\u0645\u06cc\u0632\u0628\u0627\u0646\u06cc \u0645\u062d\u0644\u06cc \u0628\u0627 XAMPP",
    "description": " ",
    "author": ""
}
-->

## مقدمه

XAMPP بسته‌ای با نصب آسان است که وب‌سرور Apache،
PHP، XDEBUG و پایگاه‌داده MySQL را در خود دارد. این بسته به شما امکان می‌دهد
محیط موردنیاز برای اجرای Joomla! را روی رایانه محلی خود ایجاد کنید. آخرین
نسخه XAMPP در وب‌سایت
[Apache Friends](https://www.apachefriends.org/index.html) در دسترس است. دانلودها
برای Linux، Windows و Mac OS X ارائه شده‌اند. بسته مربوط به
سیستم‌عامل خود را دانلود کنید.

*نکته مهم درباره XAMPP و Skype:* Apache و Skype هر دو از
درگاه 80 به‌عنوان گزینه‌ای جایگزین برای اتصال‌های ورودی استفاده می‌کنند. اگر از Skype استفاده می‌کنید،
به پنل Tools-Options-Advanced-Connection بروید و گزینه
*Use 80 and 443 as alternatives for incoming connections* را غیرفعال کنید. اگر Apache
به‌عنوان یک سرویس شروع شود، پیش از شروع Skype درگاه 80 را در اختیار می‌گیرد و
با مشکلی مواجه نخواهید شد. بااین‌حال، برای اطمینان، این گزینه را در Skype غیرفعال کنید.

## نصب

نصب روی هر پلتفرمی بسیار ساده است - از نصب‌کننده استفاده کنید. برای XAMPP هیچ
راهنما یا کتابچه راهنمای واقعی وجود ندارد. مستندات به شکل پرسش‌های متداولی هستند
که از صفحه Downloads به آن‌ها پیوند داده شده است.

### نصب در Windows

برای Windows، توصیه می‌شود XAMPP را در مسیر "c:\xampp" (و نه در
"c:\program files") نصب کنید. در این صورت، Joomla! شما (و هر پوشه
وب‌سایت محلی دیگر) در پوشه "c:\xampp\htdocs" قرار خواهد گرفت. (طبق
قرارداد، همه محتوای وب در پوشه "htdocs" قرار می‌گیرد.)

اگر چندین سرور http (مانند IIS) دارید، می‌توانید درگاه شنود xampp را تغییر دهید. در \apache\conf\httpd.conf، خط Listen 80 را به
Listen \[portnumber\] تغییر دهید (برای مثال: "Listen 8080").

<div class="alert alert-info">

### آموزش مجله جامعه Joomla

می‌توانید آموزش مفصلی درباره نصب XAMPP در Windows، به‌همراه
Joomla 4 Beta، Joomla Patch Tester و Git را در این [مقاله مجله جامعه Joomla](https://magazine.joomla.org/all-issues/june-2020/github-installing-git) پیدا کنید.
</div>

برای نصب XDebug: [XAMPP - راه‌اندازی XDebug برای PHP 8](https://odan.github.io/2020/12/03/xampp-xdebug-setup-php8.html)

### نصب در Linux

#### نصب XAMPP

صفحه Download، نصب‌کننده‌ای با نام xampp-linux-x64-8.2.12-0-installer.run را دانلود می‌کند
که در آن 8.2.12 آخرین نسخه است. فایل نصب‌کننده را اجرا کنید تا Apache2،
MySQL و PHP نصب شوند.

پس از نصب، برای شروع و متوقف کردن سرویس‌ها از دستورات زیر استفاده کنید:
```sh
    sudo /opt/lampp/lampp start
    sudo /opt/lampp/lampp stop
```

#### آزمایش سرور localhost در XAMPP

مرورگر خود را باز کنید و به نشانی زیر بروید:

    http://localhost

فایل index.php شما را به نشانی زیر هدایت می‌کند:

    http://localhost/xampp

در آنجا دستورالعمل‌هایی درباره تغییر نام‌های کاربری/گذرواژه‌های پیش‌فرض پیدا خواهید کرد. در رایانه‌ای
که فایل‌ها را در اینترنت یا شبکه محلی ارائه نمی‌کند، تغییر مقادیر پیش‌فرض یک تصمیم شخصی است.

#### دریافت Joomla

* آخرین فایل فشرده نصب Joomla را دانلود کنید
* آن را روی دیسک سخت خود از حالت فشرده خارج کنید
* با یک کلاینت FTP پیش‌فرض به localhost متصل شوید
* در سرور localhost یک پوشه برای Joomla خود ایجاد کنید
* فایل‌های نصب Joomla که از حالت فشرده خارج شده‌اند را با FTP به پوشه تازه ایجادشده Joomla منتقل کنید.

##### مهم:

- نصب xammp مالکیت صحیح فایل‌ها و مجوزها را تنظیم می‌کند.
- استفاده از **دستور CHOWN** باعث **ایجاد مشکلات مالکیت در xampp** خواهد شد.
- **استفاده از nautilus** برای دست‌کاری پوشه‌ها/فایل‌ها در localhost
  **باعث ایجاد مشکلات مالکیت در xampp** خواهد شد.

#### اطلاعات پایگاه‌داده

- میزبان: localhost
- نام پایگاه‌داده پیش‌فرض: test
- کاربر پایگاه‌داده پیش‌فرض: root
- گذرواژه پیش‌فرض: **هیچ** گذرواژه پیش‌فرضی وجود ندارد.
- گذرواژه مدیر: به انتخاب شما.

نصب داده‌های نمونه برای کاربر تازه‌کار توصیه می‌شود.

پس از نصب، پوشه نصب را حذف کنید و مرورگر خود را به این نشانی هدایت کنید: `http://localhost/yournewjoomlafolder` یا
`http://localhost/yournewjoomlafolder/administrator`.

#### ایجاد پیوند در منوی Ubuntu

##### ایجاد رابط کاربری گرافیکی برای xammp متصل به منوی Ubuntu

ترمینال را باز کنید و عبارت زیر را وارد کنید:

    sudo nano /usr/share/applications/xampp-control-panel.desktop

سپس موارد زیر را در ویرایشگر nano کپی و ذخیره کنید.

    [Desktop Entry]
    Encoding=UTF-8
    Name=XAMPP Control Panel
    Comment=Start and Stop XAMPP
    Exec=gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"
    Icon=/usr/share/icons/Tango/scalable/devices/network-wired.svg
    Terminal=false
    Type=Application
    Categories=GNOME;Application;Network;
    StartupNotify=true

اگر کنترل‌پنل اجرا نشد، فرمان Exec را مستقیماً در ترمینال اجرا کنید:

    gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"

اگر خطای زیر را دریافت کردید:

    Error importing pygtk2 and pygtk2-libglade

کتابخانه‌های مفقود را نصب کنید:

    sudo apt-get install python-glade2

#### دیباگر PHP ‏XDebug

بستهٔ XAMPP برای لینوکس شامل دیباگر PHP ‏XDebug نیست.
برای نصب XDebug روی دبیان یا اوبونتو:

- بستهٔ *build-essential* را نصب کنید:

    sudo apt-get update
    sudo apt-get install build-essential
    sudo apt-get install autoconf

- [بستهٔ توسعه](http://www.apachefriends.org/en/xampp-linux.html) مربوط به نسخهٔ XAMPP خود را دانلود کنید و آن را روی نصب موجود استخراج کنید:

    sudo tar xvfz xampp-linux-devel-1.7.7.tar.gz -C /opt

- XDebug را بسازید:

    wget http://xdebug.org/files/xdebug-2.1.3.tgz
    tar xzf xdebug-2.1.3.tgz
    cd xdebug-2.1.3/
    /opt/lampp/bin/phpize

پس از این کار، خروجی زیر را در کنسول خود خواهید داشت…

    Configuring for:
    PHP Api Version:         20090626
    Zend Module Api No:      20090626
    Zend Extension Api No:   20090626

    ./configure --with-php-config=/opt/lampp/bin/php-config
    make
    sudo make install

سپس خروجی به شکل زیر خواهد بود؛ لطفاً پوشهٔ مشخص‌شده را بررسی کنید.

    Installing shared extensions:     /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

در پوشهٔ موقت خود پوشه‌ای ایجاد کنید تا فایل دادهٔ
تولیدشده توسط XDebug را در خود نگه دارد:

    sudo mkdir /opt/lampp/tmp/xdebug
    sudo chmod a+rwx -R /opt/lampp/tmp/xdebug

روش‌های جایگزین نصب:

نصب با استفاده از کتابخانهٔ جامعهٔ افزونه‌های PHP ‏(PECL) همراه با
xampp:

    sudo /opt/lampp/bin/pecl install xdebug

در اوبونتو/دبیان می‌توانید با استفاده از دستور زیر نصب کنید:

    apt-get install php5-xdebug

(هشدار: این دستور Apache و PHP را نیز از مخازن apt نصب خواهد کرد).

##### هشدار برای کاربران ۶۴ بیتی

هنگام کامپایل XDebug یا نصب آن از طریق apt-get، هنگام راه‌اندازی
مجدد XAMPP با خطای زیر مواجه خواهید شد:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/xdebug.so: wrong ELF class: ELFCLASS64

دلیل این مشکل آن است که XAMPP به‌صورت ۳۲ بیتی اجرا می‌شود، اما XDebug
۶۴ بیتی است. برای رفع این مشکل، یا xdebug.so را روی یک دستگاه ۳۲ بیتی
بسازید یا آن را از نشانی زیر دانلود کنید:

    http://code.activestate.com/komodo/remotedebugging/

فایل «PHP Remote Debugging Client» مربوط به «Linux (x86)» را دانلود کنید.
محتویات فایل را روی رایانهٔ خود استخراج کنید. این فایل فشرده شامل چندین
پوشه با شمارهٔ نسخه، مانند 4.4، 5.0، 5.1 ... 5.3
و غیره است. وارد پوشه‌ای شوید که شمارهٔ نسخهٔ بالاتری دارد یا
نسخه‌ای که برای شما کار می‌کند، سپس فایل «xdebug.so» را به‌صورت دستی
به محل زیر کپی کنید و در صورت نیاز آن را بازنویسی کنید:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

به خاطر داشته باشید که این محل ممکن است در رایانهٔ شما متفاوت باشد.

### نصب روی Mac OS X

Mac OS X در واقع یک سرور Apache را به‌صورت پیش‌فرض شامل می‌شود، اما بیشتر
توسعه‌دهندگان ترجیح می‌دهند از ابزارهای یکپارچه و قابلیت پیکربندی
ارائه‌شده توسط XAMPP استفاده کنند.

مانند بیشتر برنامه‌ها در Mac، نصب آن بسیار آسان است. به وب‌سایت
[Apache Friends](https://www.apachefriends.org/) مراجعه کنید و نصب‌کنندهٔ
(xampp-osx-8.2.4-0-installer.dmg) را دانلود کنید. برای شروع فرایند نصب،
روی نصب‌کنندهٔ دانلودشده دوبار کلیک کنید.

برای راه‌اندازی سرور، «XAMPP Control.app» را باز کنید و دکمهٔ شروع
کنار Apache را فشار دهید.

#### کمی عیب‌یابی

بسیاری از کاربران Mac در این مرحله، هنگام تلاش برای راه‌اندازی نمونهٔ
دیگری از Apache روی دستگاه خود، با مشکل کوچکی مواجه می‌شوند. اگر نمی‌توانید
Apache مربوط به XAMPP را راه‌اندازی کنید، دو گزینه دارید:
**می‌توانید پورت گوش‌دادن XAMPP را تغییر دهید.** در
\Applications\XAMPP\xamppfiles\etc\httpd.conf، خطی را که
می‌گوید «Listen 80» به Listen \[portNumber\] تغییر دهید. برای مثال:

    Listen 8080

**می‌توانید پورت گوش‌دادن سرور Apache ازپیش‌نصب‌شده را تغییر دهید.** در Finder،
به مسیر ‎"/etc"‎ بروید (CMD+SHIFT+G)؛ از اینجا می‌توانید
در میان فایل‌های معمولاً مخفی Apache پیمایش کنید. پوشه‌ای با نام
Apache2 را پیدا کنید و فایل «http.conf» را ویرایش کنید. خطی را که
می‌گوید «Listen 80» به Listen \[portNumber\] تغییر دهید. برای مثال:

    Listen 8080

*نکته: اگر تصمیم بگیرید پورت سرور Apache ازپیش‌نصب‌شده را تغییر دهید،
ممکن است برای اعمال تغییرات لازم باشد رایانهٔ خود را مجدداً راه‌اندازی
کنید. همچنین برای تغییر این فایل‌ها باید به‌عنوان مدیر سیستم احراز هویت
کنید.*

### آزمایش نصب XAMPP

پس از نصب XAMPP و راه‌اندازی سرویس Apache با ابزار
XAMPP Control Panel، می‌توانید با باز کردن مرورگر و رفتن به
`http://localhost` آن را آزمایش کنید. باید صفحهٔ خوش‌آمدگویی XAMPP را
مشابه تصویر زیر مشاهده کنید.

![صفحهٔ شروع xampp](../../../en/images/hosting-local/local-hosting-with-xampp/01-local-hosting-xampp.png)

پیوندی با عنوان `phpinfo()` را در منوی بالایی انتخاب کنید. با این کار صفحه‌ای
طولانی حاوی اطلاعات مربوط به پیکربندی PHP، مانند تصویر زیر، نمایش داده می‌شود.

![صفحهٔ اطلاعات نسخهٔ php در xampp](../../../en/images/hosting-local/local-hosting-with-xampp/02-local-hosting-xampp-php.png)

در این مرحله XAMPP با موفقیت نصب شده است. به *Loaded
Configuration File* توجه کنید. در بخش بعدی این فایل را برای پیکربندی
XDebug ویرایش خواهیم کرد.

*ترجمه‌شده توسط openai.com*