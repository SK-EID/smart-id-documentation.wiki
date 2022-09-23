Anyone who is using Smart-ID API needs to make sure that the connection endpoint is authentic and that the connection is secure. This is required to prevent MITM attacks for the authentication and signature protocols. This requirement is described in detail also here:
https://github.com/SK-EID/smart-id-documentation#226-rp-api-endpoint-authentication

### rp-api<span></span>.smart-id.com certificates
| Serial number (HEX) | Validity | Status | Laadi alla |
|---|---|---|---|
| 01C9AC8D49A632F7FC247F13CBE0C5DB | 2022.09.14 00:00.00 -<br>2023.10.15 23:59:59 | in use from 13.10.2022 |​ [DER](https://www.skidsolutions.eu/upload/files/rp-api_smart_id_com_2022_DER.cer "Certificate in DER format"), [PEM](https://www.skidsolutions.eu/upload/files/rp-api_smart-id_com_2021_PEM.crt "Certificate in PEM format") |
|  013644207E9C2392EF55C92EBA5045F4 | 2021.09.14 00:00.00 -<br>2022.10.15 23:59:59 | in use from 02.11.2021 |​ [DER](certificates/rp-api_smart-id_com_2021_DER.crt "Certificate in DER format"), [PEM](certificates/rp-api_smart-id_com_2021_PEM.crt "Certificate in PEM format") |
|  03A7DE185B1B72ECF7C98A29DF4DFAC7 | 2019.11.01 00:00.00 -<br>2021.11.05 12:00:00 | expired |​  |

### Smart-ID-Java-Client
 
Using smart-id-java-client one can comply with the requirement without importing anything directly to Java.
But it requires changes in the code.
 
**It is possible to add the certificates from the code (preferred way):**

SmartIdClient.addTrustedSSLCertificates(String ...sslCertificate)<br>
SmartIdClient.setTrustedSSLCertificates(String ...sslCertificates)

The Base64 encoded certificates can be read in from system parameters.
 
**Or certificates can be loaded from a separate Java keystore:**

SmartIdClient.loadSslCertificatesFromKeystore(KeyStore keyStore) 

Release notes for version 1.5:
https://github.com/SK-EID/smart-id-java-client/blob/master/CHANGELOG.md#15---2019-11-12

### Smart-ID-PHP-client

Same functionality as Smart-ID-Java-Client is available with the new smart-id-php-client. 

Release notes for version 1.5: https://github.com/SK-EID/smart-id-php-client/blob/master/CHANGELOG.md
 
### Other means

Systems running on other platforms must achieve the same result using methods suitable for these particular platforms. SK ID Solutions is not providing sample client libraries for other platforms besides Java and PHP.