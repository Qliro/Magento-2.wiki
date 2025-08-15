> [!WARNING]  
> Backup first: create a full DB + code backup before you start.

## 1. Remove from composer 
From your Magento root directory, run:
```
composer remove qliro/module-qliroone
``` 
## 2. Run Magento setup steps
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
### 3. Purge Qliro One data from the database (tables + config)
> [!WARNING]  
> Do these actions if you want to remove qliro data as well
The Qliro module creates its own tables. Drop them if they still exist:
```sql
DROP TABLE IF EXISTS qliroone_link;
DROP TABLE IF EXISTS qliroone_log;
DROP TABLE IF EXISTS qliroone_om_status;
DROP TABLE IF EXISTS qliroone_order_lock;
DROP TABLE IF EXISTS qliroone_recurring_info;
```
The Qliro module adds columns to the existing magento tables. Drop them: 
```sql
ALTER TABLE sales_order DROP COLUMN  recurring_parent_id;
ALTER TABLE sales_order DROP COLUMN  qliroone_fee;
ALTER TABLE sales_order DROP COLUMN  qliroone_fee_refunded;
ALTER TABLE sales_order DROP COLUMN  base_qliroone_fee_refunded;
ALTER TABLE sales_order DROP COLUMN  qliroone_fee_invoiced;
ALTER TABLE sales_order DROP COLUMN  base_qliroone_fee_invoiced;
ALTER TABLE sales_order DROP COLUMN  qliroone_fee_tax;
ALTER TABLE sales_order DROP COLUMN  base_qliroone_fee_tax;
ALTER TABLE quote_address DROP COLUMN  qliroone_fee;
ALTER TABLE quote_address DROP COLUMN  base_qliroone_fee;
ALTER TABLE quote_address DROP COLUMN  qliroone_fee_tax;
ALTER TABLE quote_address DROP COLUMN  base_qliroone_fee_tax;
ALTER TABLE sales_invoice DROP COLUMN  qliroone_fee;
ALTER TABLE sales_invoice DROP COLUMN  base_qliroone_fee;
ALTER TABLE sales_invoice DROP COLUMN  qliroone_fee_tax;
ALTER TABLE sales_invoice DROP COLUMN  base_qliroone_fee_tax;
ALTER TABLE sales_creditmemo DROP COLUMN  qliroone_fee;
ALTER TABLE sales_creditmemo DROP COLUMN  base_qliroone_fee;
ALTER TABLE sales_creditmemo DROP COLUMN  qliroone_fee_tax;
ALTER TABLE sales_creditmemo DROP COLUMN  base_qliroone_fee_tax;
```

Clean configuration values that were stored under the module’s paths (safe approach: remove any config keys that contain `qliroone`):
```sql
DELETE FROM core_config_data WHERE path LIKE '%qliroone%' or path like '%qlirounifaun%' or path like '%qliroingrid%';
```

## 4. Verification Checklist 
* `composer show | grep qliro` returns nothing
* `bin/magento module:status` | grep Qliro returns nothing
* No `qliroone_%` tables remain in the database
* No `core_config_data` rows with `path LIKE '%qliroone%' or path like '%qlirounifaun%' or path like '%qliroingrid%'`;

> [!IMPORTANT]
> The list of the files that will be changed after the removal:
```
composer.json
composer.lock
app/etc/config.php
```
> [!WARNING]
> If you had customizations (plugins/observers) relying on Qliro classes, custom-developed modules that require Qliro module, remove or refactor those as well to avoid DI compile errors. 
