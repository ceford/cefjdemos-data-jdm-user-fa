<!--
{
    "source": "https://docs.joomla.org/Localhost",
    "title": "Schema.org - \u0633\u0641\u0627\u0631\u0634\u06cc",
    "description": " ",
    "author": ""
}
-->

## هدف

افزونهٔ طرح‌وارهٔ سفارشی برای وارد کردن اطلاعات سفارشی در قالب خام JSON-LD استفاده می‌شود. این افزونه یک نوع Schema Org نیست.

یک فرم ویرایش مقاله را باز کنید و زبانهٔ Schema را انتخاب کنید تا یک نوع Schema را انتخاب کرده و داده‌های مربوط به آن نوع را تنظیم کنید. اگر یک نوع Schema در فهرست وجود نداشته باشد، ممکن است افزونهٔ آن غیرفعال باشد. مقادیری که باید در هر فیلد وارد شوند، عمدتاً گویا هستند.

این نمونه‌ای از یک rich snippet دست‌ساز است:

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "name": "Your Article Title",
  "description": "A brief description of the article.",
  "timeRequired": "PT5M"
}
```

ویژگی *timeRequired* مدت‌زمان تخمینی مطالعه را در قالب مدت‌زمان ISO 8601 نشان می‌دهد. در این مورد، PT5M به معنای *۵ دقیقه* است.

## تصویر نمونه

در زیر نمونه‌ای از یک فیلد طرح‌وارهٔ سفارشی در فرم ویرایش مقاله آمده است.

![فرم ویرایش طرح‌وارهٔ سفارشی](../../../fa/images/schemas/custom/01-edit-schema-custom.png)

*ترجمه‌شده توسط openai.com*

