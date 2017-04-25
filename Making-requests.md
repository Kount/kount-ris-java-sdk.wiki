## Making requests to the Kount RIS

### Configuration prerequisites and requirements

Before you make your RIS call, you need to have received (or created) the following data from Kount:
* Merchant ID, 6-digit integer, referenced as `merchantId` in code snippets
* Site ID, `siteId`
* URL for (test) RIS calls, `serviceUrl`
* API key, a JWT key used for authentication, `apiKey`
* Hashing SALT phrase used to encrypt sensitive data, `saltPhrase`

Currently, all of the above parameters except `saltPhrase` need to be set through corresponding methods for each `Request` object that you create. 
`saltPhrase` must be set as a system variable available through `System.getProperty("kount.salt.phrase");`. You can set it:
* through the command line like `-Dkount.salt.phrase=saltPhrase`    or
* through loading a configuration properties file following the Java `Properties` convention: `kount.salt.phrase=saltPhrase`

### Creating request objects
