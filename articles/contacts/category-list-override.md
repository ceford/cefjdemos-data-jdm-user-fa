<!--
{
    "source": "https://docs.joomla.org/category-list-override.md",
    "title": "\u0628\u0627\u0632\u0646\u0648\u06cc\u0633\u06cc \u0641\u0647\u0631\u0633\u062a \u062f\u0633\u062a\u0647\u200c\u0628\u0646\u062f\u06cc",
    "description": "\u0646\u062d\u0648\u0647 \u0627\u06cc\u062c\u0627\u062f \u0628\u0627\u0632\u0646\u0648\u06cc\u0633\u06cc \u0642\u0627\u0644\u0628 \u0628\u0631\u0627\u06cc \u0628\u0647\u0628\u0648\u062f \u0686\u06cc\u062f\u0645\u0627\u0646 \u0641\u0647\u0631\u0633\u062a\u06cc \u0627\u0632 \u0645\u062e\u0627\u0637\u0628\u0627\u0646 \u062f\u0631 \u06cc\u06a9 \u062f\u0633\u062a\u0647\u200c\u0628\u0646\u062f\u06cc \u0631\u0627 \u0628\u06cc\u0627\u0645\u0648\u0632\u06cc\u062f ",
    "author": ""
}
-->

## فهرست مخاطبان در یک دسته‌بندی

چیدمان پیش‌فرض مخاطبان در یک دسته‌بندی توسط قالبی در کد مؤلفهٔ 
com_contacts کنترل می‌شود. چیدمان پیش‌فرض به این شکل است:

![کمیتهٔ فرهنگی با استفاده از چیدمان و سبک پیش‌فرض](../../../en/images/contacts/category-list-override/01-contacts-culture-committee.png)

ممکن است این فقط یک نظر شخصی باشد، اما از نظر من چیدمان پیش‌فرض مخاطبان چندان 
رضایت‌بخش نیست. مشکلات من:

* تصاویر پرترهٔ اصلی ۵۰۰ پیکسل عرض داشتند و بیش از حد جلب توجه می‌کردند.
* نام مخاطب به اندازهٔ کافی برجسته نیست.
* فهرست نشانه‌گذاری‌شدهٔ جزئیات شخصی عنوانی ندارد و جداافتاده به نظر می‌رسد.
* نقش فرد عنوانی ندارد.
* فیلدهای نشانی و کد پستی وجود ندارند.
* اطلاعات مکان ناقص است.
* اطلاعات هر مخاطب در یک جدول چیده شده و در صفحه‌های باریک بسیار فشرده است.

پس چگونه آن را مطابق سلیقهٔ خودم اصلاح کنم؟ راه‌حل من ایجاد یک بازنویسی قالب 
و افزودن چند سبک سفارشی است. نتیجه به این شکل است:

![کمیتهٔ کسب‌وکار با استفاده از بازنویسی قالب و سبک‌های سفارشی](../../../en/images/contacts/category-list-override/02-contacts-business-committee.png)

## بازنویسی چیدمان قالب

پوشهٔ com_contact/tmpl/category شامل سه فایل PHP است: default.php،
default_children.php و default_items.php. آخرین فایل در این فهرست، چیدمان جدولی فهرست را در خود دارد.

فایل‌های بازنویسی از مسیر System / Site Templates / Cassiopeia
Details and Files / Create Overrides ایجاد می‌شوند. com_contact و سپس category
را انتخاب کنید. سپس پوشهٔ html شامل com_contact/category و سه فایل قالب
ذکرشده در بالا خواهد بود. 

### تغییر فایل default.php به mydefault.php

فایل `default.php` شامل خطی است که مشخص می‌کند برای هر رکورد جداگانه از کدام چیدمان استفاده شود. این فایل را برای ویرایش انتخاب کرده و آن را به 
`mydefault.php` تغییر نام دهید (یا به‌جای `my` از هر پیشوند دلخواهی استفاده کنید). در نام فایل از زیرخط استفاده نکنید!

بعداً وقتی به فرم Contacts / Category / Edit بروید، فیلد
Layout در زبانهٔ Options به شما امکان می‌دهد بین چیدمان مؤلفه و چیدمان
بازنویسی‌شدهٔ خود انتخاب کنید. این بخش به این شکل است:

```
---From Global Options---
  Use Global
---From Component---
  Default
---From cassiopeia Template---
  mydefault

```

### ویرایش فایل mydefault.php

خط ۲۰ فایل `mydefault.php` شامل عبارت `$this->subtemplatename = 'items';` است.
`items` را به `myitems` تغییر دهید تا خطوط ۱۸ تا ۲۳ به شکل زیر باشند:

```html
<div class="com-contact-category">
    <?php
        $this->subtemplatename = 'myitems';
        echo LayoutHelper::render('joomla.content.category_default', $this);
    ?>
</div>
```

### تغییر فایل default_items.php به mydefault_myitems.php

فایل `default_items.php` چیدمان هر مخاطب را در خود دارد. برای حفظ امکان استفاده از چیدمان اصلی، باید نام آن تغییر کند. بخش اول نام اهمیت ندارد. این بخش `myitems` است که در فایل
`mydefault.php` به آن اشاره شده و برای چیدمان استفاده می‌شود.

### ویرایش فایل mydefault_myitems.php

بخش `<table>...</table>` این فایل خطوط ۸۵ تا ۲۰۴ را در بر می‌گیرد. برای بازنویسی چیدمان، نشانه‌گذاری جدول را با نشانه‌گذاری شبکهٔ Bootstrap زیر جایگزین کردم. در صفحه‌های باریک، سه ستون زیر یکدیگر قرار می‌گیرند. در صفحه‌هایی با عرض بیشتر از ۷۶۸ پیکسل، ستون‌ها کنار یکدیگر قرار می‌گیرند. نشانه‌گذاری اصلاح‌شده، فیلدهای سفارشی را به زیر نام مخاطب منتقل کرده است.

```
<div class="container-fluid text-center border border-2">
<?php $nrows = 0; foreach ($this->items as $i => $item) : ?>
    <?php if ($item->published !== 1 ||
        (!empty($item->publish_up) && strtotime($item->publish_up) > strtotime(Factory::getDate())) ||
        (!empty($item->publish_down) && strtotime($item->publish_down) < strtotime(Factory::getDate()))) { continue; } ?>
        <div class="row cat-list-row<?php echo $nrows % 2; $nrows += 1; ?> align-items-center">
            <div class="col-12 col-md-3">
                <?php if ($this->params->get('show_image_heading')) : ?>
                    <?php if ($item->image) : ?>
                        <?php echo LayoutHelper::render(
                            'joomla.html.image',
                            [
                                'src'   => $item->image,
                                'alt'   => 'official image of ' . $item->name,
                                'class' => 'contact-thumbnail img-thumbnail',
                            ]
                        ); ?>
                    <?php endif; ?>
                <?php endif; ?>
            </div>
            <div class="col-12 col-md-3">
                <div class="parliament-committee-fields">
                <a href="<?php echo Route::_(RouteHelper::getContactRoute($item->slug, $item->catid, $item->language)); ?>">
                    <span class="fs-2"><?php echo $this->escape($item->name); ?></span>
                </a>
                    <?php echo $item->event->beforeDisplayContent; ?>
                </div>
            </div>
            <div class="col-12 col-md-6 text-start">
                <?php if ($this->params->get('show_position_headings') && !empty($item->con_position)) : ?>
                    <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_POSITION_LABEL'); ?></strong><br>
                    <?php echo $item->con_position; ?><br>
                <?php endif; ?>
                <?php if ($this->params->get('show_suburb_headings')) : ?>
                    <?php $location = []; ?>
                    <?php if (!empty($item->address)) : ?>
                        <?php $location[] = $item->address; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->suburb)) : ?>
                        <?php $location[] = $item->suburb; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->state)) : ?>
                        <?php $location[] = $item->state; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->postcode)) : ?>
                        <?php $location[] = $item->postcode; ?>
                    <?php endif; ?>
                        <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_ADDRESS_LABEL'); ?></strong><br>
                    <?php echo implode("<br>\n", $location); ?><br>
                <?php endif; ?>
                <?php if (!empty($item->misc)) : ?>
                    <?php echo $item->misc; ?>
                <?php endif; ?>
            </div>
        </div>
    <?php endforeach; ?>
</div>
```

## سبک‌دهی

کلاس‌های سبک Bootstrap را می‌توان در فایل `mydefault_myitems.php` تعریف کرد.
برای نمونه، از `<span class="fs-2">...</span>` برای افزایش اندازهٔ قلم نام مخاطب استفاده می‌شود. سبک‌های دیگری را نیز می‌توان در فایل `user.css` افزود؛
برای مثال، سفارشی‌سازی فهرست‌های نشانه‌گذاری‌شده‌ای که فقط درون برچسبی با کلاس
`contactList` نمایش داده می‌شوند.

در ادامه، سبک‌هایی که در فایل user.css وارد شده‌اند تا چیدمان
کمیتهٔ کسب‌وکار نشان‌داده‌شده در بالا به دست آید، آمده است.

```
.contact-thumbnail {
  max-width: 200px;
  margin-right: 1rem;
}
a:has(.contact-thumbnail) {
  font-weight: 700;
  font-size: larger;
}
#contactList ul {
  list-style-type: none;
  padding-left: 0;
}
.cat-list-row0 {
  background-color: #efefef;
}
.cat-list-row0:hover, .cat-list-row1:hover  {
  background-color: #ddd;
}
div.parliament-committee-fields {
  text-align: left;
  margin-top: 1rem;
}
div.parliament-committee-fields ul.fields-container {
  list-style-type: none;
  padding-left: 0;
}
div.parliament-committee-fields ul.fields-container span.field-label {
  font-weight: 700;
}
```

*ترجمه‌شده توسط openai.com*