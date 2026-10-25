<!--
{
    "source": "https://docs.joomla.org/J4.x:Optional_Technical_Requirements",
    "title": "\u0627\u0644\u0632\u0627\u0645\u0627\u062a \u0641\u0646\u06cc \u0627\u062e\u062a\u06cc\u0627\u0631\u06cc",
    "description": " ",
    "author": ""
}
-->

این صفحه الزامات فنی *اختیاری* را فهرست می‌کند که برای نصب و اجرای جوملا! ضروری نیستند، اما برای برخی APIهای داخلی مورد نیازند. این فهرست برای جوملا ۴ ایجاد شده است.

| مورد                      | توضیحات                                                                                                                                         |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **برنامه**               |                                                                                                                                                 |
| JApplicationDaemon        | به `ext/pcntl` و `ext/posix` در PHP نیاز دارد                                                                                                      |
| **بایگانی**               |                                                                                                                                                 |
| BZ2                       | به `ext/bz2` در PHP نیاز دارد                                                                                                                        |
| GZip                      | به `ext/zlib` در PHP نیاز دارد                                                                                                                       |
| Zip                       | به `ext/zip` یا `ext/zlib` در PHP نیاز دارد                                                                                                          |
| **حافظه نهان**                 |                                                                                                                                                 |
| APC                       | در PHP 5.3 یا 5.4 به `ext/apc`، در PHP 5.5 یا 5.6 به `ext/apcu` نیاز دارد و در PHP 7.x پشتیبانی نمی‌شود (توجه: این مورد باید بررسی شود)                |
| APCu                      | در PHP 5.3 و نسخه‌های بالاتر به `ext/apcu` نیاز دارد                                                                                                             |
| CacheLite                 | به بستهٔ PEAR Cache_Lite نیاز دارد (روی نسخهٔ 1.7.16 آزمایش شده و با نسخهٔ 1.8 کار می‌کند)                                                                     |
| Memcache                  | به `ext/memcache` در PHP و یک سرور Memcache نیاز دارد (توجه: افزونهٔ Memcache با PHP 7.x سازگار نیست)                               |
| Memcached                 | به `ext/memcached` در PHP و یک سرور Memcached نیاز دارد                                                                                           |
| Redis                     | به `ext/redis` در PHP و یک سرور Redis نیاز دارد                                                                                                   |
| Wincache                  | به `ext/wincache` در PHP نیاز دارد (فقط ویندوز)                                                                                                    |
| XCache                    | به `ext/xcache` در PHP نیاز دارد                                                                                                                     |
| **آداپتورهای کلاینت**       |                                                                                                                                                 |
| LDAP                      | به `ext/ldap` در PHP نیاز دارد                                                                                                                       |
| HTTP/Curl                 | به `ext/curl` در PHP نیاز دارد                                                                                                                       |
| HTTP/Socket               | فعال بودن تابع `fsockopen()` در PHP را الزامی می‌داند                                                                                                |
| HTTP/Stream               | به تابع `fopen()` در PHP و فعال بودن `allow_url_fopen` نیاز دارد                                                                                 |
| **رمزنگاری**          |                                                                                                                                                 |
| JCrypt                    | برای همهٔ رمزها، به‌جز SodiumCipher که به `ext/sodium` نیاز دارد، به `ext/mcrypt` در PHP نیاز دارد                                                 |
| JKeychain                 | به `ext/openssl` در PHP نیاز دارد                                                                                                                    |
| **پایگاه داده**              |                                                                                                                                                 |
| Microsoft SQL Azure       | به `ext/sqlsrv` در PHP نیاز دارد (افزونهٔ PHP 5.x فقط از ویندوز پشتیبانی می‌کند؛ نسخهٔ سازگار با لینوکس این افزونه برای PHP 7.x در دسترس است) |
| Microsoft SQL Server      | به `ext/sqlsrv` در PHP نیاز دارد (افزونه PHP 5.x فقط از ویندوز پشتیبانی می‌کند؛ نسخه سازگار با لینوکس این افزونه برای PHP 7.x در دسترس است) |
| MySQL                     | به `ext/mysql` در PHP نیاز دارد (در PHP 7.x پشتیبانی نمی‌شود)                                                                                   |
| MySQLi                    | به `ext/mysqli` در PHP نیاز دارد                                                                                                                  |
| Oracle                    | به `ext/pdo` در PHP با پشتیبانی از Oracle نیاز دارد (فقط برای 3PD در دسترس است؛ CMS با آن اجرا نمی‌شود)                                        |
| PDO MySQL                 | به `ext/pdo` در PHP با پشتیبانی از MySQL نیاز دارد                                                                                                |
| PostgreSQL                | به `ext/pgsql` در PHP نیاز دارد                                                                                                                   |
| SQLite                    | به `ext/pdo` در PHP با پشتیبانی از SQLite نیاز دارد (فقط برای 3PD در دسترس است؛ CMS با آن اجرا نمی‌شود)                                        |
| **تصویر**                 |                                                                                                                                                  |
|                           | به `ext/gd` در PHP نیاز دارد                                                                                                                      |
|                           | به `ext/fileinfo` در PHP نیاز دارد                                                                                                                |
| **نشست**                  |                                                                                                                                                  |
| APC                       | در PHP 5.3 یا 5.4 به `ext/apc`، در PHP 5.5 یا 5.6 به `ext/apcu` نیاز دارد و در PHP 7.x پشتیبانی نمی‌شود (توجه: این مورد باید بررسی شود) |
| Memcache                  | به `ext/memcache` در PHP و یک سرور Memcache نیاز دارد (توجه: افزونه Memcache با PHP 7.x سازگار نیست)                                           |
| Memcached                 | به `ext/memcached` در PHP و یک سرور Memcached نیاز دارد                                                                                            |
| Wincache                  | به `ext/wincache` در PHP نیاز دارد (فقط ویندوز)                                                                                                   |
| XCache                    | به `ext/xcache` در PHP نیاز دارد                                                                                                                  |
| **بهبودهای اختیاری**      |                                                                                                                                                  |
| **رشته**                  |                                                                                                                                                  |
| mbstring                  | برای استفاده کتابخانه phputf8 از توابع بومی، `ext/mbstring` در PHP را فعال کنید                                                                  |

*ترجمه‌شده توسط openai.com*