<!--
{
    "source": "https://docs.joomla.org/J4.x:Language_Overrides",
    "title": "\u0628\u0627\u0632\u0646\u0648\u06cc\u0633\u06cc\u200c\u0647\u0627\u06cc \u0632\u0628\u0627\u0646",
    "description": " ",
    "author": ""
}
-->

## محل قرارگیری فایل‌های زبان

بیشتر فایل‌های زبان جوملا! در پوشه‌های زبان قرار دارند؛ یکی در ریشه
سایت و دیگری در پوشه مدیریت. هر زبان زیرپوشه مخصوص خود را بر اساس
کدهای زبان استاندارد RFC3066 دارد. هر افزونه ترجمه‌های خود را با نامی
برگرفته از نام افزونه ذخیره می‌کند. چند نمونه:

    siteroot/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.sys.ini

فایل‌ها شامل خط‌هایی هستند که از یک کلید و ترجمه آن تشکیل شده‌اند:

    COM_CONTENT="Articles"
    COM_CONTENT_ADD_NEW_MENU_ITEM="New Menu Item"
    COM_CONTENT_ARTICLE_CONTENT="Content"
    COM_CONTENT_ARTICLES_TABLE_CAPTION="Table of Articles"
    COM_CONTENT_ARTICLES_TITLE="Articles"

کد PHP جوملا از کلید استفاده می‌کند. این کلید در زمان اجرا با متن
ترجمه‌شده جایگزین می‌شود. فایل ‎.ini شامل ترجمه‌های مورد استفاده
افزونه است. فایل‌های sys.ini شامل ترجمه‌هایی هستند که جوملا برای مدیریت
افزونه استفاده می‌کند. ممکن است یک فایل زبان شامل صدها خط باشد.

به افزونه‌های شخص ثالث توصیه می‌شود فایل‌های زبان خود را در پوشه‌های
زبان داخل افزونه ذخیره کنند. در این صورت، اگر مدیر تصمیم به حذف یک زبان
بگیرد، فایل‌ها در امان خواهند بود. نمونه:

    siteroot/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.sys.ini

**هرگز فایل زبان اصلی جوملا! یا فایل زبان افزونه‌های شخص ثالث را ویرایش
نکنید! هر تغییری که ایجاد کنید در به‌روزرسانی بعدی از بین خواهد رفت.
اگر می‌خواهید عبارت هر مورد زبانی را تغییر دهید، از مؤلفه رسمی
بازنویسی زبان استفاده کنید.**

بازنویسی‌های زبان، جایگزین ترجمه‌های کلیدهای زبان اصلی یا افزونه‌ها
هستند. این‌ها ترجمه‌های جداگانه، یک یا دو مورد، هستند، نه یک فایل کامل!
تمام بازنویسی‌های زبان مربوط به یک زبان در یک فایل ذخیره می‌شوند:

    siteroot/language/overrides/en-GB.override.ini
    siteroot/language/overrides/fr-FR.override.ini
    siteroot/language/overrides/de-DE.override.ini

    siteroot/administrator/language/overrides/en-GB.override.ini
    siteroot/administrator/language/overrides/fr-FR.override.ini
    siteroot/administrator/language/overrides/de-DE.override.ini

### ترتیب بارگذاری زبان

در هر بار بارگذاری صفحه، ترجمه‌های زبان en-GB ابتدا بارگذاری می‌شوند.
این کار تضمین می‌کند که هیچ کلیدی توسط کاربران سایت مشاهده نشود. اگر
زبان دیگری در حال استفاده باشد، ترجمه‌های آن زبان در مرحله بعد بارگذاری
می‌شوند و جایگزین ترجمه‌های en-GB می‌گردند. زبان‌های دیگر معمولاً در
ایجاد ترجمه‌ها از en-GB عقب‌تر هستند؛ بنابراین کاربران ممکن است گاهی
کلمات یا عبارت‌هایی را به انگلیسی، در میان متن زبان خود، مشاهده کنند.

در نهایت، ترجمه‌ها از فایل بازنویسی زبان بارگذاری می‌شوند. این امکان را
فراهم می‌کند که سایت برای شرایط محلی از کلمات یا عبارت‌های جایگزین
استفاده کند.

## بازنویسی‌های زبان

گاهی ممکن است بخواهید یک مورد زبانی ترجمه‌شده را با عبارتی مناسب‌تر
برای شرایط محلی جایگزین کنید. یک مورد رایج زمانی است که یک بازنویسی
قالب یا چیدمان ایجاد می‌کنید و می‌خواهید محتوایی اضافه کنید که از یک
کلید زبان جدید استفاده می‌کند. نمونه زیر موردی را نشان می‌دهد که در
چیدمان خروج از سیستمِ ماژول ورود، متنی اضافه شده است؛ این موضوع در
مقاله چیدمان‌های قالب توضیح داده شده است. چیدمان جایگزین دارای این کد
است:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

برای سایتی چندزبانه که از انگلیسی، فرانسوی و آلمانی استفاده می‌کند، کد
باید به شکل زیر تغییر کند:

```html
<p class="text-center">
<?php echo Text::_('TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT')?><br><?php echo $endTime; ?>
</p>
```

توجه: اگر آموزش چیدمان‌های قالب را دنبال کرده باشید، ممکن است از قبل
کلیدی با نام TPL_CASSIOPEIA_MOD_LOGIN_LAYOUT_EXPIRES داشته باشید که به
صورت Expires ترجمه می‌شود. اما این کلید در
siteroot/administrator/language/overrides استفاده می‌شود.

اکنون می‌توان کلید جدید را به هر زبان ترجمه کرد. ترجمه‌ها در
siteroot/language/overrides ذخیره خواهند شد.

- **System **→** Manage panel **→** Language Overrides** را انتخاب کنید.
- زبان و محل **Site** را انتخاب کنید.
- دکمه **New** را انتخاب کرده و فرم را تکمیل کنید. در این مثال، کلید
  زبان **TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT** و متن می‌تواند
  **Your session will expire at** باشد.
- فرم را ذخیره کرده و ببندید.
- فرایند ترجمه را برای هر زبان تکرار کنید.

![فرم ویرایش بازنویسی‌های زبان](../../../fa/images/languages/language-overrides/01-language-overrides-edit.png)

در نهایت، بررسی کنید که ترجمه اعمال شده باشد.

![نتیجه بازنویسی در فرم ورود سایت](../../../en/images/languages/language-overrides/02-language-overrides-custom-logout.png)

*ترجمه‌شده توسط openai.com*