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
| OK | EE<br/>LT<br/>LV | PNOEE-30303039914-1Q3P-Q<br />PNOLT-30303039914-PBZK-Q<br />PNOLV-030303-10012-0DJ2-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039816-MD2B-Q<br />PNOLT-30303039816-2DB5-Q<br /> PNOLV-030303-10215-J0T1-Q| User has other active account|
| OK | EE<br/>LT<br/>LV | PNOEE-30303039903-1DNH-Q<br />PNOLT-30303039903-FMB7-Q<br /> PNOLV-030303-10004-78XJ-Q| No numbers in names|
| OK | EE<br/>LT<br/>LV | PNOEE-39912319997-AAAA-Q<br />PNOLT-39912319997-AAAA-Q<br /> PNOLV-311299-19993-AAAA-Q<br />PNOLV-329999-99901-AAAA-Q<br />PNOLV-010404-29990-PTSQ-Q<br />PNOLV-329999-99805-TM56-Q| New certificate profile: <br> no personal code in CN <br> dateOfBirth in separate field|
| OK | LT<br/>LV | PNOLT-49912318881-5006-NQ<br />PNOLV-311299-18886-DRGK-NQ | |
| OK | EE<br>LT<br/>LV | PNOEE-50701019992-9ZN6-Q<br />PNOLT-50701019992-L1RZ-Q<br />PNOLV-010107-20007-GSLL-Q<br />PNOLV-329999-88807-PDTM-Q | User age is under 18 (01.01.2007) |
| OK | EE<br/>LT<br/>LV | PNOEE-40404049996-41NC-Q <br />PNOLT-40404049996-BB1T-Q <br /> PNOLV-040404-19999-DZ55-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-40404049985-7KCK-Q <br />PNOLT-40404049985-DKP9-Q<br />PNOLV-040404-19980-TDNR-Q | |
| USER_REFUSED | EE<br/>LT<br/>LV | PNOEE-30403039917-905H-Q<br/> PNOLT-30403039917-C014-Q<br/> PNOLV-030403-10016-ZQH8-Q | |
| USER_REFUSED_DISPLAYTEXTANDPIN | EE<br/>LT<br/>LV | PNOEE-30403039928-3ZF3-Q<br />PNOLT-30403039928-B1BX-Q<br />PNOLV-030403-10024-1H36-Q | v1 response USER_REFUSED|
| USER_REFUSED_VC_CHOICE | EE<br/>LT<br/>LV |PNOEE-30403039939-SFKN-Q<br/>PNOLT-30403039939-3SWV-Q<br/>PNOLV-030403-10032-VLGX-Q | v1 response USER_REFUSED|
|USER_REFUSED_CONFIRMATIONMESSAGE  |EE<br/>LT<br/>LV| PNOEE-30403039946-TZSW-Q<br />PNOLT-30403039946-3QL1-Q<br />PNOLV-030403-10040-6NQ9-Q | v1 response USER_REFUSED|
| USER_REFUSED_CONFIRMATIONMESSAGE_<br />WITH_VC_CHOICE  |EE<br/>LT<br/>LV| PNOEE-30403039950-XMFV-Q<br/>PNOLT-30403039950-4TD6-Q<br/>PNOLV-030403-10059-Q42P-Q | v1 response USER_REFUSED|
| USER_REFUSED_CERT_CHOICE  |EE<br/>LT<br/>LV|PNOEE-30403039961-THFM-Q<br/>PNOLT-30403039961-SWZL-Q<br/>PNOLV-030403-10067-6491-Q | v1 response USER_REFUSED|
| WRONG_VC  |EE<br/>LT<br/>LV|PNOEE-30403039972-5ND9-Q<br/>PNOLT-30403039972-S7QN-Q<br/>PNOLV-030403-10075-ZH4M-Q  | |
| TIMEOUT |EE<br/>LT<br/>LV| PNOEE-30403039983-5NFT-Q<br/>PNOLT-30403039983-SXWK-Q<br/>PNOLV-030403-10083-MFRZ-Q | |
