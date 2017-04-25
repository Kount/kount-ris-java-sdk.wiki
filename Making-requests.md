## Making requests to the Kount RIS

### Configuration prerequisites and requirements

Before you make your RIS call, you need to have received (or created) the following data from Kount:
* Merchant ID, 6-digit integer, referenced as `merchantId` in code snippets
* Site ID, `siteId`
* URL for (test) RIS calls, `serviceUrl`
* API key, a JWT key used for authentication, `apiKey`
* Hashing SALT phrase used to encrypt sensitive data, `saltPhrase`

Currently, all of the above parameters except `apiKey` and `saltPhrase` need to be set through corresponding methods for each `Request` object that you create.

* `apikey` is passed either as a Java `File` object or `String` object to the `KountRisClient` used to perform communication with the RIS server.
* `saltPhrase` must be set as a system variable available through `System.getProperty("kount.salt.phrase");`. You can set it:
  * on the command line like `-Dkount.salt.phrase=saltPhrase`    or
  * through a configuration properties file that your application is going to read and load: `kount.salt.phrase=saltPhrase`

### Creating request objects
There are two types of requests that can be performed through the SDK -- `Inquiry` and `Update`. Those have various modes which will be discussed later on.

Let's create a sample `Inquiry` object and then send it to the RIS service.
```java
Inquiry i = new Inquiry();
i.setMode(InquiryMode.INITIAL_INQUIRY);
i.setMerchantId(merchantId);
i.setWebsite(...);
i.setSessionId(...);
// payment type
i.setCurrency("USD");
i.setTotal(...);
i.setIpAddress(...);
i.setMerchantAcknowledgment(MerchantAcknowledgment.YES)
// product type, item, quantity, price

KountRisClient client = new KountRisClient(serviceUrl, new File("/path/to/api.key"));
Response response = client.process(i);
```
**TODO**