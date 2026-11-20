<!--
{
    "source": "https://docs.joomla.org/J4.x:Setting_Up_Your_Local_Environment",
    "title": "\u0631\u0627\u0647\u200c\u0627\u0646\u062f\u0627\u0632\u06cc \u0645\u062d\u06cc\u0637 \u0645\u062d\u0644\u06cc",
    "description": " ",
    "author": ""
}
-->

از جوملا! ۴، فرایند توسعه را تغییر داده‌ایم. دیگر امکان کلون‌کردن مخزن و داشتن یک نصب قابل‌استفاده از جوملا وجود ندارد.
ما از بهترین روش‌ها پیروی می‌کنیم و فرایند ساختی برای CMS پیاده‌سازی کرده‌ایم.

## راهنمای شروع سریع

مراحل راه‌اندازی محیط توسعه به سیستم‌عامل شما بستگی دارد. ما نمی‌توانیم برای هر سیستم‌عاملی (OS) مستندات بنویسیم؛
لطفاً از موتور جست‌وجوی موردعلاقه خود برای یافتن یک راهنمای انجام کار استفاده کنید.

### ابزارهای موردنیاز

1.  PHP - اساساً همان چیزی است که برای اجرای یک سایت جوملا نیاز دارید، اما
    به نسخه CLI ‏(رابط خط فرمان) PHP نیاز دارید. (صفحهٔ
    [پیکربندی یک سرور LAMPP برای توسعهٔ PHP](https://docs.joomla.org/Special:MyLanguage/Configuring_a_LAMPP_server_for_PHP_development "پیکربندی یک سرور LAMPP برای توسعهٔ PHP") را ببینید.)
2.  Composer - برای مدیریت وابستگی‌های PHP جوملا. برای دریافت راهنمای
    نصب Composer، مستندات موجود در
    <a href="https://getcomposer.org/doc/00-intro.md" class="external free"
    target="_blank"
    rel="nofollow noreferrer noopener">https://getcomposer.org/doc/00-intro.md</a> را بخوانید.
3.  Node.js - برای کامپایل فایل‌های JavaScript و SASS جوملا. برای دریافت راهنمای
    نصب Node.js، دستورالعمل‌های موجود در
    <a href="https://nodejs.org/en/" class="external free" target="_blank"
    rel="nofollow noreferrer noopener">https://nodejs.org/en/</a> را دنبال کنید. توجه داشته باشید،
    برای نصب جوملا به NodeJS نسخهٔ ۱۲ یا بالاتر نیاز دارید.
4.  Git - برای مدیریت نسخه‌ها.

### مراحل راه‌اندازی محیط محلی

1.  مخزن را کلون کنید
2.  شاخهٔ آخرین انتشار را Checkout کنید.
3.  دستور `composer install` (‏composer = مدیر بسته برای PHP) را از ریشهٔ مخزن git اجرا کنید. (اگر PHP-LDAP را به‌صورت محلی نصب نکرده‌اید و به آن نیاز ندارید، می‌توانید
    ‎*--ignore-platform-reqs* را اضافه کنید.)
4.  دستور `npm ci` (‏npm = مدیر بسته برای JavaScript، پارامتر «ci»
    به معنای «نصب پاک» است) را از ریشهٔ مخزن git اجرا کنید.
    (توجه داشته باشید که برای این کار به npm نسخهٔ ۱۰.۱.۰ یا بالاتر نیاز دارید.
    برای ارتقای نسخهٔ npm خود به نسخهٔ LTS، دستور `npm install -g npm@lts` را اجرا کنید.)

کاربران Linux و OSX می‌توانند با قرار دادن موارد زیر در فایل ‎*~/.bashrc*، نام مستعار bash زیر را راه‌اندازی کنند:

```
    alias jclean="rm -rf administrator/templates/atum/css; \
    rm -rf templates/cassiopeia/css; \
    rm -rf administrator/templates/system/css; \
    rm -rf templates/system/css; \
    rm -rf media/; \
    rm -rf node_modules/; \
    rm -rf libraries/vendor/; \
    rm -f administrator/cache/autoload_psr4.php; \
    rm -rf installation/template/css"
    alias jinstall="jclean; composer install; npm ci"
```

این کار همهٔ فایل‌های کامپایل‌شده را از سیستم شما حذف می‌کند و با فراخوانی
`jinstall` درون نصب جوملا، یک نصب تازه را به‌عنوان یک فرمان اجرا می‌کند.

## راهنمای شروع کمی طولانی‌تر

جوملا این روزها شبیه بسیاری از ابزارهای وب دیگر است. بخش بزرگی از آن را PHP تشکیل می‌دهد و کد JavaScript آن نیز روزبه‌روز بیشتر می‌شود. درحالی‌که کدنویسی PHP به آمادگی زیادی نیاز ندارد، JavaScript به ابزارهای زیادی در اطراف خود نیاز دارد. دلیل اصلی این است که هیچ‌کس کدی نمی‌نویسد که همهٔ مرورگرها آن را درک کنند؛ بنابراین کد باید، برای مثال، از ES6 به نسخه‌ای سازگار از JavaScript تبدیل شود. همین موضوع دربارهٔ CSS نیز صادق است. ما در جوملا از SASS استفاده می‌کنیم و این مورد به CSS بومی تبدیل خواهد شد تا هر مرورگری آن را درک کند. از طرف منفی، راه‌اندازی محیط توسعه کمی پیچیده‌تر است، اما ابزارها کدنویسی را راحت‌تر می‌کنند.
به لطف ناظرها و بارگذاری مجدد خودکار مرورگر، می‌توانید تغییرات خود را به‌صورت لحظه‌ای مشاهده کنید.

### PHP

اجرای `composer install` کافی است، زیرا وابستگی‌های PHP ذخیره‌شده در فایل ‎*composer.lock* را نصب می‌کند. می‌توانید این کار را هر چند بار که می‌خواهید انجام دهید. این دستور فقط زمانی بسته‌های جدید را نصب می‌کند که فایل ‎*composer.lock* تغییر کرده باشد. دستور `composer update` را اجرا نکنید، زیرا همهٔ بسته‌ها را به نسخه‌های جدیدتر به‌روزرسانی کرده و فایل ‎*composer.lock* را نیز به‌روزرسانی می‌کند.

**توجه:** ممکن است لازم باشد `composer install` را با گزینهٔ
`--ignore-platform-reqs` اجرا کنید تا الزامات پلتفرم مشخص‌شده در Composer نادیده گرفته شوند؛
یعنی اگر افزونهٔ LDAP مربوط به PHP را نصب نکرده باشید.

### اسکریپت‌های Node/npm

Node.js همراه با مدیر بسته‌ای به نام NPM ارائه می‌شود (که از برخی جهات شبیه Composer است). NPM دارای فرمانی به نام `run` است و ما چند اسکریپت آماده کرده‌ایم تا کار شما را آسان‌تر کنند. هنگامی که فایل‌های JS یا SASS را تغییر داده‌اید، باید فرمان‌ها را در ریشهٔ مخزن اجرا کنید. پیش‌تر لازم بود یک‌بار `npm ci` را برای نصب وابستگی‌ها اجرا کنید.

#### npm run build:css (تا جوملا ۶.۱)

این دستور فایل‌های SASS را به CSS کامپایل می‌کند و همچنین فایل‌های کمینه‌سازی‌شده را ایجاد می‌کند.

#### npm run build:js (تا جوملا ۶.۱)

این دستور فایل‌های JavaScript را به قالب صحیح کامپایل و تبدیل می‌کند و فایل‌های کمینه‌سازی‌شده را ایجاد می‌کند.

#### از جوملا ۶.۲، فرمان‌های زیر را استفاده کنید:

- npm run build -- -n <extension> برای بازسازی یک افزونهٔ خاص
- برای یافتن نام افزونه، npm run builders-list را اجرا کنید
- npm run build -- --all برای بازسازی همه‌چیز

## مشکلات احتمالی

هنگام اجرای composer install ممکن است با این خطاها مواجه شوید

```
    Problem 1
        - Installation request for joomla/ldap 2.0.0-beta -> satisfiable by joomla/ldap[2.0.0-beta].
        - joomla/ldap 2.0.0-beta requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
    Problem 2
        - Installation request for symfony/ldap v5.1.5 -> satisfiable by symfony/ldap[v5.1.5].
        - symfony/ldap v5.1.5 requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
```

راه‌حل این است که composer install را با گزینهٔ
`--ignore-platform-reqs` اجرا کنید تا نیازمندی‌های پلتفرمی
مشخص‌شده در Composer نادیده گرفته شوند. یعنی اگر افزونهٔ LDAP
PHP را نصب نکرده باشید.

```
    composer install --ignore-platform-reqs
```

اگر خطای ورود مانند نمونهٔ زیر دریافت کردید، فایل
`administrator/cache/autoload_psr4.php` را حذف کنید.

![صفحهٔ خطای ورود جوملا ۴](../../../en/images/hosting-local/local-environment-setup/01-joomla-4-login-error-screen.png)

*ترجمه‌شده توسط openai.com*