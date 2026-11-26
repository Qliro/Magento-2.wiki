Magento 2.4.7 and later enforce the Content Security Policy (CSP) on the checkout page. A host that the policy does not allow is blocked, and the Qliro One checkout will not load or a payment method will fail.

The module adds Qliro's hosts to Magento's CSP whitelist in [`etc/csp_whitelist.xml`](https://github.com/Qliro/Magento-2/blob/main/etc/csp_whitelist.xml). Keep the module up to date so that this list is current.

## Hosts the checkout needs

| Directive | Hosts |
|---|---|
| `script-src`, `frame-src`, `img-src`, `style-src`, `font-src` | `https://*.qliro.com` `https://*.qliro.one` `https://*.qit.nu` |
| `connect-src` | `https://*.qliro.com` `https://*.qliro.one` `https://*.qit.nu` `https://api.paymentiq.io` `https://test-api.paymentiq.io` |
| `form-action` | `https://*.qliro.com` `https://*.qliro.one` `https://*.qit.nu` `https://*.vipps.no` `https://*.trustly.com` `https://*.ideal.nl` `https://*.apple.com` `https://*.unzer.com` `https://*.heidelpay.com` |

Apple Pay needs the PaymentIQ hosts in `connect-src`.

## If a host is blocked

Allow the hosts above if you set the policy yourself, for example in your web server, a CDN or a custom checkout, or if your store still blocks one of them.

In Magento, add the missing hosts in a `csp_whitelist.xml` of your own module. See [Content security policies](https://developer.adobe.com/commerce/php/development/security/content-security-policies) in the Adobe Commerce documentation.

> [!TIP]
> To find a blocked host, open the browser console on the checkout page. A CSP error names the directive and the host that was blocked.
