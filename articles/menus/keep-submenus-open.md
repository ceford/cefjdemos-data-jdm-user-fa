<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "\u0628\u0627\u0632 \u0646\u06af\u0647 \u062f\u0627\u0634\u062a\u0646 \u0632\u06cc\u0631\u0645\u0646\u0648\u0647\u0627",
    "description": " ",
    "author": ""
}
-->

یک ماژول منو می‌تواند برای نمایش یک منوی افقی (معمولاً در بالای صفحه) یا یک منوی عمودی (معمولاً در نوار کناری، چپ یا راست) استفاده شود. در یک منوی افقی (بالا)، باز نگه داشتن زیرمنو مطلوب نیست. به همین دلیل، رفتار پیش‌فرض ماژول منو این است که زیرمنوها را هنگام بارگذاری صفحه ببندد.

## رفتار تغییر وضعیت *باز*

با این حال، در یک منوی عمودی (نوار کناری)، اغلب مطلوب است که وقتی زیرمنو شامل گزینه منوی فعال است، باز بماند. در جوملا 6.0 یک کلاس CSS جدید با نام `nav-active-open` معرفی شد تا امکان کنترل باز شدن خودکار زیرمنوها هنگام بارگذاری صفحه برای گزینه منوی فعال را فراهم کند. اکنون با تنظیم این کلاس می‌توان به این هدف دست یافت. این کلاس از طریق بخش مدیریت در ماژول تنظیم می‌شود.

![تنظیم کلاس منو در بخش مدیریت برای nav-active-open جهت باز ماندن تغییر وضعیت منوی فعال](../../../fa/images/menus/keep-submenus-open/01-menu-class-setting.png)

## چگونه یک منوی نوار کناری بدون تغییر وضعیت بازشونده ایجاد کنیم

اگر می‌خواهید همه زیرمنوها باز بمانند، به تغییر وضعیت بازشونده نیاز ندارید. در عوض، از یک [بازنویسی قالب](jdocmanual?article=user/templates/template-overrides) استفاده کنید.

بازنویسی قالب موردنظر به این صورت انجام می‌شود:

1. ابتدا در منوی مدیریت، گزینه System → Templates → Site Templates را انتخاب کنید و سپس مورد Cassiopeia Details and Files را انتخاب کنید. با این کار فرم Templates: Customise (Cassiopeia) باز می‌شود.

2. به زبانه Create Overrides بروید و mod_menu را انتخاب کنید:

![انتخاب بازنویسی قالب منوی ماژول](../../../fa/images/menus/keep-submenus-open/02-create-override-select-mod-menu.png)

با این کار همه فایل‌های چیدمان منو از ماژول منو در بازنویسی کپی می‌شوند. سپس به زبانه Editor بازگردید.

3. در زبانه Editor، ورودی‌های موجود در HTML → mod_menu را باز کنید. در اینجا فایل `default.php` را پیدا خواهید کرد. فایل را باز کنید و محتوای آن را در مکانی امن کپی کنید. فایل را ببندید.

4. یک فایل جدید در پوشه html → mod_menu ایجاد کنید. نام آن نباید شامل زیرخط باشد. در این مثال، نام فایل جدید `treedefault.php` است. این کار به شما امکان می‌دهد در هر یک از ماژول‌های منوی خود، چیدمان منوی پیش‌فرض یا این چیدمان جایگزین را انتخاب کنید. در فهرست زیر از فایل‌های بازنویسی، نسخه اصلی با رنگ قرمز و نسخه جایگزین جدید با رنگ سبز مشخص شده است.

![زبانه ویرایش بازنویسی mod_menu - باز کردن default.php](../../../fa/images/menus/keep-submenus-open/03-edit-mod-menu.png)

4. فایل چیدمان جدید را ویرایش کنید. مراحل زیر به ترتیب معکوس فهرست شده‌اند تا شماره خطوط در طول فرایند ویرایش حفظ شوند:

خط 104 را تغییر دهید تا شامل موارد زیر باشد:

```
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
```

این کار منو را باز نگه می‌دارد و به زیرمنوها تورفتگی اضافه می‌کند.

خطوط 98 تا 101 را با `break` جایگزین کنید

```php
                    echo '<button class="mod-menu__toggle-sub" aria-expanded="false">' .
                 break;
                    '<span class="icon-chevron-down" aria-hidden="true"></span>' .
                    '<span class="visually-hidden">' . Text::sprintf('MOD_MENU_TOGGLE_SUBMENU_LABEL', $item->title) . '</span>' .
                    '</button>';
```

خطوط 93 تا 94 را حذف کنید

```php
                    echo '<span class="icon-chevron-down" aria-hidden="true">' .
                        '</span></button>';
```

خطوط 66 تا 71 را حذف کنید

```php
    // The next item is deeper - add toggle only here it is a heading or separator
    if ($item->deeper && (int) $item->level === $startLevel && in_array($item->type, ['separator', 'heading'])) {
        // Add a toggle button.
        echo '<button class="mod-menu__toggle-sub" aria-expanded="false">';
    }
```

خطوط 15 تا 20 را حذف کنید

```php
/** @var Joomla\CMS\WebAsset\WebAssetManager $wa */
$wa = $app->getDocument()->getWebAssetManager();
$wa->getRegistry()->addExtensionRegistryFile('mod_menu');
$wa->usePreset('mod_menu.menu');
```

این فایل بازنویسی کامل `treedefault.php` است:

```
<?php

/**
 * @package     Joomla.Site
 * @subpackage  mod_menu
 *
 * @copyright   (C) 2009 Open Source Matters, Inc. <https://www.joomla.org>
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Helper\ModuleHelper;
use Joomla\CMS\Language\Text;

$tagId      = $params->get('tag_id', '') ?: 'mod-menu' . $module->id;
$id         = ' id="' . htmlspecialchars($tagId, ENT_QUOTES, 'UTF-8') . '"';
$startLevel = (int) $params->get('startLevel', 1);

// The menu class is deprecated. Use mod-menu instead
?>
<ul<?php echo $id; ?> class="mod-menu mod-list nav <?php echo $class_sfx; ?>">
<?php foreach ($list as $i => &$item) {
    $itemParams = $item->getParams();
    $class      = 'nav-item item-' . $item->id;

    if ($item->id == $default_id) {
        $class .= ' default';
    }

    if ($item->id == $active_id || ($item->type === 'alias' && $itemParams->get('aliasoptions') == $active_id)) {
        $class .= ' current';
    }

    if (in_array($item->id, $path)) {
        $class .= ' active';
    } elseif ($item->type === 'alias') {
        $aliasToId = $itemParams->get('aliasoptions');

        if (count($path) > 0 && $aliasToId == $path[count($path) - 1]) {
            $class .= ' active';
        } elseif (in_array($aliasToId, $path)) {
            $class .= ' alias-parent-active';
        }
    }

    if ($item->type === 'separator') {
        $class .= ' divider';
    }

    if ($item->deeper) {
        $class .= ' deeper';
    }

    if ($item->parent) {
        $class .= ' parent';
    }

    echo '<li class="' . $class . '">';

    switch ($item->type) :
        case 'separator':
        case 'component':
        case 'heading':
            require ModuleHelper::getLayoutPath('mod_menu', 'default_' . $item->type);
            break;
        default:
            require ModuleHelper::getLayoutPath('mod_menu', 'default_url');
            break;
    endswitch;

    // The next item is deeper.
    if ($item->deeper) {
        // Check type - add only on first level
        // @todo aria-label - set in menu item ???
        if ((int) $item->level === $startLevel) {
            switch ($item->type) {
                case 'heading':
                case 'separator':
                    break;

                default:
                    break;
            }
        }
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
    } elseif ($item->shallower) {
        // The next item is shallower.
        echo '</li>';
        echo str_repeat('</ul></li>', $item->level_diff);
    } else {
        // The next item is on the same level.
        echo '</li>';
    }
}
?></ul>
```

## نتیجه

نتیجه، یک فهرست ساده بدون قابلیت تغییر وضعیت برای ماژول منوی کناری است که در اینجا در سمت چپ نشان داده شده است:

![نتیجه با بازنویسی قالب - فهرست ساده بدون دکمه‌ها و قابلیت تغییر وضعیت](../../../fa/images/menus/keep-submenus-open/05-site-result.png)

*ترجمه‌شده توسط openai.com*

