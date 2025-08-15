Module-specific event dispatch points are provided in the places which cannot be customized using Magento plugins.

### `qliroone_shipping_method_build_after`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `rate` — an instance of a shipping rate (`\Magento\Quote\Model\Quote\Address\Rate`)
- `container` — shipping method container (`\Qliro\QliroOne\Api\Data\QliroOrderShippingMethodInterface`)

**Notes:** Happens after the shipping method container is already built, can be updated before sent to the Qliro order
create or update requests. If you want to have this particular shipping method skipped and not sent to the request,
set the merchant reference of the container to `null`.

### `qliroone_shipping_methods_response_build_after`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — shipping methods response container (`\Qliro\QliroOne\Api\Data\UpdateShippingMethodsResponseInterface`)

**Notes:** Happens after all shipping methods are built and packed into a shipping methods response container.


### `qliroone_order_item_build_after`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderItemInterface`)

**Notes:** Happens after a QliroOne order item container is formed, can be updated before it is sent to the create or
update request. If you want to have this particular order item skipped and not sent to the request, set the merchant
reference of the container to `null`.


### `qliroone_order_create_request_build_after`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderCreateRequestInterface`)

**Notes:** Happens after a QliroOne order create request container is formed, can be updated before it is sent to Qliro.


### `qliroone_shipping_method_update_before`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — simple `\Magento\Framework\DataObject` container that contains three fields,
  - `shipping_method` — a code of the shipping method, as it is coming from QliroOne update
  - `secondary_option` — a secondary option, as it is coming from QliroOne update
  - `shipping_price` — an updated shipping price, as it is coming from QliroOne update
  - `can_save_quote` — a flag that is initially set to `true` if the shipping method is different from one in quote.
    If only secondary option has to be applied, or something else requires quote recalculation and saving, it should be
    set to `true` by one of the event listeners.

**Notes:** Happens before QliroOne checkout module is ready to set the updated shipping method to Magento quote.


### `qliroone_shipping_price_update_before`

**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — simple `\Magento\Framework\DataObject` container that contains three fields,
  - `shipping_price` — an updated shipping price, as it is coming from QliroOne update
  - `can_save_quote` — a flag that is initially set to `false`. It should be set to `true` by one of the event
    listeners if the quote requires recalculation and saving.

**Notes:** Happens before QliroOne checkout module is ready to get the shipping price updated in Magento quote. 

### `qliroone_refund_discount_build_after`
**Arguments:**

- `credit_memo` — an instance of quote (`\Magento\Sales\Api\Data\CreditmemoInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderItemInterface`)

**Notes:** Happens during building the refund request to Qliro. Relates to the building refund discount.

### `qliroone_refund_fee_build_after`
**Arguments:**

- `credit_memo` — an instance of quote (`\Magento\Sales\Api\Data\CreditmemoInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderItemInterface`)

**Notes:** Happens during building the refund request to Qliro. Relates to the building refund fee.

### `qliroone_shipping_config_build_after`
**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderShippingConfigInterface`)

**Notes:** Happens after a QliroOne order create request container is formed, can be updated before it is sent to Qliro.

### `qliroone_shipping_config_unifaun_build_after`
**Arguments:**

- `quote` — an instance of quote (`\Magento\Quote\Api\Data\CartInterface`)
- `container` — QliroOne order item container (`\Qliro\QliroOne\Api\Data\QliroOrderShippingConfigUnifaunInterface`)

**Notes:** Happens after a QliroOne order create request container is formed, can be updated before it is sent to Qliro. Contains the information needed for Qliro to initialize nShift (unifaun) block

### `qliroone_override_load_checkout`
**Arguments:**

- `state` — simple `\Magento\Framework\DataObject`
-- `redirect_url` - initially route to `checkout/qliro`
-- `must_enable` - bool value
-- `must_disable` - bool value
- `checkout_observer` — instance of `\Magento\Framework\Event\Observer`

**Notes:** Determinates if default checkout can be entered by URL or redirected to `redirect_url`

***
Use https://developer.adobe.com/commerce/php/development/components/events-and-observers/ for customization 