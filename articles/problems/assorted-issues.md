<!--
{
    "source": "https://docs.joomla.org/J4.x:Assorted_Issues",
    "title": "\u0645\u0633\u0627\u0626\u0644 \u0645\u062a\u0641\u0631\u0642\u0647",
    "description": " ",
    "author": ""
}
-->

## مشکل تغییر مسیر پس از ارتقا به 4.0.6

این یک باگ است! خط 243 از *plugins/system/redirect/redirect.php*:

       $db->updateObject('#__redirect_links', $redirect, 'id');

باید به شکل زیر باشد:

       $this->db->updateObject('#__redirect_links', $redirect, 'id');

## صفحه بدون هیچ‌گونه سبک‌بندی نمایش داده می‌شود

علت احتمالی: بخشی مربوط به gzip در *.htaccess* در حال فشرده‌سازی
مجدد فایل‌های CSS و JavaScript است که از قبل فشرده شده‌اند.

این بخش از فایل *.htaccess* را ببینید:

    ## These directives are only enabled if the Apache mod_headers module is enabled.
    ## This section will check if a .gz file exists and if so will stream it
    ##     directly or fallback to gzip any asset on the fly
    ## If your site starts to look strange after enabling this, and you see
    ##     ERR_CONTENT_DECODING_FAILED in your browser console network tab,
    ##     then your server is already gzipping css and js files and you don't need this
    ##     block enabled in your .htaccess

    ...

اگر وجود دارد، آن را به‌صورت توضیح درآورید یا حذف کنید.

## فهرست ماژول‌های سایت خالی است

علت احتمالی: اندازه بافر مرتب‌سازی MySQL ممکن است خیلی کوچک باشد.

با استفاده از phpMyAdmin، به **Home **→** Variables **→** Sort buffer size** بروید.

این مقدار باید حداقل 256K و ترجیحاً 512K باشد. در برخی سرویس‌های میزبانی
اشتراکی، ممکن است این مقدار روی 128K تنظیم شده باشد. از سرویس میزبانی بخواهید
آن را افزایش دهد.

## به‌روزرسانی پس از ارتقا به 4.0.4 با شکست مواجه می‌شود

علت: تغییری ضروری در روند به‌روزرسانی که تعداد کمی از کاربران را تحت تأثیر قرار می‌دهد.

در *.htaccess* به دنبال این خط بگردید:

    RewriteRule ^administrator/components/com_joomlaupdate/restore\.php$ - [L]

آن را به شکل زیر تغییر دهید:

    RewriteRule ^administrator\/components\/com_joomlaupdate\/extract\.php$ - [L]

برای اطلاعات بیشتر، به این صفحه مراجعه کنید:

<a
href="https://www.joomla.org/announcements/release-news/5850-changes-to-update-process-that-you-need-to-be-aware-of.html"
rel="noreferrer noopener">تغییرات
در روند به‌روزرسانی که باید از آن‌ها آگاه باشید</a>

## مقاله‌ها در پایگاه داده و بخش کاربری قابل مشاهده هستند، اما در بخش مدیریت دیده نمی‌شوند

این اتفاق زمانی رخ می‌دهد که مقاله‌ها مستقیماً در پایگاه داده وارد شوند؛
این کار در جوملا 3 به‌خوبی انجام می‌شد، اما در جوملا 4 چنین نیست. راه‌حل یکی از کاربران به شرح زیر است:

    I imported articles directly in the database into the #__content table like I often did in Joomla 3.
    However in Joomla 4 they were not visible.

    In Content > Categories, the category item counters counted the imported articles.
    But they were not visible in Content > Articles.

    I solved it by creating the necessary references in the #__workflow_associations table for each imported article:
    item_id = article ID, stage_id = 1 and extension = com_content.article.

راه‌حل کاربر دیگری:

این پرس‌وجو باید این کار را برای شما انجام دهد. `\#\_\_` را با پیشوند
پایگاه داده خودتان جایگزین کنید.

این پرس‌وجو از ایجاد موارد تکراری در جدول ارتباطات گردش‌کار جلوگیری می‌کند

    INSERT INTO #__workflow_associations (item_id, stage_id, extension) 
    SELECT c.id as item_id, '1', 'com_content.article' FROM #__content AS c 
    WHERE NOT EXISTS (SELECT wa.item_id FROM #__workflow_associations AS wa WHERE wa.item_id = c.id);

*ترجمه‌شده توسط openai.com*

