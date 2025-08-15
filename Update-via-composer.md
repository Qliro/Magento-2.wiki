You can use the composer to update the module using the next steps
### 1. Check available versions
From your Magento root directory, run:
```
composer show --all qliro/module-qliroone
```
This command outputs all available versions of the module.

### 2. Update composer.json version requirements
In your `composer.json` (located in project root), you have your project requirements for qliro module versioning.
The example: 
```
"qliro/module-qliroone": "^1.6"
```
Update the requirements (if needed) according to [composer docs](https://getcomposer.org/doc/articles/versions.md).

### 3. Update composer package
From your Magento root directory, run:
```
 qliro/module-qliroone
```
### 4. Run magento deploy scripts
From your Magento root directory, run:
```
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
```
If Magento is put into production mode, deploy the static content:
```
php bin/magento setup:static-content:deploy
```

> [!IMPORTANT]
> The list of the files that will be changed after the update:
```
composer.json (if the actions from #2 step were done)
composer.lock
```