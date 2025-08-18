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
4. If CSP is enforced, allow Qliro domains in your CSP.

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

> [!IMPORTANT]
> **Still stuck?**
> - Double-check API Type, credentials, SSL, public reachability, [configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration)
> - make sure you are using the latest module version. [Update the module](https://github.com/Qliro/Magento-2/wiki/Update-via-composer).
> - [Collect](https://github.com/Qliro/Magento-2/wiki/Logs): Qliro logs (`qliroone*.log`), relevant `qliroone_log` rows, Magento/system/exception logs, and exact timestamps.
> - Reproduce on a staging or any test environment. **Prepare the list of exact steps to reproduce**.
> - Prepare additional useful information: Magneto version, module version, necessary background info, etc.
> - Share the bundle with your [support contact](https://github.com/Qliro/Magento-2/wiki/Contact-support).