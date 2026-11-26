Qliro calls your store during and after a purchase. These calls are named callbacks. If a firewall, a CDN or a login in front of the store stops them, orders are not created or updated in Magento, even though the customer has paid.

## What Qliro calls

All callbacks are `POST` requests from Qliro's servers to a URL under:

```
https://your-store.example/checkout/qliro_callback/
```

If your store URLs contain a store code, the code comes before `checkout`, for example `/se/checkout/qliro_callback/`.

| Callback | When Qliro calls it | If it is blocked |
|---|---|---|
| `validate` | Before a purchase completes | Qliro cannot check the order with your store. |
| `shippingMethods` | When the customer's address changes | The shipping methods in the checkout are not updated. |
| `checkoutStatus` | When a purchase completes or its status changes | The order is not created or updated in Magento. |
| `transactionStatus` | After a capture, a refund or a cancellation | The capture, refund or cancellation is not confirmed on the Magento order. |
| `merchantNotification` | For other changes to the order | The change does not reach Magento. |
| `savedCreditCard` | When a card is saved for recurring payments | The saved card does not reach Magento. |

Qliro waits 5 seconds for the answer to `validate` and `shippingMethods`. It sends the other callbacks again if it does not get the expected answer, for more than four days.

## What to allow

Each callback URL has a `token` parameter. The module uses it to check that the call is genuine, so the path can be open to the internet.

- **Allow `POST` requests to `*/checkout/qliro_callback/*`** in your firewall, WAF and CDN.
- **Do not show a challenge on this path.** Bot protection, CAPTCHA and JavaScript challenges stop the callbacks, because the caller is a server and not a browser.
- **Do not block by country or rate-limit this path strictly.** Many callbacks can arrive in a short time.
- **Do not limit the path to a list of IP addresses**, unless Qliro has given you one.
- **Keep the query string.** Do not remove or rewrite the `token` parameter.
- **Return the store's answer unchanged.** Qliro reads the response body. A custom error page in its place counts as a failed callback.
- **Exclude the path from HTTP authentication**, if a login protects the store, for example on a staging site.

> [!WARNING]
> A callback URL contains a token. Handle it like a password: limit who can read your web server's access logs, and do not paste a callback URL in a support ticket or a forum.

## Maintenance and downtime

Magento answers callbacks with an error while the store is in maintenance mode or down. Qliro sends them again later, but a long outage can leave purchases without an order in Magento.

- **Keep maintenance windows short.**
- **After an outage, compare the orders in Qliro with the orders in Magento** for the time the store was down.

## Check that callbacks get through

1. Send a request without a token from a machine outside your network:

   ```bash
   curl -i -X POST https://your-store.example/checkout/qliro_callback/checkoutStatus
   ```

   An answer with status `400` and a short JSON body comes from the module, so the path is reachable. A `403`, a `503` or an HTML page comes from something in front of the store.

2. Place a test order and look for the callbacks in the module's logs. See [Logs](https://github.com/Qliro/Magento-2/wiki/Logs).

See also **Callback Token Lifetime (days)** in [Module configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration), and the [Production checklist](https://github.com/Qliro/Magento-2/wiki/Production-checklist).
