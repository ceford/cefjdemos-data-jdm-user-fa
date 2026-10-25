<!--
{
    "source": "https://docs.joomla.org/Nginx",
    "title": "Nginx",
    "description": " ",
    "author": ""
}
-->

<a href="http://nginx.org/"
rel="nofollow noreferrer noopener">Nginx</a> یک وب‌سرور سبک‌وزن است
که حدود
<a href="https://en.wikipedia.org/wiki/Nginx"
rel="nofollow noreferrer noopener">۳۳٪</a> از وب‌سرورهای سراسر
دامنه‌ها را تأمین می‌کند. مگر اینکه نیازمندی‌های خاصی داشته باشید که
وب‌سرور سنگینی مانند Apache را ایجاب کند، استفاده از
Nginx برای شما بسیار مناسب‌تر است.

در ادامه، دستورالعمل‌های راه‌اندازی Joomla! با استفاده از
<a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">نمونه PHP FastCGI</a> ارائه شده است.

## نصب Nginx

برای Ubuntu، دستور *aptitude install Nginx* را اجرا کنید. برای سایر
توزیع‌ها، مدیر بسته مربوطه را اجرا کنید یا به
<a
href="https://www.nginx.com/resources/wiki/start/topics/tutorials/install/"
rel="nofollow noreferrer noopener">صفحه نصب Nginx</a> مراجعه کنید.

## نصب PHP FastCGI

برای Ubuntu، <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">نمونه PHP FastCGI</a> را مطالعه کنید.

برای Gentoo، PHP به‌عنوان یک سرویس FastCGI (FPM) اجرا می‌شود؛ بنابراین
سرور Nginx، PHP را به‌عنوان یک فرایند جداگانه اجرا خواهد کرد:

    # echo "dev-lang/php gd gd2 curl simplexml tokenizer dom tidy sqlite xml fpm cgi" >> /etc/portage/package.use
    # emerge php

تنظیمات پیش‌فرض PHP-FPM برای بیشتر سرورها مناسب هستند. برای پیکربندی‌های
خاص، به
<a href="http://php.net/manual/en/install.fpm.php"
rel="nofollow noreferrer noopener">وب‌سایت PHP FPM</a> مراجعه کنید.

## پیکربندی Nginx

فایل‌های پیکربندی Nginx در مسیرهای زیر قرار دارند:

- `/etc/nginx/sites-available/` در Ubuntu (برای سایت‌هایی که روی آن
  نمونه Nginx اجرا می‌شوند)
- `/etc/nginx/nginx.conf` در Gentoo و Raspbian (نسخه Debian بهینه‌شده برای
  Raspberry Pi)

در زیر یک فایل پیکربندی نمونه Nginx با نام *joomla.conf* آمده است که
می‌توانید آن را برای همه سایت‌های فعال‌شده در Nginx استفاده کنید.

    server {
      listen 80;
        server_name YOUR_DOMAIN;
        server_name_in_redirect off;

        access_log /var/log/nginx/localhost.access_log;
        error_log /var/log/nginx/localhost.error_log info;

        root PATH_ON_SERVER;
        index index.php index.html index.htm default.html default.htm;
        # Support Clean (aka Search Engine Friendly) URLs
        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        # add global x-content-type-options header
        add_header X-Content-Type-Options nosniff;

        # deny running scripts inside writable directories
        location ~* /(images|cache|media|logs|tmp)/.*\.(php|pl|py|jsp|asp|sh|cgi)$ {
            return 403;
            error_page 403 /403_error.html;
        }

        location ~ \.php$ {
          fastcgi_pass  127.0.0.1:9000;
          fastcgi_index index.php;
          include fastcgi_params;
          fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          include /etc/nginx/fastcgi.conf;
        }

        # caching of files
        location ~* \.(ico|pdf|flv)$ {
            expires 1y;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|swf|xml|txt)$ {
            expires 14d;
        }

    }

به چند نکته توجه کنید:

1.  پارامتر *fastcgi_pass* روی *127.0.0.1:9000* تنظیم شده است که با
    پورتی که FPM برای گوش‌دادن به آن پیکربندی شده مطابقت دارد. این
    یعنی می‌توانید فرایندهای PHP را روی سرورهای جداگانه اجرا کنید. در Gentoo،
    می‌توانید این پیکربندی را در فایل
    */etc/php/fpm-php5.3/php-fpm.conf/* پیدا کنید.
2.  فراموش نکنید که با توجه به دامنه و مسیر Joomla در سرور خود، مقادیر
    YOUR_DOMAIN و PATH_ON_SERVER را در بالا جایگزین کنید.

## پشتیبانی از GZip

اگر به پشتیبانی از فشرده‌سازی GZip نیاز دارید، بخش زیر را به بخش
*http* فایل اصلی پیکربندی Nginx اضافه کنید:

    gzip on;
    gzip_http_version 1.1;
    gzip_comp_level 6;
    gzip_min_length 1100;
    gzip_buffers 4 8k;
    gzip_types text/plain application/xhtml+xml text/css application/xml application/xml+rss text/javascript application/javascript application/x-javascript
    gzip_proxied any;
    gzip_disable "MSIE [1-6]\.";

## منابع

- <a href="https://wiki.gentoo.org/wiki/Nginx"
rel="nofollow noreferrer noopener">Nginx در Gentoo</a>
- <a href="https://kevinworthington.com/nginx-for-windows/"
  rel="nofollow noreferrer noopener">Nginx برای ویندوز</a>
- <a
  href="https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview"
  rel="nofollow noreferrer noopener">Nginx در اوبونتو</a>
- <a
  href="https://www.debianadmin.com/howto-install-nginx-webserver-in-debian.html"
  rel="nofollow noreferrer noopener">Nginx در دبیان</a>
- <a href="https://www.php.net/manual/en/install.fpm.php"
  rel="nofollow noreferrer noopener">نصب و پیکربندی PHP-FPM</a>
- <a
  href="https://docs.nginx.com/nginx/admin-guide/web-server/compression/"
  rel="nofollow noreferrer noopener">فشرده‌سازی و رفع فشرده‌سازی</a>
- <a href="https://www.nginx.com/blog/creating-nginx-rewrite-rules/"
  rel="nofollow noreferrer noopener">ایجاد قوانین بازنویسی NGINX</a>
- <a href="http://nginx.org/en/docs/http/request_processing.html"
  rel="nofollow noreferrer noopener">Nginx چگونه یک درخواست را پردازش می‌کند</a>

*ترجمه‌شده توسط openai.com*