# Overview
This WordPress setup has been modified to work on **Localhost** and **Production** enviroments, so this package includes modified versions of:

* wp-admin/install.php
* wp-admin/setup-config.php
* wp-config-sample.php

Additionally an **htaccess** template was created to generate the final one. _(Some systems may hide this file, disable that before copy)_
* .htaccess-sample

The default theme installed is:
* WebsiteBase

English & Spanish are pre-installed including theme translations:
* wp-content/languages/themes/websitebase-es_ES.mo
* wp-content/languages/themes/websitebase-es_ES.mo

The base plugins installed are:
* Akismet Anti-Spam
* Admin Menu Editor
* Advanced Custom Fields
* Classic Editor
* Custom Post Type UI
* Enhaced Context Help
* Gutenberg Editor
* Loco Translate
* Login reCaptcha
* Mail SMTP
* Migrate DB
* Resize Image After Upload
* Simple Custom Post Order
* Simple History
* TinyMCE
* User Role Editor

# Install
Simply load the website folder _(wordpress)_ on **Localhost** and **Production**, and follow the installation steps. You will be notified about the data required to setup WordPress. If you install on **Localhost** enviroment, you can leave the **Production** not filled and viceversa, and edit them later _(in wp-config.php and .htaccess files)_.

The setup will require the next data:
* Database name (local server)
* Database username (local server)
* Database password (local server)
* Database host (local server)
* Main directory (local server)
* Database name (production server)
* Database username (production server)
* Database password (production server)
* Database host (production server)
* Main directory (production server)
* Table prefix (if you want to run more than one WordPress in a single database)
* Cron jobs (disable scheduled tasks in order to automate things like posts, updates, etc...)
* Force https (forces https protocol on production domain)
* Force www (forces www on production domain)

_**Note:** Is recommended to create the database in `utf8mb4_unicode_ci` collation._