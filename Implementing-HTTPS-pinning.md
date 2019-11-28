Anyone who is using Smart-ID API needs to make sure that the connection endpoint is authentic and that the connection is secure. This is required to prevent MITM attacks for the authentication and signature protocols. This requirement is described in detail also here:
https://github.com/SK-EID/smart-id-documentation#35-api-endpoint-authentication


***

Smart-ID API endpoint (https://rp-api.smart-id.com/v1/) presents a SSL certificate that will be switched to a new one on 4th of December 2019 at 15:30 Estonian time.

NB! The issuer of the new certificate will be DigiCert SHA2 Secure Server CA.
The new SSL certificate can be downloaded at SK ID Solutions Repository: [DER](https://www.sk.ee/upload/files/rp-api_smart-id_com_2019.DER.crt), [PEM](https://www.sk.ee/upload/files/rp-api_smart-id_com_2019.PEM.crt)

Anyone using Java technology needs to update their system for the integration to keep working after that date.

Change doesn't affect e-services using Smart-ID-PHP-client. 
***


### Systems running on Java
 
The quickest fix is to import a new Smart-ID RP API SSL certificate into Java keystore. 

If your system is currently talking to Smart-ID API endpoint, then the currently used SSL certificate is imported to Java otherwise Java wouldn't trust this system and would refuse to send any requests to it.
The new certificate needs to be imported using a keytool.

#### Notes about quick fix
 
By default Java (like web browsers) trust a lot of different certificates (like google.com for example).
The requirement **is not to trust** anyone by default but explicitly add the trusted certificates one by one.
This can be achieved with Java keystores but changing the settings for Java can affect
other parts of the same application. 

### Using Smart-ID-Java-Client
 
Version 1.5 of Smart-ID-Java-Client has simplified achieving the same goal with the Java code. It is strongly recommended to upgrade to version 1.5 if you’re using the older ones. 
Using smart-id-java-client one can comply with the requirement without importing anything directly to Java.
But it requires changes in the code.
 
**It is possible to add the certificates from the code (preferred way):**

SmartIdClient.addTrustedSSLCertificates(String ...sslCertificate)<br>
SmartIdClient.setTrustedSSLCertificates(String ...sslCertificates)

The Base64 encoded certificates can be read in from system parameters.
 
**Or certificates can be loaded from a separate Java keystore:**

SmartIdClient.loadSslCertificatesFromKeystore(KeyStore keyStore) 
 
**The latest known certificates are also packaged into the code of Smart-ID-Java-Client for convenience:**

SmartIdClient.useDemoEnvSSLCertificates() - uses only demo env SSL certificates<br>
SmartIdClient.useLiveEnvSSLCertificates() - uses only live env SSL certificates

One has to keep in mind that using packaged certificates means one has to Smart-ID-Java-Client again once the certificate expires so this is not recommended way.

Release notes for version 1.5:
https://github.com/SK-EID/smart-id-java-client/blob/master/CHANGELOG.md#15---2019-11-12

### Using Smart-ID-PHP-client

Same functionality as Smart-ID-Java-Client is available with the new smart-id-php-client. 

Release notes for version 1.5: https://github.com/SK-EID/smart-id-php-client/blob/master/CHANGELOG.md
 
### Other means

Systems running on other platforms must achieve the same result using methods suitable for these particular platforms. SK ID Solutions is not providing sample client libraries for other platforms besides Java and PHP.