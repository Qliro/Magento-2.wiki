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

> [!CAUTION]
> The Qliro One module for Magento 2 should be installed, updated, or removed using Composer. This ensures that dependencies are managed correctly and that the module is integrated seamlessly into your Magento environment.
> Installing the Qliro One module directly into `app/code` is **not recommended**.  
> **Reasons:**
> - **No automatic updates** – Code in `app/code` must be manually replaced or patched, which increases maintenance effort and the risk of outdated code.
> - **No dependency management** – Composer ensures that the correct versions of required libraries are installed; `app/code` bypasses this check.
> - **Risk of inconsistency** – Overwriting files manually can lead to mismatches between environments (dev/staging/production).
> - **Harder to roll back** – Composer allows easy reversion to a previous version; `app/code` does not.
> - **Best practice** – Magento recommends keeping third-party modules in `vendor/` (managed by Composer) for better deployment and CI/CD compatibility.