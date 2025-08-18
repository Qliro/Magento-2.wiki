1. Make sure your website and environment follow [requirements](https://github.com/Qliro/Magento-2/wiki/Requirements).
2. Install the module using the [instructions](https://github.com/Qliro/Magento-2/wiki/Install-via-composer)
3. Follow module [configuration](https://github.com/Qliro/Magento-2/wiki/Module-Configuration): 
- enable Qliro One checkout 
- add Merchant API Key
- add Merchant API Secret
- select a correct API type
4. Go to the admin panel > stores > configuration > general > general > state options. Make sure that the countries which will be used in Qliro One are  deselected from "State is Required for" config
5. Clear magento cache and test