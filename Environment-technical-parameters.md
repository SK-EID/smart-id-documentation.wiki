<div id="TOC">

*   [LIVE parameters](#live-parameters)
*   [DEMO parameters](#demo-parameters)
*   [Test accounts for automated testing](#accounts)

</div>

# LIVE

## Live Parameters

|  Parameter | Value  |
|---|---|
|  base URL v1 | https://rp-api.smart-id.com/v1/ |
|  base URL v2 | https://rp-api.smart-id.com/v2/ |

We recommend [Implementing HTTPS pinning](https://github.com/SK-EID/smart-id-documentation/wiki/Implementing-HTTPS-pinning) but if you have IP address whitelisting in use:

| DNS name | IP addresses |
|---|---|
| rp-api.smart-id.com | 62.65.42.57<br />195.13.185.55<br />81.16.238.22|

* Add Smart-ID to your e-service! [Order now!](https://sk.ee/en/services/smart-id/)  
* [Contact](https://github.com/SK-EID/smart-id-documentation/wiki/Contact)



# DEMO

## DEMO Parameters

|  Parameter | Value  |
|---|---|
|  base URL v1 | https://sid.demo.sk.ee/smart-id-rp/v1/ |
|  base URL v2 | https://sid.demo.sk.ee/smart-id-rp/v2/ |
|  relyingPartyUUID | 00000000-0000-0000-0000-000000000000 |
|  relyingPartyName | DEMO |

### sid.demo.sk.ee certificates
| Serial number (HEX) | Validity | Status | Download |
|---|---|---|---|
| 04E258478BB307F9A286B1A75A5F9022| 2022.09.15 00:00.00 -<br>2023.10.17 23:59:59 | in use from 06.10.2022 |​ [DER](https://www.skidsolutions.eu/upload/files/sid_demo_sk_ee_2022_DER.cer "Certificate in DER format"), [PEM](https://www.skidsolutions.eu/upload/files/sid_demo_sk_ee_2022_PEM.crt "Certificate in PEM format") |

Smart-ID login buttons. Free to use! [Download](https://github.com/SK-EID/smart-id-documentation/raw/master/files/Smart-ID_login.zip)  


## Smart-ID Basic (ADVANCED) level accounts

DEMO relyingPartyUUID has no access to Smart-ID Basic accounts. If you would like to test with Smart-ID Basic accounts please write to support@sk.ee .

*   When using "certificateLevel":"ADVANCED" with wrong relyingPartyUUID in requests then HTTP error _403 Forbidden_ is returned.
*   When user has only Smart-ID Basic account then HTTP error _404 Not Found_ is returned.



# Test accounts for automated testing

### Accounts
|  EndResult | Country | Document Number | Comment |
|---|---|---|---|
| OK | EE<br/>LT<br/>LV | PNOEE-30303039914-MOCK-Q<br />PNOLT-30303039914-MOCK-Q<br />PNOLV-030303-10012-MOCK-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039816-MOCK-Q<br />PNOLT-30303039816-MOCK-Q<br /> PNOLV-030303-10215-MOCK-Q| User has other active account|
| OK | EE<br>LT<br/>LV | PNOEE-50701019992-MOCK-Q<br />PNOLT-50701019992-MOCK-Q<br />PNOLV-010107-20007-MOCK-Q<br />PNOLV-329999-88807-MOCK-Q | User age is under 18 (01.01.2007) |
