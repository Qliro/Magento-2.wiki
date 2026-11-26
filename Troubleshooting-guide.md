Use this page to quickly diagnose and fix common Qliro One issues in Magento 2.

## Quick Checklist

- Module enabled for the correct **Website**:  
  `php bin/magento module:status | grep Qliro`
- [Configured in Admin](https://github.com/Qliro/Magento-2/wiki/Module-Configuration):  
  **Stores → Configuration → Sales → Payment Methods → Qliro One Checkout**
- **API Type** matches credentials (Sandbox vs Production)
- Site is **publicly accessible over HTTPS** (valid SSL) — callbacks must reach your server
- Clear caches & recompile after changes:  
```console
bin/magento setup:upgrade && bin/magento setup:di:compile && bin/magento cache:flush
```
- [Logs checked](https://github.com/Qliro/Magento-2/wiki/Logs):  
  - File: `var/log/qliroone.log`, `var/log/qliroone_error.log`  
  - DB: `qliroone_log` (structured module log)

## Iframe does not load

**Symptoms**
- Blank checkout or spinner never finishes
- Browser console errors (CORS/HTTPS/mixed content)

**Causes**
- Wrong **API Type** or invalid credentials
- Mixed content (HTTP assets on HTTPS page)
- Content Security Policy (CSP) blocking the Qliro domain

**Fix**
1. Set **API Type** correctly (Sandbox/Production) and re-enter API key/secret.  
2. Ensure the checkout page and all assets load over **HTTPS** only.  
3. Review browser console & web server error logs.  
4. If CSP is enforced, allow the hosts listed in [Content Security Policy](https://github.com/Qliro/Magento-2/wiki/Content-Security-Policy).

## Capture did not happen automatically

**Symptoms**
- Invoice/shipment created but no capture at Qliro

**Causes**
- Auto-capture toggles not enabled
- Asynchronous failures during invoice/shipment events
- Conflicting customizations or observers

**Fix**
1. Enable the desired triggers:  
   - **Trigger capture when invoice is created**  
   - **Trigger capture when shipment is created**  
2. Re-test and watch logs closely:
   - `var/log/qliroone.log`, `var/log/qliroone_error.log`
   - DB: `SELECT * FROM qliroone_log ORDER BY created_at DESC LIMIT 200;`
3. Temporarily disable custom observers/plugins that touch invoice/shipment.

## "Debug Mode" flooding logs / performance issues

**Symptoms**
- Huge log files, slower checkout in non-dev environments

**Fix**
- Turn **Debug Mode = No** in production.  
- Rotate/clean logs: `rm -f var/log/qliroone*.log*` (or via logrotate).  
- Keep **debug** only during investigation.

## "Eager Checkout Refreshes" causes inconsistent state

**Symptoms**
- Checkout totals or shipping selections not refreshing as expected
- Concurrency/locking issues

**Fix**
- **Disable "Eager Checkout Refreshes"** (not recommended to enable).  
- Re-test typical cart updates (qty, address, shipping).

## Nshift options not shown

**Symptoms**
- No nShift option selection in Qliro

**Causes**
- Cart contains **only virtual products** (by design, Nshift is not sent)
- Nshift not enabled or missing Checkout ID/parameters

**Fix**
1. If only virtuals are in the cart → expected; no freight selection shown.  
2. Otherwise, verify **Nshift: Enabled**, **Checkout ID**, and **Parameters**.  
3. Check `qliroone.log` for the Nshift payload 
```json
"ShippingConfiguration": {
    "Unifaun": {
        "CheckoutId": "[your_checkout_id from config]"
    }
},
```
4. Make sure nShift integration enabled in [Qliro One Checkout configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration#1-qliro-one-checkout-configuration) and [Shipping methods configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration#2-shipping-methods-configuration)

## Conflicts with other modules / overrides

**Symptoms**
- Checkout breaks after installing a new extension
- Class preference/around plugin recursion

**Fix**
1. Check DI & plugin conflicts:
   - `bin/magento setup:di:compile` (watch for errors)
2. Disable the suspect module, re-test Qliro checkout.  
3. Use plugins (interceptors) and events instead of class rewrites.

## Checkout page is not loaded. `PAYMENT_METHOD_NOT_CONFIGURED` message in logs 
**Symptoms**
- Checkout page is not loaded
- The message in logs: 
```json
"response": {
    "ErrorCode": "PAYMENT_METHOD_NOT_CONFIGURED",
    "ErrorMessage": "No configured payment methods were found for merchant XXX countryCode 'YY' and currencyCode 'ZZZ' ",
    "ErrorReference": "aca44130-7ef2-4061-95ac-XXXXXXXX"
}
```

**Fix**
Contact Qliro support to configure payment methods for your merchant account 

## `retired lock for dead process` message in logs

**Symptoms**

The message in logs (example): 
```log
[2025-06-25T08:25:51.317293+00:00] qliroone_logger.NOTICE: lock: retired lock for dead process 460 {"pid":"460","reference":"test12","tags":"","process_id":404} []
```

**Fix**

This is typically caused by server-level constraints such as:
- Unexpected PHP-FPM process termination
- OS-level process killing (e.g., OOM Killer or SIGKILL)
- Server restart during execution

Check your server health and do the actions to approve it

## `"regionId" is required` message in logs

**Symptoms**
The message in logs (example): 
```log
Please check the shipping address information. "regionId" is required. Enter and try again
```

**Fix**

[Getting started](https://github.com/Qliro/Magento-2/wiki/Getting-started) instruction is not fully done. 
Go to the admin panel > stores > configuration > general > general > state options. Make sure that the countries which will be used in Qliro One are deselected from "State is Required for" config

## Wrong country & shipping methods displayed at checkout

**Symptoms**
- Checkout shows shipping methods or tax rate for the wrong location
- Storefront keeps switching shipping methods unexpectedly during checkout
- Logs indicate frequent country updates triggered by checkout or third-party modules

**Fix**

Having the wrong **Default Country** at the website/store scope can cause the Qliro module to repeatedly override the location, leading to incorrect tax and shipping methods.

Set the correct default country for the affected scope:
- Go to **Stores → Configuration → Sales → Tax → Default Tax Destination Calculation**
- Switch **Scope** to the correct website/store
- Set **Default Country** to the intended country for that store
- Check any third-party modules that might override the default country during checkout and disable or align their settings

## `Invalid City. Please use A-Z, a-z, 0-9, -` in logs

**Symptoms**
- The error `Magento\Framework\Validator\Exception: Invalid City. Please use A-Z, a-z, 0-9, -, ', spaces in` in logs
- Not possible to place the order with ','
- Usually reproducible in magento version `2.4.8` and higher 

**Fix**

The validation is a part of `\Magento\Quote\Model\CustomerManagement::validateAddresses`

- create a plugin for `\Magento\Customer\Model\Validator\City::isValid` to add required changes and allow some digits in the city field 

## Qliro checkout is not loading on Hyva theme

**Symptoms**
On Qliro checkout page getting the error: 
```
No Checkout module installed.
Either install Hyvä Checkout, the Luma Fallback Checkout, or another alternative checkout.
```

**Fix**
- install [hyva based checkout](https://docs.hyva.io/hyva-checkout/faq/luma-checkout-faq.html)
- go to admin panel `>` stores `>` configuration `>` hyva themes `>` theme fallback `>` general
- Make sure that `Enabled` set to `Yes`
- Make sure that `Theme full path` is set to Magento Luma inherited theme
- Add `/checkout/qliro` to `Apply fallback to requests containing` config
- Don't forget to save and flush cache


***

> [!IMPORTANT]
> **Still stuck?**
> - Double-check API Type, credentials, SSL, public reachability, [configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration)
> - make sure you are using the latest module version. [Update the module](https://github.com/Qliro/Magento-2/wiki/Update-via-composer).
> - [Collect](https://github.com/Qliro/Magento-2/wiki/Logs): Qliro logs (`qliroone*.log`), relevant `qliroone_log` rows from DB, Magento/system/exception logs, and exact timestamps.
> - Reproduce on a staging or any test environment. **Prepare the list of exact steps to reproduce**.
> - Prepare additional useful information: Magneto version, module version, necessary background info, etc.
> - Share the bundle with your [support contact](https://github.com/Qliro/Magento-2/wiki/Contact-support).