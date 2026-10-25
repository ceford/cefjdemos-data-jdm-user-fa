<!--
{
    "source": "https://docs.joomla.org/J5.x:Schema_org",
    "title": "\u0645\u0642\u062f\u0645\u0647\u200c\u0627\u06cc \u0628\u0631 Schema\u0647\u0627",
    "description": " ",
    "author": ""
}
-->

## قطعه‌های غنی

قطعه‌های غنی (که با نام *نتایج غنی* نیز شناخته می‌شوند) نتایج عادی جست‌وجوی گوگل هستند که داده‌های اضافی در آن‌ها نمایش داده می‌شود. این داده‌های اضافی معمولاً از داده‌های ساختاریافته موجود در HTML یک صفحه جمع‌آوری می‌شوند. انواع رایج قطعه‌های غنی شامل بررسی‌ها، دستورهای آشپزی و رویدادها هستند. قطعه‌های غنی می‌توانند به وب‌سایت‌ها کمک کنند تا در نتایج جست‌وجو متمایز شوند، کلیک‌های بیشتری جذب کنند و پیش از ورود کاربران، درک بهتری از محتوا به آن‌ها ارائه دهند.

جوملا قطعه‌های غنی را با استفاده از JSON-LD پیاده‌سازی می‌کند. این یک نمادگذاری جاوااسکریپت است که درون یک تگ `<script>` در عنصر `<head>` یک صفحه HTML قرار می‌گیرد. نشانه‌گذاری با متن قابل مشاهده برای کاربر درهم‌آمیخته نیست. محتوای قطعه‌ها در فیلدهای فرمی که با افزونه‌ها پیاده‌سازی شده‌اند وارد می‌شود.

## Schema.org

>Schema.org یک فعالیت مشارکتی و جامعه‌محور است که مأموریت آن ایجاد، نگهداری و ترویج Schemaها برای داده‌های ساختاریافته در اینترنت، صفحات وب، پیام‌های ایمیل و فراتر از آن است.

داده‌های ساختاریافته قالبی استانداردشده برای سازمان‌دهی و نمایش اطلاعات در وب هستند. این داده‌ها روشی برای توصیف محتوا و معنای داده‌ها به‌صورت ساختاریافته فراهم می‌کنند و درک و پردازش اطلاعات را برای موتورهای جست‌وجو و سایر برنامه‌ها آسان‌تر می‌سازند. اطلاعات دقیق‌تر در [وب‌سایت Schema.org](https://schema.org/) موجود است.

## پیاده‌سازی در جوملا

در جوملا، قطعه‌های غنی با استفاده از نشانه‌گذاری داده‌های ساختاریافته مبتنی بر Schemaهای Schema.org تولید می‌شوند. هر نوع Schema به‌عنوان یک افزونه جداگانه پیاده‌سازی شده است. این کار امکان معماری ماژولارتر و قابل‌گسترش‌تری را فراهم می‌کند. هر افزونه مسئول تولید نشانه‌گذاری Schema برای نوع خاصی از محتوا است و در نتیجه انعطاف‌پذیری و گزینه‌های سفارشی‌سازی بیشتری فراهم می‌شود. این امر مشارکت توسعه‌دهندگان شخص ثالث در توسعه قابلیت‌های داده‌های ساختاریافته جوملا را آسان‌تر می‌کند.

برای شروع، به **سیستم -> افزونه‌ها** بروید و افزونه *System - Schema.org* را فعال کنید. اگر این افزونه فعال نباشد، حتی در صورت فعال بودن همه افزونه‌های جداگانه، هیچ زبانه Schema در فرم ویرایش مقاله وجود نخواهد داشت.

![فهرست افزونه‌های Schema](../../../fa/images/schemas/introduction-to-schema-org/01-schema-plugins-list.png)

### ویرایش افزونه System - Schema.org

- **نوع پایه** انتخاب کنید که وب‌سایت شما نماینده یک سازمان است یا یک شخص.
- **نام** نام سازمان یا شخصی را که وب‌سایت نماینده آن است وارد کنید.
- **تصویر** تصویر شرکت یا تصویر شخصی خود را اضافه کنید.
- **حساب‌های شبکه‌های اجتماعی** حساب‌های شبکه‌های اجتماعی شرکت یا شخصی خود را اضافه کنید. برای افزودن ردیف‌های بیشتر به فرم، دکمه سبز دارای علامت به‌علاوه را انتخاب کنید.
- **ذخیره و بستن** را انتخاب کنید.

![ویرایش افزونه سیستم Schema.org](../../../fa/images/schemas/introduction-to-schema-org/02-edit-system-schema-org-plugin.png)

### ویرایش یک مقاله

به هر یک از مقاله‌های خود بروید و فیلدهای فرم Schema را تکمیل کنید. اگر *نوع Schema* روی *هیچ‌کدام*، یعنی مقدار پیش‌فرض، تنظیم شده باشد، فیلدی برای تکمیل وجود ندارد. هر Schema را انتخاب کنید تا فهرستی از فیلدهای مناسب آن Schema را ببینید. تصویر زیر مقاله‌ای را نشان می‌دهد که Schema مقاله برای آن انتخاب شده است:

![فرم ویرایش Schema مقاله](../../../fa/images/schemas/introduction-to-schema-org/03-schema-form-in-an-article.png)

### خروجی

چیزی مرتبط با Schema را در صفحه وب مشاهده نخواهید کرد. بااین‌حال، اگر کد منبع صفحه را بررسی کنید، ورودی یک اسکریپت را مانند نمونه زیر خواهید دید:

```json
	<script type="application/ld+json">{
    "@context": "https://schema.org",
    "@graph": [
        {
            "@type": "Organization",
            "@id": "http://localhost/jcms-testing/#/schema/Organization/base",
            "name": "Joomla Documentation Team",
            "url": "http://localhost/jcms-testing/"
        },
        {
            "@type": "WebSite",
            "@id": "http://localhost/jcms-testing/#/schema/WebSite/base",
            "url": "http://localhost/jcms-testing/",
            "name": "JCMS Testing",
            "publisher": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            }
        },
        {
            "@type": "WebPage",
            "@id": "http://localhost/jcms-testing/#/schema/WebPage/base",
            "url": "http://localhost/jcms-testing/index.php/en/article-en-gb",
            "name": "Article (en-gb)",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebSite/base"
            },
            "about": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            },
            "inLanguage": "en-GB",
            "breadcrumb": {
                "@id": "http://localhost/jcms-testing/#/schema/BreadcrumbList/139"
            }
        },
        {
            "@type": "Article",
            "headline": "Article Schema Test",
            "description": "Latin text used to simulate layouts.",
            "author": {
                "@type": "person",
                "name": "Superman"
            },
            "@id": "http://localhost/jcms-testing/#/schema/com_content/article/1",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebPage/base"
            }
        }
    ]
}</script>
```

می‌توانید داده‌های ساختاریافته خود را از طریق [صفحه آزمایش داده‌های ساختاریافته](https://developers.google.com/search/docs/appearance/structured-data) گوگل آزمایش کنید.

## افزونه‌های موجود

| افزونه | توضیحات |
|--------|-------------|
| افزونه Article | نقطه شروع استفاده از schema.org |
| افزونه Blogposting | برای محتوای پست وبلاگ |
| افزونه Book | برای محتوای کتاب |
| افزونه Custom | برای ورود مستقیم کد JSON-LD |
| افزونه Event | برای محتوای رویداد |
| افزونه JobPosting | برای محتوای آگهی شغلی |
| افزونه Organization | برای محتوای شرکت و سازمان |
| افزونه Person | برای محتوای شخص |
| افزونه Recipe | برای محتوای دستور آشپزی |

*ترجمه‌شده توسط openai.com*