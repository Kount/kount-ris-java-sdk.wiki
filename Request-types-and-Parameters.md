Here we discuss the request types supported by the Kount RIS Java SDK and mandatory/optional parameters.

### Request types

There are two major `Request` types: `Inquiry` and `Update`. Their handling by the RIS service can be configured by setting the `MODE` parameter to the correct value.

`Inquiry` type should be used for initial registration of the purchase in the Kount system. It has four available values for the `MODE` parameter.

| `Inquiry MODE` | SDK Constant                    | Description                                         |
|:--------------:|:--------------------------------|:----------------------------------------------------|
| `Q`            | `InquiryMode.INITIAL_INQUIRY`   | Default inquiry mode, internet order type           |
| `P`            | `InquiryMode.PHONE_ORDER`       | Used to analyze a phone-received order              |
| `W`            | `InquiryMode.KC_FULL_INQUIRY_W` | Kount Central full inquiry with returned thresholds |
| `J`            | `InquiryMode.KC_FULL_INQUIRY_J` | Kount Central fast inquiry with just thresholds     |

`Update` type should be used whenever there are changes to a given order and the merchant wants them reflected into the Kount system. `Update` has two available values for the `MODE` parameter.

| `Update MODE` | SDK Constant               | Description                                                      |
|:-------------:|:---------------------------|:-----------------------------------------------------------------|
| `U`           | `UpdateMode.NO_RESPONSE`   | Default update mode, only sends the update event                 |
| `X`           | `UpdateMode.WITH_RESPONSE` | Sends the update event and RIS service returns a status response |

### Mandatory parameters

| Parameter name | Setter                      | `Q`                | `P`                | `W`                | `J`                | `U`                | `X`                |
|:--------------:|:----------------------------|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
| `MODE`         | `setMode`                   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 
| `VERS`         | `setVersion`                | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `MERC`         | `setMerchantId`             | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `SITE`         | `setWebsite`                | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `SESS`         | `setSessionId`              | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: |
| `CURR`         | `setCurrency`               | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `TOTL`         | `setTotl`                   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `CUSTOMER_ID`  | `setKcCustomerId`           |                    |                    | :white_check_mark: | :white_check_mark: |                    |                    |
| `PTYP`         |                             | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `IPAD`         | `setIpAddress`              | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `MACK`         | `setMerchantAcknowledgment` | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: |
| `TRAN`         | `setTransactionId`          |                    |                    |                    |                    | :white_check_mark: | :white_check_mark: |
| `PROD_TYPE`    | :warning:            | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `PROD_ITEM`    | :warning:            | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `PROD_QUANT`   | :warning:            | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `PROD_PRICE`   | :warning:            | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `ANID`         | `setAnid`            |                    | :white_check_mark: |                    |                    |                    |                    ||

> :warning: Parameters marked with this warning sign are the shopping cart parameters. They are bulk-set by the `Inquiry.setCart(Collection<CartItem> cart)` method. If shopping cart contains more than one entry, values for each parameter are transformed to single concatenated strings and then set to the corresponding parameter.

### Optional parameters

The Kount RIS Java SDK provides a huge number of optional request parameters to increase precision when making a decision about a given purchase / order.

Only the most interesting parameters will be mentioned here. A comprehensive listing of all SDK-set parameters can be found on the javadoc pages for `Request`, `Inquiry`, and `Update` classes.


---