<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_templateDetails.xml",
    "title": "\u0641\u0627\u06cc\u0644 templateDetails.xml \u0642\u0627\u0644\u0628 Cassiopeia",
    "description": " ",
    "author": ""
}
-->

## مکان و هدف

می‌توانید نمونه‌ای از فایل `templateDetails.xml` را در بخش
**سیستم → قالب‌های سایت → جزئیات و فایل‌های Cassiopeia** مشاهده کنید. همچنین
اگر دلیل موجهی دارید، می‌توانید آن را همان‌جا ویرایش کنید. در غیر این صورت، آن
را دست‌نخورده بگذارید! هر قالبی چنین فایلی دارد و یک قالب فرزند در ابتدا فقط از
ساختاری شامل همین یک فایل تشکیل می‌شود.

فایل `templateDetails.xml` شامل داده‌هایی است که جوملا! برای مدیریت و نمایش قالب
به آن‌ها نیاز دارد. این داده‌ها شامل فراداده‌هایی برای ارائه اطلاعات درباره قالب،
مکان پوشه‌ها و فایل‌ها، موقعیت‌های ماژول قالب و گزینه‌های پیکربندی قابل انتخاب
توسط کاربر است. محتوای فایل templateDetails.xml از قالبی به قالب دیگر متفاوت
خواهد بود.

## فایل templateDetails.xml قالب Cassiopeia

فایل‌های با قالب xml ساختاری کاملاً مشخص دارند. یک فایل xml باید
نحو صحیحی داشته باشد، در غیر این صورت کار نخواهد کرد!

### قالب XML

خط اول هر `templateDetails.xml` باید با تعریف doctype مربوط به XML آغاز شود.

خط بعد به جوملا! می‌گوید که داده‌های موجود در این فایل مربوط به یک افزونه قالب
سایت است. تمام داده‌های قالب درون تگ‌های باز و بسته قرار دارند.

```xml
<extension type="template" client="site">
...
</extension>
```

### فراداده

بخش نخست داده‌های قالب معمولاً اطلاعات قالب را تعریف می‌کند؛ برای مثال: نام‌ها،
تاریخ‌ها، اطلاعات تماس، حق‌نشر، شماره نسخه و توضیحات.

```xml
<extension version="3.1" type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
```

توجه کنید قالبی که می‌تواند قالب‌های فرزند داشته باشد، مقدار inheritable آن روی
1 تنظیم شده است. این مقدار برای قالب‌های فرزند روی 0 تنظیم می‌شود. این داده‌ها
در فهرست قالب‌های قالب‌ها: قالب‌ها (سایت)، همان‌طور که در زیر نشان داده شده،
استفاده می‌شوند.

![فهرست قالب‌های سایت](../../../fa/images/templates/cassiopeia-templatedetails-xml/01-templates-list.png)

توضیحات شامل یک کلید زبان است، نه رشته متنی واقعی توضیحات. این کلید هنگام اجرا
با متنی که از یک فایل زبان دریافت می‌شود جایگزین خواهد شد. فایل‌های زبان در بخش
زبان `templateDetails.xml` تعریف می‌شوند.

![فرم ویرایش سبک قالب‌ها](../../../fa/images/templates/cassiopeia-templatedetails-xml/02-templates-edit-style.png)

### پوشه‌ها و فایل‌ها

پوشه‌ها و فایل‌های قالب Cassiopeia در دو مکان جداگانه ذخیره می‌شوند. فایل‌های php
و فایل‌های مرتبط در پوشه site/templates ذخیره می‌شوند. فایل‌های رسانه‌ای (css،
تصاویر، js و scss) در پوشه site/media ذخیره می‌شوند. این مکان‌ها در فایل xml به
صورت زیر تعریف شده‌اند:

```xml
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
```

این همان الگویی است که در تمام قالب‌های مدرن جوملا 4 و 5 مشاهده می‌شود. ساختار
آن را می‌توان در فرم قالب‌ها: سفارشی‌سازی (Cassiopeia) مشاهده کرد:

![صفحه سفارشی‌سازی قالب‌ها برای Cassiopeia](../../../fa/images/templates/cassiopeia-templatedetails-xml/03-templates-customise-cassiopeia.png)

### موقعیت‌های ماژول

موقعیت‌های ماژول موجود به شکل زیر تعریف می‌شوند:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

هر تگ یک موقعیت ماژول ایجاد می‌کند که از فهرست موقعیت‌ها در فرم ویرایش ماژول
در دسترس است. قالب ساده فهرست موقعیت‌ها باعث می‌شود سفارشی‌سازی آن آسان باشد.
برای مثال، برای افزودن یک موقعیت ماژول جدید به فهرست **در یک قالب فرزند**،
کافی است یک تگ جدید درون تگ مربوطه اضافه کنید و برای آن نامی یکتا با استفاده از
حروف کوچک انگلیسی و بدون فاصله تعیین کنید. به خاطر داشته باشید که این کار فقط
موقعیت را به فرم‌های ویرایش ماژول اضافه می‌کند و برای نمایش موقعیت جدید در بخش
سمت کاربر، به توسعه اضافی در فایل‌های دیگر قالب نیاز است.

Cassiopeia به اندازه کافی موقعیت قالب دارد! اگر فکر می‌کنید به یک موقعیت اضافی
نیاز دارید، احتمالاً اشتباه می‌کنید. به یاد داشته باشید که هر تعداد ماژول را
می‌توان به یک موقعیت اختصاص داد و در صفحه فهرست ماژول‌ها مرتب کرد. موقعیت‌های
موجود:

![نمودار موقعیت‌های قالب Cassiopeia](../../../fa/images/templates/cassiopeia-templatedetails-xml/04-cassiopeia-template-positions.png)

همچنین می‌توانید موقعیت‌های ماژول را در هر قالبی مشاهده کنید: از مسیر
**سیستم → قالب‌های سایت**، دکمه گزینه‌ها را در نوار ابزار انتخاب کنید.
در فرم گزینه‌ها، فیلد پیش‌نمایش موقعیت‌های ماژول را روی فعال تنظیم کنید.
ذخیره و بستن را انتخاب کنید. به سایت خود بروید و ‎?tp=1‎ را به انتهای هر نشانی
اینترنتی اضافه کنید (یا اگر قبلاً در نشانی اینترنتی یک ‎?‎ وجود دارد، ‎&tp=1‎ را
اضافه کنید). جوملا همه موقعیت‌های قالب موجود، حتی موقعیت‌هایی را که استفاده
نشده‌اند، نمایش خواهد داد:

![موقعیت‌های قالب Cassiopeia](../../../fa/images/templates/cassiopeia-templatedetails-xml/05-templates-template-positions-by-tp.png)

### زبان‌ها

فایل‌های زبان امکان ترجمه متن‌های ثابت موجود در قالب را فراهم می‌کنند. فایل
tpl_cassiopeia.ini شامل ترجمه‌های کلید به متن برای متن‌هایی است که توسط کاربر
مشاهده خواهند شد. فایل tpl_cassiopeia.sys.ini شامل ترجمه‌های کلید به متن برای
متن‌هایی است که توسط مدیر مشاهده خواهند شد.

```xml
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
```

فایل‌های زبان پیش‌فرض انگلیسی GB در
site/language/en-GB/ ذخیره می‌شوند. زبان‌های دیگر نیز به‌طور مشابه در فایل‌هایی
با کد زبان ISO مناسب ذخیره خواهند شد؛ برای مثال fr-FR برای زبان فرانسوی در
فرانسه یا de-DE برای زبان آلمانی در آلمان (که ممکن است با آلمانی سوئیسی و
آلمانی اتریشی متفاوت باشد).

### گزینه‌ها

یک قالب ممکن است گزینه‌های نمایشی‌ای ارائه دهد که مدیر بتواند آن‌ها را
در فرم «قالب: ویرایش سبک» انتخاب کند. برای مثال، زبانهٔ پیشرفتهٔ قالب
Cassiopeia به مدیر اجازه می‌دهد برند را تغییر دهد، یک لوگو اضافه کند،
یک طرح قلم انتخاب کند و موارد بیشتری را تنظیم نماید.

![فرم ویرایش سبک قالب، زبانهٔ پیشرفته](../../../fa/images/templates/cassiopeia-templatedetails-xml/06-templates-edit-style-advanced.png)

گزینه‌های قالب درون ساختاری تعریف می‌شوند که فیلدهایی را در مجموعه‌فیلدها
ایجاد می‌کند. هر مجموعه‌فیلد به‌صورت یک زبانه در فرم ویرایش نمایش داده می‌شود. این
همان ساختاری است که زبانهٔ پیشرفتهٔ نشان‌داده‌شده در بالا را ایجاد می‌کند.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
                ...
            </fieldset>
        </fields>
    </config>
```

گزینه‌های منفرد با برچسب `<field>` تعریف می‌شوند. هر `<fieldset>`
و هر پارامتر `<field>` درون یک `<fieldset>`، به نام یکتایی نیاز دارد که با
ویژگی **name** تعریف می‌شود. این نام، خود پارامتر را
مشخص می‌کند و برای ارسال تنظیمات به فایل‌های بخش جلویی استفاده می‌شود. هر پارامتر همچنین
شامل یک ویژگی **label** و یک ویژگی **description** است. متن برچسب در کنار پارامتر در
صفحهٔ تنظیمات نمایش داده می‌شود تا مشخص کند این تنظیم برای چه منظوری استفاده می‌شود؛
همچنین می‌توان اطلاعات جزئی‌تر را در توضیحات درج کرد.

یک فیلد پارامتر می‌تواند تقریباً هر نوع ورودی فرم، همراه با
گزینه‌های مربوط به آن، باشد. این نوع با ویژگی **type** انتخاب می‌شود. هر
گزینهٔ ضروری، مانند انتخاب‌های دکمهٔ رادیویی یا فهرست انتخاب، در
برچسب‌های `<option>` تعریف می‌شود. نام کلاس‌های CSS را می‌توان با ویژگی **class** تعریف کرد و
یک مقدار پیش‌فرض را می‌توان با استفاده از ویژگی **default** تعیین کرد.

در زیر، تعریف گزینه‌ها در قالب پیش‌فرض Cassiopeia آمده است. در
این مثال، همهٔ برچسب‌ها، توضیحات و گزینه‌ها از تعریف‌های رشتهٔ زبانی موجود در فایل‌های زبان
که در بخش قبلی تعریف شدند، و همچنین برخی از هستهٔ Joomla!، استفاده می‌کنند؛ بنابراین می‌توانند
در صورت نیاز به زبان‌های مختلف ترجمه شوند.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
```

در این مثال، برچسب `<fieldset name="advanced">` همهٔ
پارامترها را دربر می‌گیرد و از ویژگی **name** برای
ایجاد زبانهٔ *Advanced* در رابط کاربری استفاده می‌کند. برای
ایجاد یک زبانهٔ دیگر در رابط کاربری، فقط به یک برچسب `<fieldset>` دیگر
با ویژگی **name** متفاوت نیاز است. با در نظر گرفتن این موضوع، ایجاد هر تعداد
زبانه و پارامتر اضافی که در یک قالب لازم باشد، نسبتاً ساده است.

یکی از کاربردهای احتمالی پارامترهای اضافی، در بازنویسی‌ها یا چیدمان‌های
قالب‌های والد یا فرزند است.

## خلاصه

این فایل templateDetails.xml است که توسط Cassiopeia استفاده می‌شود:

```xml
<?xml version="1.0" encoding="utf-8"?>
<extension type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
</extension>
```

*ترجمه‌شده توسط openai.com*