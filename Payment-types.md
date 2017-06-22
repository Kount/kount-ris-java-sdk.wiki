The Kount RIS Java SDK defines a group of objects representing various payment types. Using those payment types with the `Request.setPayment(...)` method automatically sets the required `PTYP` parameter and other parameters corresponding to the selected payment type.

Supported payment types:
* `ApplePayPayment`
* `BPayPayment`
* `CardPayment`
* `CarteBleuePayment`
* `CheckPayment`
* `ElvPayment`
* `GiftCardPayment`
* `GiroPayPayemnt`
* `GooglePayment`
* `GreenDotMoneyPakPayment`
* `InteracPayment`
* `MercadoPagoPayment`
* `NetellerPayment`
* `PaypalPayment`
* `PoliPayment`
* `SingleEuroPaymentsArea`
* `SkrillMoneybookersPayment`
* `SofortPayment`

There are also several "system" payment types:
* `NoPayment`
* `TokenPayment`
* `BillMeLaterPayment`

For the latest list of supported payment types as well as their corresponding `PTYP` parameter values, please, check the  [Kount RIS RESTful API Payments page](https://api.test.kount.net/rpc/support/payments.html).

If the SDK doesn't contain your preferred payment type, use the generic methods:
```java
// option 1
Payment unlistedPayment = new Payment("XYZ", "XYZ-payment-token");
request.setPayment(unlistedPayment);

// option 2
request.setPayment("XYZ", "XYZ-payment-token");
```