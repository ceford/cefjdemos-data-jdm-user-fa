<!--
{
    "source": "https://docs.joomla.org/Adding_www_to_a_url",
    "title": "\u0627\u0641\u0632\u0648\u062f\u0646 www \u0628\u0647 \u06cc\u06a9 URL",
    "description": " ",
    "author": ""
}
-->

## عبارت‌های منظم Apache .htaccess

برای یک راه‌حل ساده، موارد زیر را به فایل `.htaccess` خود اضافه کنید:

```bash
    RewriteEngine On
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$ [NC]
    RewriteRule (.*) https://www.example.com/$1 [R=301,L]
```

در این حالت، URL به شکل `https://example.com/index.php?item=1` به
`https://www.example.com/index.php?item=1` هدایت می‌شود.

در مثال بالا:

* `RewriteCond` یک شرط آزمایشی را تعریف می‌کند.
* `%{HTTP_HOST}` از متغیر میزبان موجود در درخواست (example.com) استفاده می‌کند.
* `!` به معنی NOT و `^` به معنی START است؛ بنابراین، با www.example.com شروع نمی‌شود.
* `(` و `)` هر چیزی را که بین پرانتزها قرار دارد برای استفاده به‌عنوان ارجاع معکوس ثبت می‌کنند.
* `\` نویسه بعدی را از یک نویسه کنترلی به یک نویسه واقعی تبدیل می‌کند.
* `.` معمولاً به معنی هر نویسه‌ای است، اما وقتی با `\` پیش از آن همراه شود، به معنی نقطه است.
* `?` تطبیق را اختیاری می‌کند.
* `$` به معنی END (پایان تطبیق اختیاری) است.
* `[NC]` مخفف No Case است و به معنی غیرحساس به بزرگی و کوچکی حروف است.
* `RewriteRule` زمانی معتبر است که URL با www شروع نشود.
* `(.*)` یک الگو است؛ در اینجا یک نویسه واحد است که صفر بار یا بیشتر تکرار می‌شود و بخش مسیر URL را نشان می‌دهد. این مقدار به‌صورت `$1` ثبت می‌شود.
* `https://www.example.com/` جایگزین بخش میزبان URL است.
* `$1` مسیر ثبت‌شده است.
* `[]` شامل پرچم‌هاست؛ یعنی دستورالعمل‌هایی درباره کاری که باید انجام شود.
* `R=301` دستوری برای ارسال سرآیند Moved Permanently است.
* `L` به معنی Last in set است؛ یعنی پس از یافتن یک تطبیق، قوانین بعدی نادیده گرفته می‌شوند.

یک راه‌حل کامل‌تر که چند مشکل دیگر مربوط به استانداردسازی را نیز هم‌زمان برطرف می‌کند:

    RewriteEngine On
    #
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.html?\ HTTP/
    RewriteRule ^(([^/]+/)*)index\.html?$ http://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{THE_REQUEST} !^POST
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.php\ HTTP/
    RewriteCond %{SERVER_PORT}>s ^(443>(s)|[0-9]+>s)$
    RewriteRule ^(([^/]+/)*)index\.php$ http%2://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$
    RewriteRule (.*) http://www.example.com/$1 [R=301,L]

اگر می‌خواهید بدانید همه این موارد به چه معنا هستند، می‌توانید این
مقالات را مطالعه کنید:

* [مقدمه‌ای بر Apache mod_rewrite](https://httpd.apache.org/docs/2.4/rewrite/intro.html)
* [مقدمه‌ای بر تغییرمسیرهای .htaccess](https://www.danielmorell.com/guides/htaccess-seo/redirects/introduction-to-redirects)

*ترجمه‌شده توسط openai.com*