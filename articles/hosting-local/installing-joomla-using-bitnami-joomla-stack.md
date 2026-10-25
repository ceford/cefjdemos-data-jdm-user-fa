<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla!_using_BitNami_Joomla!_stack",
    "title": "\u0646\u0635\u0628 Bitnami",
    "description": " ",
    "author": ""
}
-->

## پیشگفتار

**توجه:** پشتهٔ BitNami Joomla! دیگر به‌عنوان یک نصب‌کنندهٔ مستقل ارائه نمی‌شود.
در عوض، به شکل‌های زیر ارائه می‌شود: ۱) یک نمونهٔ مبتنی بر ابر، ۲) در یک
کانتینر، از نوع Kubernetes یا Docker، یا ۳) یک ماشین مجازی. ماشین مجازی روی
سیستم‌عامل شما و در یک هایپروایزر مانند Virtual Box یا VMware Player اجرا می‌شود.
این بسته همچنان مانند نصب‌کنندهٔ مستقل، همهٔ وابستگی‌های موردنیاز را شامل می‌شود.

گزینهٔ ۱ در ادامه دیگر کاربرد ندارد. همچنین در گزینهٔ ۲، یعنی BitNami Lamp Stack،
این بسته در ابر یا به‌صورت ماشین مجازی ارائه می‌شود. در هر صورت، Bitnami نصب محلی
و کارآمد Joomla! را آسان و کامل می‌کند.

می‌توانید جدیدترین نسخهٔ بستهٔ Bitnami برای Joomla! را برای
Windows، Linux و Mac از نشانی <a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/joomla</a> دانلود کنید.

**نیازمند بازبینی!**

پشتهٔ BitNami Joomla! یک نصب‌کنندهٔ همه‌کاره است که نصب Joomla را روی رایانهٔ شما
آسان می‌کند. این بسته رایگان، استفاده از آن آسان و خودکفا است.
یعنی همهٔ نرم‌افزارها (وابستگی‌های) لازم برای اجرای Joomla را
برای اهداف توسعه یا تولید، از جمله Apache HTTP Server، MySQL
و PHP، در خود جای می‌دهد و به‌صورت خودکار پیکربندی می‌کند.

## گزینهٔ ۱: پشتهٔ Joomla! (پیشنهادی)

این روش فرض می‌کند که از قبل یک محیط
(**W**indows/**L**inux/**M**ac)...**AMP**(Apache HTTP Server، MySQL و
PHP) را نصب کرده‌اید.

### نصب پشتهٔ Joomla!

صرف‌نظر از اینکه از کدام سیستم‌عامل استفاده می‌کنید (Windows / Linux /
Mac)، فرایند نصب یکسان است.

آخرین نسخهٔ پشتهٔ Joomla! را از
<a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">وب‌سایت BitNami</a>
دانلود کنید.

نصاب دانلودشده را پیدا کنید (نام فایل مشابه
bitnami-joomla-VERSION-linux-installer.run خواهد بود). برای اجرای نصاب،
روی نماد آن دوبار کلیک کنید.

اگر از Linux استفاده می‌کنید، ابتدا باید با استفاده از دستور زیر مجوز
اجرا را به فایل بدهید:

chmod +x /path/to/bitnami-joomla-VERSION-linux-installer.run

<img src="https://docs.joomla.org/images/a/a0/Joomla_welcome2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="راه‌اندازی lampstack جوملا Bitnami" />

روی «Next» کلیک کنید.

<img src="https://docs.joomla.org/images/5/5f/Joomla_components2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="اجزای lampstack جوملا Bitnami" />

اجزایی را که می‌خواهید نصب کنید انتخاب کنید. اگر مطمئن نیستید، اجزای
پیش‌فرض انتخاب‌شده را بدون تغییر باقی بگذارید. پس از اتمام، روی «Next»
کلیک کنید.

<img src="https://docs.joomla.org/images/0/0a/Joomla_directory2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="شاخهٔ نصب lampstack جوملا Bitnami" />

اکنون از شما پرسیده می‌شود که می‌خواهید برنامه را کجا نصب کنید. محل موردنظر
برای نصب پشتهٔ Joomla! از BitNami را وارد کنید و پس از اتمام، روی «Next»
کلیک کنید.

<img src="https://docs.joomla.org/images/3/3c/Joomla_userdata2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="حساب مدیر lampstack جوملا Bitnami" />

نام کاربری و گذرواژه‌ای که در اینجا وارد می‌کنید، برای ایجاد حساب مدیر در
Joomla! استفاده خواهد شد. پس از اتمام، روی «Next» کلیک کنید.

<img src="https://docs.joomla.org/images/8/8b/Joomla_sitename2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="نام سایت lampstack جوملا Bitnami" />

نامی را که می‌خواهید برای سایت Joomla! خود استفاده کنید وارد کنید و روی
«Next» کلیک کنید.

<img src="https://docs.joomla.org/images/d/dd/JoomlaReadytoinstall2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="آمادهٔ نصب lampstack جوملا Bitnami" />

نصاب به شما اجازه می‌دهد یک حساب ایمیل را پیکربندی کنید تا Joomla! بتواند
اعلان‌ها را از طریق ایمیل ارسال کند. روی «Next» کلیک کنید.

<img src="https://docs.joomla.org/images/9/9d/JoomlaCopyingfiles2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="کپی‌کردن فایل‌های lampstack جوملا Bitnami" />

یک دقیقه صبر کنید تا نصاب فایل‌ها را کپی کرده و نصب Joomla! شما را
پیکربندی کند.

<img src="https://docs.joomla.org/images/e/ea/Joomlafinalscreen2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="صفحهٔ نهایی lampstack جوملا Bitnami" />

Joomla! اکنون راه‌اندازی شده و آمادهٔ استفاده است. برای اجرای برنامه روی
«Finish» کلیک کنید.

<img src="https://docs.joomla.org/images/8/8d/JoomlaManager.png"
decoding="async" data-file-width="784" data-file-height="586"
width="784" height="586" alt="مدیریت سرورهای lampstack جوملا Bitnami" />

استفاده از ابزار مدیریت برای شروع/توقف سرورهای Apache و MySQL آسان است.

<img
src="https://docs.joomla.org/images/7/73/Joomlaapplicationscreen2.png"
decoding="async" data-file-width="982" data-file-height="729"
width="982" height="729" alt="صفحهٔ برنامهٔ جوملا" />

می‌توانید پایگاه دادهٔ Joomla! را به‌سادگی با phpMyAdmin مدیریت کنید.

<img src="https://docs.joomla.org/images/f/f3/JoomlaphpMyAdmin.png"
decoding="async" data-file-width="982" data-file-height="751"
width="982" height="751" alt="صفحهٔ phpMyAdmin" />

## گزینهٔ ۲: BitNami LAMPStack و Joomla!

### BitNami LAMPStack چیست؟

BitNami LAMPStack بسته‌ای رایگان و آسان برای نصب است که تمام نرم‌افزارها
(وابستگی‌های) لازم برای راه‌اندازی یک محیط LAMP (Apache، MySQL و PHP برای
Linux) را برای اهداف توسعه یا تولید در خود جمع‌آوری می‌کند. این بسته
مستقل است، هیچ تغییری در سیستم شما ایجاد نمی‌کند و به‌راحتی قابل حذف است.
می‌توانید آخرین نسخهٔ BitNami LAMPStack برای Linux را از
<a href="http://bitnami.org/stack/lampstack"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/lampstack</a>
دانلود کنید.
<a href="http://bitnami.org/stack/wampstack"
rel="nofollow noreferrer noopener">نسخهٔ Windows</a>
و <a href="http://bitnami.org/stack/mampstack"
rel="nofollow noreferrer noopener">نسخهٔ OS X</a>
نیز در دسترس هستند.

صرف‌نظر از اینکه از کدام سیستم‌عامل استفاده می‌کنید (Windows / Linux /
Mac)، فرایند نصب یکسان است.

### نصب BitNami LAMPStack

نصاب را که به‌تازگی از وب‌سایت BitNami دانلود کرده‌اید پیدا کنید (نام
فایل مشابه
bitnami-lampstack-VERSION-linux-installer.run خواهد بود). برای اجرای نصاب، روی
نماد آن دوبار کلیک کنید.

<img src="https://docs.joomla.org/images/1/14/Lampstack_welcome.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="خوش‌آمدگویی Bitnami lampstack" />

روی «Forward» کلیک کنید.

<img src="https://docs.joomla.org/images/7/78/Lampstack_directory.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="پوشه Bitnami lampstack" />

اکنون از شما پرسیده می‌شود که می‌خواهید برنامه را کجا نصب کنید. مکان موردنظر
را در رایانه خود انتخاب کنید و پس از پایان کار روی «Forward» کلیک کنید.

<img src="https://docs.joomla.org/images/2/22/Lampstack_passwd.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="گذرواژه Bitnami lampstack" />

گذرواژه ریشه MySQL خود را وارد کنید. این گذرواژه، گذرواژه کاربر «root» برای
پایگاه داده خواهد بود.

<img
src="https://docs.joomla.org/images/7/72/LampstackReadytoinstall.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Bitnami lampstack آماده نصب" />

نصاب اکنون آماده آغاز فرایند نصب است. روی «Forward» کلیک کنید.

<img src="https://docs.joomla.org/images/1/19/LampstackCopyingfiles.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Bitnami lampstack در حال کپی کردن فایل‌ها" />

یک دقیقه صبر کنید تا نصاب فایل‌ها را کپی و نصب LAMPStack شما را پیکربندی کند.

<img src="https://docs.joomla.org/images/b/bc/Lampstackfinalscreen.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="صفحه نهایی Bitnami lampstack" />

BitNami LAMPStack اکنون نصب شده و آماده استفاده است. برای اجرای برنامه روی
«Finish» کلیک کنید.

### نصب دستی Joomla!

دستورالعمل‌های ارائه‌شده در مقاله نصب
Joomla را دنبال کنید.

*ترجمه‌شده توسط openai.com*