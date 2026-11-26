Go through this list before a store goes live with Qliro One, and again after you copy a database or a configuration from a test environment.

The Qliro settings are under **Stores → Configuration → Sales → Payment Methods → Qliro One Checkout**. They are described in [Module configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration).

## Qliro One settings

| Setting | Value in production | Why |
|---|---|---|
| **API Type** | Production | Sandbox and production have separate credentials. Enter the production API key and secret. |
| **Debug Mode** | No | It adds a debug parameter to the callback URLs and writes checkout data to the browser console. |
| **Redirect Callbacks** | No | It sends Qliro's callbacks to the address in **URI Prefix for Callbacks**, not to your store. |
| **Callback Token Lifetime (days)** | The default, unless you have a reason to change it | Captures and refunds are confirmed through a callback. The lifetime must be longer than the time between an order and its last capture or refund. |
| **Log Retention (days)** | A number of days that fits your data retention policy | 0 keeps every log row. A store upgraded from a version before 1.7.30 keeps every row until you set a value. |

> [!WARNING]
> **Redirect Callbacks** does not depend on **Debug Mode**. If it is left on, Qliro's callbacks go to another address, and orders, captures and refunds may not be confirmed in Magento.

## Magento

- **Run in production mode.** Check with `bin/magento deploy:mode:show`.
- **Use HTTPS on the whole store**, with a valid certificate.
- **Keep the Content Security Policy enforced on the checkout.** If the checkout is blocked, allow the missing host. Do not switch the policy to report-only and do not add `unsafe-inline`. See [Content Security Policy](https://github.com/Qliro/Magento-2/wiki/Content-Security-Policy).
- **Let Qliro's callbacks through.** See [Callbacks and firewalls](https://github.com/Qliro/Magento-2/wiki/Callbacks-and-firewalls).
- **Keep Magento and the module up to date.** See [Update via composer](https://github.com/Qliro/Magento-2/wiki/Update-via-composer).

## Admin access

- **Keep two-factor authentication on** for every admin user.
- **Give the Qliro permissions only to the users who need them.** The module has two, under **System → Permissions → User Roles**:
  - **QliroOne Config** lets a user change the Qliro settings, the API credentials included.
  - **QliroOne Download Logs** lets a user download the module's logs.
- **Handle downloaded logs as sensitive.** Credentials and customer data are masked, but the logs still describe your orders.

## API credentials

- **Enter the API key and secret in the admin of each environment.** Magento stores the secret encrypted in the database.
- **Do not commit the credentials.** If you dump the configuration with `bin/magento app:config:dump`, check that `app/etc/config.php` does not hold the Qliro API key or secret before you commit it.
- **Ask Qliro for new credentials** if someone who should not have the secret may have seen it.

## After go-live

Place one real order and check that:

1. The order appears in Magento with the right status.
2. A capture, made by an invoice or a shipment, is confirmed on the order.
