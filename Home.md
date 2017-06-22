[[https://github.com/Kount/Kount.github.io/blob/master/img/logo.png]]  
**Welcome to the Kount RIS Java SDK wiki!**

On these pages, we present in simple steps the installation, configuration and usage of the SDK.

More detailed documentation about the SDK API as well as a couple of interesting examples can be found at the Kount RIS Java SDK Page @ github pages.

## Learn the Basics
* [[SDK Features|SDK Features]]
* [[Requirements|Requirements]]
* [[Downloading the SDK|Downloading-the-Kount-RIS-Java-SDK]]
* [[Your first RIS Request|Making-requests-to-the-Kount-RIS]]
* [[Connection Troubleshooting|Connection-troubleshooting]]

## Advanced
* [[Advanced features and parameter documentation|Advanced]]

## Update log

* Version `6.5.0`, 05/29/2017
    * SALT phrase configurable as system variable
* Version `6.4.2` changes, 04/06/2017
    * Minor improvements for integration tests logging
    * Fixed build issue when JDK 1.7 is used
* Version `6.4.0` changes, 03/30/2017
    * New requirement for JDK / JRE -- version 1.7 and above 
    * Secure communication between client and server now using TLS v1.2
    * Added Apache Maven tools for easier compilation, build, unit and integration tests, javadoc generation, and packaging
    * General source code improvements and modernization
    * General javadoc enhancements
* Version `6.3.1` changes, 05/06/2015
    * Security Patching
* Version `6.3.0` changes, 01/20/2015
    * Added support for additional payment token information (expiration month [MM] and expiration year [YYYY]).  The new field names are: CCMM and CCYY.
    * Added support for API keys.  You can now use an API key instead of a certificate.  API keys are typically much easier to integrate and maintain.

## Quick links
* [Kount RIS Full Technical Documentation / Reference](https://support.kount.com/@api/deki/files/396/spec_guide.pdf)
* [Kount RIS SDK Javadoc](https://kount.github.io/kount-ris-java-sdk/javadoc)
* [Integration tests](https://github.com/Kount/kount-ris-java-sdk/tree/master/sdk-integration-tests)

## Other Kount RIS SDK implementations
Kount gives developers the ability to use the SDK on various platforms and different programming languages. Currently, alongside Java, .NET, PHP, and Python are supported.
* [[.NET source code repository and wiki|https://github.com/Kount/kount-ris-dotnet-sdk]]
* [[PHP source code repository and wiki|https://github.com/Kount/kount-ris-php-sdk]]
* [[Python source code repository and wiki|https://github.com/Kount/kount-ris-python-sdk]]

---