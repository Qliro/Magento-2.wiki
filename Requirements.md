Before installing the Qliro One Magento 2 module, make sure your environment meets the following requirements:

- **Magento version** - The module supports all versions of **Adobe Commerce** and **Magento Open Source** that are officially supported by Adobe. See the official [Adobe Commerce lifecycle policy](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/lifecycle-policy) for details.
- **PHP** - A PHP version compatible with your installed Magento version. Refer to the [Magento Technology Stack Requirements](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/system-requirements.html) for the full matrix.
- **Database** - MySQL (or compatible MariaDB) as required by your Magento version.
- **Web server**- Apache or Nginx, in line with Magento’s system requirements.
- **Composer** - Required for installation and updates. [Install Composer](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx)
- **SSL / HTTPS** - A valid SSL certificate is required. Qliro One Checkout will not function properly without HTTPS enabled, since all customer interactions with the Qliro IFRAME and API must be encrypted.
- **Qliro One Merchant Account** - You must have an active merchant agreement with Qliro to obtain API credentials (API key and secret).
- **Internet Accessibility** - Qliro One Checkout requires a server that is accessible from the public internet. The Qliro platform communicates with your Magento store via callback URLs (notifications, order updates, recurring payment signals, etc.). These callbacks must reach your server for the checkout and order flow to function properly. Running Magento only on a local server (e.g., `localhost` or a machine not exposed to the internet) will prevent Qliro callbacks from being delivered. As a result, orders will not update correctly, and checkout may not complete.  

> [!NOTE]
> Always test Qliro One Checkout on a staging or development environment that is publicly accessible via HTTPS with a valid SSL certificate.  
> For local debugging or development, you may use tunneling tools (such as [ngrok](https://ngrok.com/) or [localtunnel](https://theboroer.github.io/localtunnel-www/)) to expose your local server to the internet temporarily. However, this setup should only be used for development purposes, not for production.  
