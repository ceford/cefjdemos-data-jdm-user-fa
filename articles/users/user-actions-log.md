<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Actions_Log",
    "title": "\u06af\u0632\u0627\u0631\u0634 \u0641\u0639\u0627\u0644\u06cc\u062a\u200c\u0647\u0627\u06cc \u06a9\u0627\u0631\u0628\u0631\u0627\u0646",
    "description": " ",
    "author": ""
}
-->

## مقدمه

مؤلفهٔ گزارش فعالیت‌های کاربران (com_actionlogs) زیرساختی برای ایجاد
گزارش حسابرسی از فعالیت‌های وب‌سایت فراهم می‌کند. فعالیت‌هایی که ثبت
می‌شوند را مدیر سایت می‌تواند به‌دقت تنظیم کند. افزونه‌های شخص ثالث قادر
هستند برای افزودن پیام‌های سفارشی یا پردازش اقدامات استاندارد مدیر توسط
سیستم، به این مؤلفه متصل شوند.

**توجه:** تنها کاربران ارشد به مؤلفهٔ گزارش فعالیت‌های کاربران دسترسی دارند.

## گزارش فعالیت‌های کاربران

برای مشاهدهٔ فهرست گزارش فعالیت‌های کاربران:

- از منوی مدیریت، **کاربران → گزارش فعالیت‌های کاربران** را انتخاب کنید.

![صفحهٔ فهرست گزارش فعالیت‌های کاربران](../../../fa/images/users/user-actions-log/01-user-actions-log-list.png)

در این صفحه، یک کاربر ارشد نمایی کلی از تمام فعالیت‌های کاربران انجام‌شده
در یک سایت دارد.

- خروجی موارد انتخاب‌شده به‌صورت CSV: این دکمه فقط موارد انتخاب‌شده در
  فهرست قابل مشاهده را خروجی می‌گیرد.
- خروجی همه به‌صورت CSV: این دکمه همهٔ رکوردها را خروجی می‌گیرد. فیلترها
  نادیده گرفته می‌شوند.
- حذف: این دکمه موارد انتخاب‌شده را حذف می‌کند.
- پاک‌سازی گزارش: این دکمه همهٔ ورودی‌های گزارش را حذف می‌کند.
- گزینه‌ها: یک فرم پیکربندی برای تنظیم گزینه‌های ثبت گزارش.

## گزینه‌ها

فرم «گزارش فعالیت‌های کاربران: گزینه‌ها» به کاربر ارشد اجازه می‌دهد
رویدادهایی را که باید ثبت شوند و همچنین درج نشانی‌های IP در داده‌های گزارش
را انتخاب کند.

![صفحهٔ گزینه‌های گزارش فعالیت‌های کاربران](../../../fa/images/users/user-actions-log/02-user-actions-log-options.png)

## افزونه‌ها

سیستم ثبت فعالیت از تعدادی افزونه استفاده می‌کند:

### گزارش فعالیت - جوملا

در صورت فعال‌بودن، این افزونه اقدامات اصلی کاربران، از جمله اقداماتی مانند
ورود/خروج، به‌روزرسانی مطلب و افزودن ماژول را ثبت می‌کند. این افزونه
پارامتری ندارد.

### سیستم - گزارش فعالیت‌های کاربران

در صورت فعال‌بودن، این افزونه تعداد روزهایی را تعیین می‌کند که پس از آن
گزارش‌ها حذف خواهند شد. مقدار صفر به این معناست که گزارش‌ها هرگز به‌صورت
خودکار حذف نمی‌شوند.

### حریم خصوصی - گزارش‌های فعالیت

در صورت فعال‌بودن، این افزونه داده‌های گزارش فعالیت را برای درخواست حریم
خصوصی یک کاربر خروجی می‌گیرد.

## ماژول آخرین فعالیت‌ها

این ماژول فقط برای کاربران ارشد در داشبورد خانه نمایش داده می‌شود.

![ماژول گزارش فعالیت‌های کاربران](../../../fa/images/users/user-actions-log/03-user-actions-log-module.png)

## نحوهٔ اتصال یک افزونه به سیستم

لطفاً با بهبود یا اصلاح این بخش، آن را ویرایش کنید.

### اسکریپت نصب مؤلفه

افزونه را به جدول (`#__action_logs_extensions`) اضافه کنید تا در پیکربندی
گزارش‌های فعالیت کاربران نمایش داده شود.
```php
            $extension = 'com_mycomponent';
            $db = Factory::getDbo();
            $db->setQuery(' INSERT into #__action_logs_extensions (extension) VALUES ('.$db->Quote($extension).') ' );
            try {
                // If it fails, it will throw a RuntimeException
                $result = $db->execute();
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

پیکربندی افزونه را به جدول (`#__action_log_config`) اضافه کنید تا داده‌های
فعالیت‌های شما ثبت شوند.
```php
           $logConf = new stdClass();
            $logConf->id = 0;
            $logConf->type_title = 'transaction';
            $logConf->type_alias = $extension;
            $logConf->id_holder = 'id';
            $logConf->title_holder = 'trans_desc';
            $logConf->table_name = '#__mycomponent_transaction';
            $logConf->text_prefix = 'COM_MYCOMPONENT_TRANSACTION';

            try {
                // If it fails, it will throw a RuntimeException
                // Insert the object into the table.
                $result = Factory::getDbo()->insertObject('#__action_log_config', $logConf);
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

البته بهتر است بررسی‌هایی انجام دهید تا مطمئن شوید رکورد از قبل وجود
نداشته باشد.

### راهنمای مؤلفه

در این مثال، راهنمای مؤلفه برای ذخیره‌سازی فعالیت‌ها استفاده می‌شود.
```php
       /**
         * Record transaction details in log record
         * @param   object  $user    Saves getting the current user again.
         * @param   int     $tran_id  The transaction id just created or updated
         * @param   int     $id  Passed id reference from the form to identify if new record
         * @return  boolean True
         */
        public static function recordActionLog($user = null, $tran_id = 0, $id = 0)
        {
                // get the component details such as the id
            $extension =  MycomponentHelper::getExtensionDetails('com_mycomponent');
            // get the transaction details for use in the log for easy reference
            $tran = MycomponentHelper::getTransaction($tran_id);
            $con_type = "transaction";
            if ($id === 0) { $type = 'New '; } else { $type = 'Update '; }

            $message = array();
            $message['action'] = $con_type;
            $message['type'] = $type . $tran->tran_type . ' - '.$tran->tran_desc . ' $' . $tran->tran_amount;
            $message['id'] = $tran->id;
            $message['title'] = $extension->name;
            $message['extension_name'] = $extension->name;
            $message['itemlink'] = "index.php?option=com_mycomponent&task=transaction.edit&id=".$tran->id;
            $message['userid'] = $user->id;
            $message['username'] = $user->username;
            $message['accountlink'] = "index.php?option=com_users&task=user.edit&id=".$user->id;

            $messages = array($message);

            $messageLanguageKey = Text::_('COM_MYCOMPONENT_TRANSACTION_LINK');
            $context = $extension->name.'.'.$con_type;

            $fmodel = MycomponentHelper::getForeignModel('Actionlog', 'ActionlogsModel');

            $fmodel->addLog($messages, $messageLanguageKey, $context, $user->id);

            return true;
        }

        /**
         * Get the Model from another component for use
         * @param   string  $name    The model name. Optional. Default to my own for safety.
         * @param   string  $prefix  The class prefix. Optional
         * @param   array   $config  Configuration array for model. Optional
         * @return object   The model
         */
        public function getForeignModel($name = 'Transaction', $prefix = 'MycomponentModel', $config = array('ignore_request' => true))
        {
            \Joomla\CMS\MVC\Model\ItemModel::addIncludePath(JPATH_ADMINISTRATOR . '/components/com_actionlogs/models', 'ActionlogsModelActionlog');
            $fmodel = \Joomla\CMS\MVC\Model\ItemModel::getInstance($name, $prefix, $config);

            return $fmodel;
        }
```

### فرم تراکنش بخش کاربری

اکنون که پایه‌ها آماده شده‌اند، فقط باید فرایند را فعال کنیم.
ما اطلاعات مربوط به تراکنشی را که ایجاد یا به‌روزرسانی می‌شود ثبت می‌کنیم و
مدلی به نام `transactionform.php` داریم. در متد Save است که می‌خواهیم یک
گزارش ثبت کنیم.
```php
       // So the code above this point checks and does what it should do and then after the successful save of the record, we check for the parameter setting to see if logging is required, we pass key elements to recordActionLog.
            $table = $this->getTable();

            if ($table->save($data) === true) {

                /* ---------------------------------------------------------------- */
                // trigger transaction log if required
                $act_log = $params->get('act_log', 0);
                if ($act_log && $table->id) {
                    // gather information and log in a new action log record
                    MycomponentHelper::recordActionLog($user, $table->id, $data['id']);
                }
                /* ---------------------------------------------------------------- */

                return $table->id;
            } else {
                return false;
            }
```

### فایل زبان

در نهایت، برای کمک به فهرست گزارش فعالیت در بخش مدیریت جوملا، می‌خواهیم
برخی عناصر کلیدی داده را برای نمایش در فایل زبان
en-GB/com_mycomponent.ini تنظیم کنیم.
```ini
    COM_MYCOMPONENT_TRANSACTION_LINK="User {username} created a transaction ( {type} )"
```

*ترجمه‌شده توسط openai.com*

