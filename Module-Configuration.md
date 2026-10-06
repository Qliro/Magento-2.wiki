## 1. Qliro One Checkout configuration
As Qliro One Checkout is designed as a custom payment method, most of configuration options are located in the Magento Admin panel under:

**Stores** → **Settings** → **Configuration** → **SALES** → **Payment Methods** → **Qliro One Checkout**

### General Payment Method Settings
- **Enabled** – Must be set to "Yes" for the specific website to activate Qliro One Checkout.  
> [!NOTE]
> Qliro One Checkout replaces the standard Magento One Page Checkout for that website. They cannot be used together unless you enable "Show as payment method" 
- **Title** – Store-specific name for Qliro One Checkout. Visible on the checkout page and in order management to represent the payment method.
- **Debug Mode** – Website-specific flag for development: adds the XDebug session flag to callback URLs and debug output to the checkout pages.  
> [!NOTE]
> Logging does not depend on this setting. Every API call and callback is logged to the `qliroone_log` table and `var/log/qliroone.log` whatever Debug Mode says, with credentials and customer data masked. How long rows are kept is set by **Log Retention (days)** under Debugging.
- **Eager Checkout Refresh** – If enabled, skips the lock/unlock process and checkout refresh when updates occur in the IFRAME.  
> [!WARNING]
> Enabling is **not recommended**.

### Merchant Configuration Settings (Website-Specific)

- **API Type** – Choose between **Sandbox** and **Production**.
- **Merchant API Key** – Merchant's API Key provided by Qliro during onboarding.
- **Merchant API Secret** – Merchant's API Secret (stored encrypted) provided by Qliro during onboarding.
- **Preset Shipping Address** – If **"Yes"**, shipping methods are rated against the store address until the customer's real shipping address is available, for carriers that return nothing without a complete address. The store address is replaced as soon as Qliro reports the customer's.  
  If **"No"**, the order is created without a shipping address.

### General Module Settings

- **Country Selector** – Shows a country selector on the Qliro One checkout page, offering the countries allowed for the payment method.
- **Geo IP** – Enables country detection using the server's GeoIP functionality.  
> [!NOTE]
> Default: Built-in PHP GeoIP extension. Custom GeoIP systems can be integrated.
- **New Order Status** – The status assigned to newly placed Magento orders.
- **Payment from Applicable Countries** / **Payment from Specific Countries** – Standard Magento settings to restrict payment availability by country.
- **Trigger Capture When Shipment is Created** – Automatically captures payment when a shipment is created.
- **Trigger Capture When Invoice is Created** – Automatically captures payment when an invoice is created.
- **Allow Newsletter Signup** – Displays a newsletter signup checkbox in the Qliro One checkout IFRAME.
- **Newsletter Signup checked by default** – Pre-checks that checkbox.
- **Require Identity Verification** – If **"Yes"**, requires identity verification.  
> [!NOTE]
> This will be enforced automatically if the cart contains Virtual products (e.g., gift cards, vouchers, downloadable content).
- **Minimum Customer Age** – Sets the minimum age required to shop on the site. Mandatory identity verification is enforced if this is set.
- **Only use B2B checkout on companies** - Set to 'Yes' to enforce B2B checkout for users who have provided a company name in their billing address.
- **Show as payment method** – If **"Yes"**, the native Magento checkout is kept and Qliro is offered as one of its payment methods. If **"No"** (default), the Qliro One checkout page replaces the Magento checkout.
- **Payment method display** – Used when **Show as payment method** is "Yes". Decides what happens once the customer picks Qliro:
  - **Redirect to Qliro checkout page** (default) – the customer is sent to the standalone Qliro One checkout page.
  - **Embedded iframe in checkout** – Qliro opens in the payment step and the customer never leaves the checkout. The native checkout owns the address, the email and the delivery method, so the customer block is locked in Qliro (phone number included) and only the delivery method already chosen is sent to Qliro.
> [!NOTE]
> In the embedded iframe mode the customer cannot correct their details inside Qliro, only in the checkout steps above it. If your customers need to edit them in Qliro, use the redirect mode.
- **Hide the Magento shipping step** – Hides the native shipping step on the Qliro One checkout page, because the delivery is chosen inside the Qliro checkout. Default "Yes". Set to "No" only if a customization needs the native step visible.
---

### API Timeouts (Store-Specific)

Every call to Qliro carries a connect timeout and a request timeout, in seconds, 1 to 300. An empty or invalid value falls back to the default, never to "no timeout".

| Setting | Default | Applies to |
| --- | --- | --- |
| **Connect Timeout, Somebody Waiting** | 5 | Checkout render, quote update, shipping change, the admin order screen |
| **Request Timeout, Somebody Waiting** | 15 | The same calls, whole call |
| **Connect Timeout, Nobody Waiting** | 5 | Capture, refund, cancel, status push, the pending page poll |
| **Request Timeout, Nobody Waiting** | 60 | The same calls, whole call |

> [!NOTE]
> The request timeout covers the whole call, connecting included. A capture or refund that times out can safely be retried from Magento: the repeated request carries the same `RequestId`, and Qliro books it once.

### CSS Styling Input Fields (Store-Specific)
> [!IMPORTANT]
> Note that all colors must be HEX values with a leading # character, and all radii should be specified in pixels without "px" afterwards.
> Only colors with saturation <= 10% are supported. If a color with saturation > 10% is provided, the saturation will be lowered to 10%.
> If any of these values are specified incorrectly, Qliro One won't be able to create order.
- **Background Color** – CSS HEX value for the IFRAME background.
- **Primary Color** – CSS HEX value for primary text color.
- **Call To Action Color** – CSS HEX value for buttons.
- **Call To Action Hover Color** – CSS HEX value for button hover state.
- **Corner Radius** – Corner radius for all frames inside the IFRAME.
- **Button Corner Radius** – Corner radius for buttons inside the IFRAME.

### Merchant Specific Information

- **Fee Merchant Reference** – Merchant reference for the Qliro One fee (if applicable).
- **Use Magento Increment ID as a reference** – If **"Yes"**, the reserved Magento order increment ID is used as the Qliro One merchant reference instead of a randomly generated string.
- **Terms URL** – Valid URL where the customer can find the merchant's terms and conditions. If not specified, will be defaulted to the website base URL. If it is not a proper URL, Qliro One won't be able to create orders.
- **Integrity Policy URL** – URL where the customer can find the merchant's integrity policy. Optional, but if it is set it must be a valid URL, otherwise Qliro One won't be able to create orders.
---

### Notification Callbacks

- **XDebug Session Flag Name for Callback URLs** – Store-specific value for XDEBUG session flag (debugging only, used when Debug Mode is on).
- **Callback Token Lifetime (days)** – How long a callback URL registered with Qliro stays valid, 1 to 1095 days, 1095 by default. Captures and refunds are confirmed through the URL registered when the order was created, so the lifetime must outlast the time between placing an order and its last capture or refund. An expired token means the capture or refund is never confirmed on the Magento order. Changing it affects orders created from then on.
- **Redirect Callbacks** – If **"Yes"**, enables substitution of callback base URL for local debugging (via tunneling).
- **URI Prefix for Callbacks** – Base URI for debugging Qliro One callback requests locally.
> [!NOTE] 
> To enable debugging of code that require callbacks it's possible to direct the callbacks to a real, public server. These callbacks should be redirected by running the script `ssh -vN -R11222:localhost:80 $server`. $server is the name of the server that receive the callbacks. This process is terminated with `^C`.

### Nshift Integration

> [!IMPORTANT]
> Requires activation in your Qliro One account.

- **Enabled** – Enables Nshift (formerly Unifaun) integration.  
- **Nshift Checkout ID** – ID provided by Nshift.
- **Parameters** – Configure additional parameters:
  - **Tag** – Tag name.
  - **Function** – Predefined or user-defined function.
  - **Value** – Value sent for the tag.  
> [!NOTE]
> The Value column is the attribute in use for each function, so you can choose the attribute that contains the weight, if it is not the standard one.
> For user defined it is either free text or it will be depending on the user defined function.
> Example tags are
> "skrymmande, Bulk, bulk",
> "weight, Weight, weight",
> "cartprice, Cart Price, grand_total".
> The last example means the tag to Nshift is called `cartprice`, the function is Cart Price and we use the `grand_total` attribute of the cart.
- **Show Shipping Address with Shipping Method Info** - Admin Order view, show shipping address info together with the shipping method info.

> [!WARNING]
> Don't forget to enable shipping method from Stores → Settings → Configuration → Sales → Delivery Methods → Qliro One Nshift Shipping

> [!NOTE]
> If the integration is enabled and the cart contains **only virtual products**, Nshift integration is not sent to Qliro, so the customer will **not** be prompted to choose a freight option.

### Ingrid Integration

> [!IMPORTANT]
> Requires activation in your Qliro One account.

- **Enabled** - Enables Ingrid integration
- **Show Ingrid Shipping Info** - In Admin Order view, show Ingrid shipping info.

> [!WARNING]
> Don't forget to enable shipping method from Stores → Settings → Configuration → Sales → Delivery Methods → Qliro One Ingrid Shipping

### Recurring Payments Settings

- **Enabled** – Enable or disable recurring payments.
- **Frequency Options** – Configure subscription frequencies available to customers at checkout.

### Debugging
- **Log Retention (days)** – Rows in the `qliroone_log` table older than this are deleted nightly by the `qliroone_prune_log` cron job, and on demand by `bin/magento qliroone:log:prune`. 0 keeps every row. Default scope only.
> [!IMPORTANT]
> A fresh install starts at 30 days. A store upgrading from a version before 1.7.30 keeps every row until a value is set, so set it after upgrading.
- **Download Logs** – Module Logs downloads the Qliro logs, Module Configs downloads the module configuration with the API key and secret hidden.

## 2. Shipping methods configuration 

Additional configuration related to shipping (delivery) methods is located in Stores → Settings → Configuration → Sales → Delivery Methods. It contains standard Magento shipping method configuration

### Qliro One Nshift Shipping

- **Enabled** - When enabled, appears as shipping method on checkout. Options: Yes / No
- **Title** - The name that is used for this shipping method during checkout. The default value is "Qliro One Unifaun Shipping".
- **Method Name** - A name that describes the method of calculation that is used to produce a shipping estimate. The method name appears next to the calculated estimated rate in the shopping cart. The default value is "Qliro One Unifaun Shipping".
- **Price** - Shipping method price. This information will be fetched from nShift service and depends on the selected delivery method in nShift block. However, Magento architecture requires having the value in admin panel. The price from this config will be shown to the user before the user selects the delivery method in nShift block
- **Calculate Handling Fee** - Determines how the handling fee is calculated, if included. Options: Fixed / Percent. For most of cases, "Fixed should be selected"
- **Handling Fee** - Enter the amount to be charged for a handling fee, based on the method you have chosen to calculate the amount. 
- **Displayed Error Message** -  message that appears if a customer chooses Flat Rate, but for some reason the method is not available.
- **Ship to Applicable Countries** - Identifies the countries where you offer delivery method. "All Allowed Countries" - Customers from any country specified in the store configuration can use Flat Rate shipping. "Specific Countries" - Customers from only specific countries can use the shipping method.
- **Ship to Specific Countries** - Identifies each country where customers can use the shipping method.
- **Show Method in Frontend** - Determines if the shipping method appears as an option during checkout if the method does not apply to the purchase. Options: Yes / No

### Qliro One Ingrid Shipping
- **Enabled** - When enabled, appears as shipping method on checkout. Options: Yes / No
- **Title** - The name that is used for this shipping method during checkout. The default value is "Qliro One Ingrid Shipping".
- **Method Name** - A name that describes the method of calculation that is used to produce a shipping estimate. The method name appears next to the calculated estimated rate in the shopping cart. The default value is "Qliro One Ingrid Shipping".
- **Price** - Shipping method price. This information will be fetched from Ingrid service and depends on the selected delivery method in the Ingrid block. However, Magento architecture requires having the value in admin panel. The price from this config will be shown to the user before the user selects the delivery method in the Ingrid block
- **Calculate Handling Fee** - Determines how the handling fee is calculated, if included. Options: Fixed / Percent. For most cases, "Fixed should be selected"
- **Handling Fee** - Enter the amount to be charged for a handling fee, based on the method you have chosen to calculate the amount. 
- **Displayed Error Message** -  message that appears if a customer chooses Flat Rate, but for some reason the method is not available.
- **Ship to Applicable Countries** - Identifies the countries where you offer delivery method. "All Allowed Countries" - Customers from any country specified in the store configuration can use Flat Rate shipping. "Specific Countries" - Customers from only specific countries can use the shipping method.
- **Ship to Specific Countries** - Identifies each country where customers can use the shipping method.
- **Show Method in Frontend** - Determines if the shipping method appears as an option during checkout if the method does not apply to the purchase. Options: Yes / No

### 3. Tax configuration 

Since, Qliro One module introduces new total line "Payment Fee", magento needs to know how to show it and admin should have the possibility to configure it. Located in Stores → Settings → Configuration → Sales → Tax 

- **Tax Class for Payment Fee** - Set to the appropriate class. Located in "Tax classes group".
- **Payment Fee** - This sets whether payment fees entered in Magento Admin include tax. Located in "Calculation Settings" group.
- **Display Payment Fee Prices** - Select "Excluding Tax", "Including Tax", or "Including and Excluding Tax". Located in "Shopping Cart Display Settings" group.
- **Display Payment Fee Prices** - Select "Excluding Tax", "Including Tax", or "Including and Excluding Tax". Located in "Orders, Invoices, Credit Memos Display Settings.