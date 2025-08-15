Magento 2 use the Composer to manage the module package and the library. Composer is a dependency manager for PHP. Composer declares the libraries your project depends on and will manage (install/update) them for you.

### Check Composer Status
Check if your server has composer installed by running CLI command:
```
composer –v
```

If your server doesn’t have the composer install, you can easily [install it](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx). 

## Installation 
### 1. Require the module via Composer
From your Magento root directory, run:
```
composer require qliro/module-qliroone
```
> This will pull the module directly from GitHub’s repository and install the latest version suitable for your application 

### 2. Enable the module and update Magento
When the previous command is finished you can activate the extension, clean the caches, and deploy the content in your Magento environment using the following commands:
```
php bin/magento module:enable Qliro_QliroOne
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
```
If Magento is put into production mode, deploy the static content:
```
php bin/magento setup:static-content:deploy
```

> [!NOTE]
> The installation is done. You can proceed with configuring. 

> [!IMPORTANT]
> The list of the files that will be changed after the install:
```
composer.json
composer.lock
app/etc/config.php
```