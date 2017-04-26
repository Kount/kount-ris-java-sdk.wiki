The Kount RIS Java SDK provides means for:
* building and sending requests to the RIS service
* client-side data verification
* sensitive information protection.

### Building requests
The SDK contains several object model classes representing different request types as well as many enumeration-like objects which can be used as request parameter values.

The `KountRisClient` class accomplishes client-server-client communication, secured TLS v1.2 and [[JWT|https://jwt.io/]] API key or certificate key pair authentication (**deprecated**).

### Client-side data verification
The Kount RIS Java SDK provides means for validation of most of the request parameters, as well as ensuring presence of required parameters for each request type.

### Sensitive information protection
The SDK utilizes specific hashing methods to encrypt and transmit sensitive client data like credit card and gift card numbers.

---
Next step: [[Downloading the SDK|Downloading-the-Kount-RIS-Java-SDK]]
