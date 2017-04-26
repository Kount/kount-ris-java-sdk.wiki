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

The usual structure of a `Request` usually consists of three parts:
* Information about the merchant and processing instructions for the RIS service
* Information about the customer making a purchase: personal data, geo-location, etc.
* Information about the purchase: product name, category, quantity, price

Let's create a sample `Inquiry` object and then send it to the RIS service.
```java
	public void evaluateInquiry() throws Exception {
		Inquiry i = new Inquiry();

		setMerchantInformation(i);
		setCustomerInformation(i);
		setPurchaseInformation(i);

		KountRisClient client = new KountRisClient(
				new URL("https://kount.ris/url"), new File("/path/to/api.key")); // 1

		Response response = client.process(i);

		// do stuff with response
	}

	public void setMerchantInformation(Inquiry i) {
		i.setMerchantId(MERCHANT_ID);
		i.setWebsite(SITE_ID);
		i.setMode(InquiryMode.INITIAL_INQUIRY); // 2

		i.setMerchantAcknowledgment(MerchantAcknowledgment.YES);
	}

	private void setCustomerInformation(Inquiry i) {
		i.setSessionId("session-id-max-32-chars"); // 3
		i.setIpAddress("192.168.32.16"); // 4
		i.setPayment(new CardPayment("credit-card-number"));

		i.setCustomerName("Customer Name");
		i.setEmail("customer.name14@email.com");
		i.setShippingAddress(new Address());
	}

	private void setPurchaseInformation(Inquiry i) {
		i.setCurrency("USD");
		i.setTotal(1000); // 5
		CartItem cartItem = new CartItem(
				"sports", "sport product name", "sport product description", 2, 500);

		i.setCart(Collections.singletonList(cartItem));
	}
```
**TODO**