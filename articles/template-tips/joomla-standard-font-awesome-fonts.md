<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_Standard_Font_Awesome_Fonts",
    "title": "\u0641\u0648\u0646\u062a\u200c\u0647\u0627\u06cc \u0622\u06cc\u06a9\u0648\u0646 Font Awesome",
    "description": " ",
    "author": ""
}
-->

## آیکون‌ها در قالب‌های استاندارد

قالب‌های استاندارد، Cassiopeia (سایت) و Atum (بخش مدیریت)، مجموعه‌ای از آیکون‌های رایگان Font Awesome را ارائه می‌کنند.
به دلایل تاریخی، دو کلاس CSS متفاوت برای دسترسی به آیکون‌ها داریم. همچنین کلاس *پیشوند* Font Awesome برای آیکون‌های استاندارد ***Joomla*** و آیکون‌های ***برند*** متفاوت است.

## نحوه استفاده از آیکون‌ها

### آیکون‌های استاندارد Font Awesome

آیکون‌های Font Awesome را می‌توان در HTML به هر یک از شکل‌های زیر استفاده کرد:

```html
    <i class="fa fa-!name!"></i>
    <i class="fa fa-!name! large-icon"></i>
    <i class="fa fa-!name!" style="font-size: 48px;"></i>

    <span class="fa fa-!name! large-icon"></span>
```

استفاده از عنصر `<i>` دارای کلاس‌ها، نسبت به عنصر `<span>` ترجیح داده می‌شود!

لطفاً `!name!` را با یکی از نام‌های آیکون موجود در فهرست **FA Icons - Joomla** جایگزین کنید. اگر کلاس یا سبک اندازه فونت مشخص نشده باشد، فونت آیکون هم‌اندازه محفظه خود (پاراگراف، فهرست، عنوان و ...) خواهد بود.

کلاس واقعی `fa-!name!` با یک کلاس پیشوند همراه است. کلاس پیشوند `fa` مخفف `fas` است که آن نیز مخفف `fa-solid` است و می‌توان به‌جای آن از `fa-solid` استفاده کرد.

### آیکون‌های برند Font Awesome

آیکون‌های برند Font Awesome در بخش نخست نام کلاس با آیکون‌های استاندارد تفاوت دارند؛ این بخش به‌جای `fa`، `fab` است.

```html
    <i style="font-size: 48px;" class="fab fa-!name!"></i>

    <span class="fab fa-!name! large-icon"></span>
```

لطفاً `!name!` را با یکی از نام‌های آیکون موجود در فهرست **FA Icons - Brands** جایگزین کنید.

بخش پیشوند `"fab"` است که مخفف `"fa-brands"` است و می‌توان به‌جای آن از `"fa-brands"` استفاده کرد.

### جایگزین‌های Font Awesome برای آیکون‌های IcoMoon

آیکون‌های J3! (IcoMoon) با زیرمجموعه کوچک‌تری از آیکون‌های Font Awesome جایگزین شده‌اند. می‌توان از آن‌ها به شکل‌های زیر استفاده کرد:

```html
    <i style="font-size: 48px;" class="icon-!name!"></i>

    <span class="icon-!name! large-icon"></span>
```

لطفاً `!name!` را با یکی از نام‌های آیکون موجود در فهرست **FA Icons - IcoMoon** جایگزین کنید.

بخش پیشوند `icon-` است (برای مثال `icon-calendar` و `icon-file`). هر یک از شکل‌های زیر آیکون Joomla! را نمایش می‌دهد:

```html
    <span class="icon-joomla large-icon"></span>

    <span class="icon-joomla" style="font-size:24px;"> </span>
```

## اندازه فونت

از آنجا که آیکون‌ها فونت هستند، می‌توانید اندازه آن‌ها را با افزودن عبارت `class` یا `style` کنترل کنید. باید کلاس را در فایل شیوه‌نامه .css یا .less خود تعریف کنید.

## منابع CSS

در جوملا، فایل‌های CSS را می‌توان در مسیرهای زیر یافت:

قالب Atum:

```
    media\templates\administrator\atum\css\vendor\fontawesome-free\fontawesome.css
```

قالب Cassiopeia:

```
    media/system/css/joomla-fontawesome.css

    media/system/scss/joomla-fontawesome.scss 
```

## آیکون‌های موجود در Joomla!

Font Awesome Free 6.7.2

لطفاً فهرست‌های جداگانه زیر را ببینید:

- آیکون‌های استاندارد Font Awesome جوملا
- آیکون‌های برند Font Awesome
- آیکون‌های جایگزین Font Awesome برای Icomoon
*ترجمه‌شده توسط openai.com*