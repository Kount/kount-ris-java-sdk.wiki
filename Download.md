## Downloading the Kount RIS Java SDK

We provide a couple of ways to obtain the Java SDK: either retrieving it as an [[Apache Maven|http://maven.apache.org]] dependency, or building the binary `.jar` file from source.

### Maven dependency

Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.

A dependency `.jar` can be obtained using the following dependency descriptor in your `.pom`:
```xml
<dependency>
  <groupId>com.kount</groupId>
  <artifactId>kount-ris-sdk</artifactId>
  <version>${kount.sdk.version}</version>
</dependency>
```
where `${kount.sdk.version}` is the library release which you are going to use (usually latest, currently `6.5.0` **TODO**

### Building the SDK from sources

Kount allows developers to download and clone 