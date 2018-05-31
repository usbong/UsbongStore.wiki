As of 10/4/17, UsbongStore has a command to auto email it's users.

To use it:

(1) go to web directory:

`cd /xxx/UsbongStore/usbong_store`

(2) Do either (a) or (b):

(a) If you want the command that functions in the same way as the "Send Email" button on the Auto-email admin page, run this command:

    `php index.php auto-email/autoemail run`

Note: This will immediately send an existing email if it's set "Kick Time" or the time when Auto-email should automatically send the email has already passed. 

(b) If you want to enable Auto-email to automatically send emails based on the set schedule without the person having to click the "Send Email" button on the Auto-email admin page or do (a), run this command:

        (i) `crontab -e`

        (i) Add this in your server's crontab:

        `# Replace [PATH] with the absolute location of UsbongStore/usbong_store/index.php`

        `# This executes the auto email script every fifteen minutes`

        `00,15,30,45 * * * * php /[PATH]/UsbongStore/usbong_store/index.php auto-email/autoemail run`

Note: If you set the "Kick Time" or the time when Auto-email should automatically send the email at 10:01:00 (hours:minutes:seconds), the server will execute the auto email script to send it at 10:15:00.

# Logging

(1) To enable logging, set $config['log_threshold'] of application/config/config.php to at least 3.

(2) When the setting above is used, you should be able to see the log in UsbongStore/usbong_store/application/logs/log-YYYY-MM-DD.php

`INFO - 2017-10-04 15:17:28 --> AutoEmail: SETTING QUEUE to ACTIVE:`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> auto_email_schedule_id = 1`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> customer_ids           = 2 to 3`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> max_send               = 20`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> protocol               = smtp`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> smtp_host              = smtp.gmail.com`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> smtp_user              = zentlim@gmail.com`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> smtp_crypto            = ssl`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> smtp_port              = 465`

`INFO - 2017-10-04 15:17:28 --> AutoEmail:  |--> mailpath               = /usr/sbin/sendmail`

`INFO - 2017-10-04 15:17:28 --> AutoEmail: Sending email to zent_lim@yahoo.com`

`INFO - 2017-10-04 15:17:33 --> AutoEmail: Sending email to zent_lim@yahoo.com`

`INFO - 2017-10-04 15:17:36 --> AutoEmail: QUEUE SET to DONE.`

(3) Please ensure that two kinds of users have write access to the log directory: UsbongStore/usbong_store/application/logs/.

   (a) Command Line User: for people who are kicking the script using command line

   (b) Apache User: for people who are kicking the script using web interface

   (c) Depending on how your server is set up, the Command Line User may be different from the Apache User. In which case, a file created by Command Line User may NOT be updated by Apache User. In such a case, the script will run successfully but no logging will be done.

Server Configuration

(1) Code Igniter by default uses unix sendmail for its email library.

    (a) To check if it's installed, run the ff and see if it returns path:

        Command: which sendmail
        Result: /usr/sbin/sendmail

    (b) If it's not installed, please install depending on your OS.

(2) Gmail SMTP server requires php open ssl. This is typically installed by default.

(3) Using your preferred database management tool, please configure settings inside usbong_store.auto_email_setting. Shown are three items you need to configure.

    (a) smtp_user: what email would you like to use to send out emails?

    (b) smtp_pass: what is the password used by 'smtp_user'?

    (c) mailpath: where is sendmail installed in server?

    (d) sender_alias: what name would you like for the sender email?

# Email Configuration

(1) If you are using gmail to send out emails, you need to adjust security settings to allow Code Igniter to interface with your SMTP server.

(2) For more information, please see [Allowing Less Secure Apps to Access Your Account > Change Account Access for Less Secure Apps > Option 2](https://support.google.com/accounts/answer/6010255).

# Code Igniter Configuration

(1) Set encryption_key field in application/config/config.php. This is used to encrypt url data when someone tries to unsubscribe.

`// https://codeigniter.com/user_guide/libraries/encryption.html`

`// this is used for auto-email/unsubscribe`

`$config['encryption_key'] = hex2bin('X...Y');`

(2) Specify your timezone in application/config/config.php.

`// specify PHP timezone`

`date_default_timezone_set('Asia/Hong_Kong');`

(3) Set auto-email routes in application/config/routes.php.

`// routing rules are needed cause auto-email controllers are located in controllers/auto-email instead of controllers/`

`$route['auto-email']                               = 'auto-email/administer/index';`

`$route['auto-email/administer/(:num)']             = 'auto-email/administer/index/$1';`

`$route['auto-email/queue/(:num)/(:num)']           = 'auto-email/administer/queue/$1/$2';`

`$route['auto-email/create/template/(:num)']        = 'auto-email/administer/create/template/$1';`

`$route['auto-email/create/data']                   = 'auto-email/administer/create/data';`

`$route['auto-email/create/products/(:num)/(:any)'] = 'auto-email/administer/create/products/$1/$2';`

`$route['auto-email/create/products/(:num)']        = 'auto-email/administer/create/products/$1';`

`$route['auto-email/create/save']                   = 'auto-email/administer/create/save';`

`$route['auto-email/preview/(:num)']                = 'auto-email/administer/preview/$1';`

`$route['auto-email/unsubscribe/(:any)']            = 'auto-email/administer/unsubscribe/$1';`

# Safety Features

(1) Memory Overuse Protection

    The script will process usbong_store.auto_email_setting.max_send emails per script call. This is to prevent memory overuse.

    Feel free to change the setting as you see fit. By default, it's set to 20.

(2) Error Handling

    The script is smart enough to terminate when an error occurs.

    (a) Email batches are recorded in usbong_store.auto_email_schedule.

        For example, the first batch of broadcast is set from users 1 to 50.

        For example, the second batch of broadcast is set from users 51 to 100.

    (b) When an error occurs for user 23 on the first batch, the script will terminate safely for that batch and set that batch to status 'ERROR'.

    (c) It will then be smart enough to process the second batch (skipping the first batch) on the next script call.

    (d) The first batch will only resume after an admin looks at the error and sets the batch from status 'ERROR' to 'QUEUED'.