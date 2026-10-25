<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "\u0628\u0627\u0632\u0646\u0648\u06cc\u0633\u06cc \u0642\u0627\u0644\u0628 \u0646\u0645\u0648\u0646\u0647",
    "description": " ",
    "author": ""
}
-->

## نمایش خودکار فیلدها

هر یک از فیلدهای موجود گزینه‌ای با عنوان *نمایش خودکار* دارد که
می‌توان آن را روی یکی از موارد زیر تنظیم کرد:

* بعد از عنوان
* قبل از محتوای نمایشی
* بعد از محتوای نمایشی
* عدم نمایش خودکار

اگر آخرین مورد انتخاب شود، فیلد نمایش داده نمی‌شود؛ مگر اینکه
برای مدیریت نمایش آن، یک بازنویسی قالب ایجاد کنید. همچنین می‌توانید
`{field ID}` را در یک مقاله اضافه کنید تا فیلد را در هر جایی که می‌خواهید
قرار دهید. اما باید به یاد داشته باشید که این کار را در هر مقاله انجام دهید.

این مثال نحوه ایجاد یک بازنویسی قالب برای یک مخاطب را نشان می‌دهد. این
روش‌ها برای مؤلفه‌های محتوا و کاربر نیز کاربرد دارند.

## ایجاد بازنویسی قالب

از منوی مدیریت:

* **سیستم / قالب‌های سایت / جزئیات و فایل‌های Cassiopeia** را انتخاب کنید.
* زبانه **ایجاد بازنویسی‌ها** را انتخاب کنید.
* از پنل *مؤلفه‌ها*، گزینه **com_contact** را انتخاب کنید.
* **Contact** را از فهرست نماهای موجود انتخاب کنید. این طرح‌بندی مربوط به
  یک مخاطب منفرد است.

در پنل **ویرایشگر**:
* **html / com_contact / contact / default.php** را انتخاب کنید؛ این فایل
  طرح‌بندی کلی صفحه یک مخاطب منفرد را تعیین می‌کند.
* در این فایل به پایین پیمایش کنید و مجموعه‌ای از بلوک‌های `<php if (...) : ?>` را
  مشاهده کنید. هرکدام بسته به تنظیمات مخاطب، بخشی از متن را نمایش داده یا
  پنهان می‌کند.
* خطوط حاوی
```
    <?php echo $this->item->event->afterDisplayTitle; ?> (line 73)
    <?php echo $this->item->event->beforeDisplayContent; ?> (line 98)
    <?php echo $this->item->event->afterDisplayContent; ?> (line 189)
```

را مشاهده کنید.

بسته به مقدار فیلد «نمایش خودکار»، یکی از این متغیرها یا هیچ‌کدام از آن‌ها
مقداردهی می‌شود.

## استفاده از فیلدها در بازنویسی

تمام فیلدهای مربوط به مورد فعلی از طریق ویژگی
`$this->item->jcfields` در دسترس هستند؛ این ویژگی آرایه‌ای است که داده‌های
زیر را برای هر فیلد نگهداری می‌کند (این مثال مربوط به یک فیلد ویرایشگر است):

```php
    Array
    (
        [4] => stdClass Object
            (
                [id] => 4
                [title] => article-editor
                [name] => article-editor
                [checked_out] => 0
                [checked_out_time] => 0000-00-00 00:00:00
                [note] =>
                [state] => 1
                [access] => 1
                [created_time] => 2017-04-07 12:08:59
                [created_user_id] => 856
                [ordering] => 0
                [language] => *
                [fieldparams] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [buttons] =>
                                [width] =>
                                [height] =>
                                [filter] =>
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [params] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [hint] =>
                                [render_class] =>
                                [class] =>
                                [showlabel] => 1
                                [disabled] => 0
                                [readonly] => 0
                                [show_on] =>
                                [display] => 2
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [type] => editor
                [default_value] =>
                [context] => com_content.article
                [group_id] => 0
                [label] => article-editor
                [description] =>
                [required] => 0
                [language_title] =>
                [language_image] =>
                [editor] =>
                [access_level] => Public
                [author_name] => Super User
                [group_title] =>
                [group_access] =>
                [group_state] =>
                [value] => Bar
                [rawvalue] => Bar
            )
    )
```

## نمایش فیلد

از تابع `FieldsHelper::render()` برای نمایش هر فیلد استفاده می‌شود. ابتدا یک
عبارت `use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;` را به
فهرست عبارت‌های `use` در بالای فایل بازنویسی اضافه کنید:

```php
defined('_JEXEC') or die;

use Joomla\CMS\Helper\ContentHelper;
use Joomla\CMS\HTML\HTMLHelper;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Layout\FileLayout;
use Joomla\CMS\Layout\LayoutHelper;
use Joomla\CMS\Plugin\PluginHelper;
use Joomla\CMS\Router\Route;
use Joomla\Component\Contact\Site\Helper\RouteHelper;
use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;
```

سپس هر جا که می‌خواهید فیلدها را در قالب خود قرار دهید، از کد زیر استفاده کنید:
```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo FieldsHelper::render($field->context, 'field.render', array('field' => $field)); ?><br>
<?php endforeach ?>
```

یا برای یک بازنویسی خام که برچسب را ترجمه نمی‌کند:

```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo $field->label . ':' . $field->value; ?><br>
<?php endforeach ?>
```

## بارگذاری فیلدهای منفرد

برای افزودن فیلدهای منفرد به محتوای خود، ابتدا با استفاده از فیلد **نام**،
نام‌های مشخصی برای فیلدهای سفارشی خود انتخاب کنید؛ از این نام برای ارجاع
مستقیم به فیلد در کد بازنویسی استفاده خواهد شد. در زبانه `Options`، در فیلد
`Automatic Display` گزینه **خیر** را انتخاب کنید تا فیلد به‌صورت خودکار در
هیچ‌یک از موقعیت‌های استاندارد نمایش داده نشود.

سپس برای فعال کردن دسترسی مستقیم با نام به فیلدهای سفارشی در یک بازنویسی،
کد زیر را در ابتدای فایل خود قرار دهید. این کار را باید در هر فایل PHP
بازنویسی که می‌خواهید فیلدهای سفارشی منفرد را در آن قرار دهید، انجام دهید.

```php
<?php foreach($this->item->jcfields as $jcfield) {
    $this->item->jcFields[$jcfield->name] = $jcfield;
} ?>
```

در نهایت، باید کد قرار دادن فیلد را در محلی که می‌خواهید برچسب یا مقدار
فیلد نمایش داده شود، اضافه کنید.

برای افزودن **برچسب** فیلد به بازنویسی خود، کد زیر را درج کنید و
`name-of-field` را با نام فیلد جایگزین کنید.

```php
<?php echo $this->item->jcFields['name-of-field']->label; ?>:&nbsp;
```

برای افزودن **مقدار** فیلد به بازنویسی خود، کد زیر را درج کنید و
`name-of-field` را با نام فیلد جایگزین کنید.

```php
<?php echo $this->item->jcFields['name-of-field']->rawvalue; ?>
```

می‌توانید این کد را به هر بخشی از بازنویسی خود اضافه کنید. مثال‌ها:
محتوای یک div، ویژگی src در یک برچسب `img`، داخل ویژگی یک کلاس CSS،
و موارد دیگر.

*ترجمه‌شده توسط openai.com*