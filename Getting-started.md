1. Make sure your website and environment follow [requirements](https://github.com/Qliro/Magento-2/wiki/Requirements).
2. Install the module using the [instructions](https://github.com/Qliro/Magento-2/wiki/Install-via-composer)
> [!WARNING]
> **It is strongly recommended to ensure that any previously used payment methods are fully uninstalled and removed, rather than only being disabled from admin panel.**
3. Follow module [configuration guide](https://github.com/Qliro/Magento-2/wiki/Module-Configuration):
- **Enabled**: set to "Yes"
- **API Type**: Sandbox (for testing) / Production
- **Merchant API Key/Secret**: enter your credentials
- (Optional) Terms URL, capture triggers, styling, other configuration

> [!NOTE]
> Merchant API data can be provided by Qliro during onboarding process

4. Go to the admin panel > stores > configuration > general > general > state options. Make sure that the countries which will be used in Qliro One are  deselected from "State is Required for" config
5. Test (Sandbox)
- Place a test order and confirm the Qliro iframe loads
- Ensure callbacks arrive (site must be publicly accessible over HTTPS)
- [Check logs](https://github.com/Qliro/Magento-2/wiki/Logs) if needed. 
6. Go Live
- Switch **API Type = Production**, use production credentials
- Verify orders/captures and [monitor logs](https://github.com/Qliro/Magento-2/wiki/Logs)

> [!WARNING]
> Don't forget to clear Magento cache after configuration change