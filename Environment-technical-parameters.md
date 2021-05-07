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

Smart-ID login buttons. Free to use! [Download](https://github.com/SK-EID/smart-id-documentation/raw/master/files/Smart-ID_login.zip)  
[Demo TLS Certificate - changed 02.10.2020](https://github.com/SK-EID/smart-id-documentation/raw/master/files/sid_demo_sk_ee_2020.crt)

## Smart-ID Basic (ADVANCED) level accounts

DEMO relyingPartyUUID has no access to Smart-ID Basic accounts. If you would like to test with Smart-ID Basic accounts please write to support@sk.ee .

*   When using "certificateLevel":"ADVANCED" with wrong relyingPartyUUID in requests then HTTP error _403 Forbidden_ is returned.
*   When user has only Smart-ID Basic account then HTTP error _404 Not Found_ is returned.



# Test accounts for automated testing

### Accounts

|  EndResult | Country | Document Number | Comment |
|---|---|---|---|
| OK | EE<br/>LT<br/>LV | PNOEE-30303039914-5QSV-Q<br />PNOLT-30303039914-PBZK-Q<br />PNOLV-030303-10012-0DJ2-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039816-MD2B-Q<br />PNOLT-30303039816-2DB5-Q<br /> PNOLV-030303-10215-HG7F-Q| User has other active account|
| USER_REFUSED | EE<br/>LT<br/>LV | PNOEE-30403039917-905H-Q<br/> PNOLT-30403039917-C014-Q<br/> PNOLV-030403-10016-ZQH8-Q | |
| USER_REFUSED_DISPLAYTEXTANDPIN | EE<br/>LT<br/>LV | PNOEE-30403039928-3ZF3-Q<br />PNOLT-30403039928-B1BX-Q<br />PNOLV-030403-10024-1H36-Q | v1 response USER_REFUSED|
| USER_REFUSED_VC_CHOICE | EE<br/>LT<br/>LV |PNOEE-30403039939-SFKN-Q<br/>PNOLT-30403039939-3SWV-Q<br/>PNOLV-030403-10032-VLGX-Q | v1 response USER_REFUSED|
|USER_REFUSED_CONFIRMATIONMESSAGE  |EE<br/>LT<br/>LV| PNOEE-30403039946-TZSW-Q<br />PNOLT-30403039946-3QL1-Q<br />PNOLV-030403-10040-6NQ9-Q | v1 response USER_REFUSED|
| USER_REFUSED_CONFIRMATIONMESSAGE_<br />WITH_VC_CHOICE  |EE<br/>LT<br/>LV| PNOEE-30403039950-XMFV-Q<br/>PNOLT-30403039950-4TD6-Q<br/>PNOLV-030403-10059-Q42P-Q | v1 response USER_REFUSED|
| USER_REFUSED_CERT_CHOICE  |EE<br/>LT<br/>LV|PNOEE-30403039961-THFM-Q<br/>PNOLT-30403039961-SWZL-Q<br/>PNOLV-030403-10067-6491-Q | v1 response USER_REFUSED|
| WRONG_VC  |EE<br/>LT<br/>LV|PNOEE-30403039972-5ND9-Q<br/>PNOLT-30403039972-S7QN-Q<br/>PNOLV-030403-10075-ZH4M-Q  | |
| TIMEOUT |EE<br/>LT<br/>LV| PNOEE-30403039983-5NFT-Q<br/>PNOLT-30403039983-SXWK-Q<br/>PNOLV-030403-10083-MFRZ-Q | |

## Old accounts
!! NB !! These should be replaced with newer accounts, soon to be deleted 

!! NB !! All accounts are working with all RP-API versions

|  EndResult | Country | national-identity-number | certificateLevel | Document Number |
|---|---|---|---|---|
| OK | EE | 10101010005  | QUALIFIED | PNOEE-10101010005-Z1B2-Q |
| OK | LV | 010101-10006 | QUALIFIED | PNOLV-010101-10006-SGT7-Q |
| OK | LV | 020101-10000 | ADVANCED | PNOLV-020101-10000-96R2-NQ |
| OK | LT | 10101010005  | QUALIFIED | PNOLT-10101010005-Z52N-Q |
| OK | LT | 10101020001 | ADVANCED | PNOLT-10101020001-K87V-NQ |
| USER_REFUSED | EE | 10101010016 | QUALIFIED | PNOEE-10101010016-9RF6-Q |
| USER_REFUSED | LV | 010101-10014 | QUALIFIED | PNOLV-010101-10014-782V-Q |
| USER_REFUSED | LV | 020101-10019 | ADVANCED | PNOLV-020101-10019-X69J-NQ
| USER_REFUSED | LT | 10101010016 | QUALIFIED | PNOLT-10101010016-3JGR-Q |
| USER_REFUSED | LT | 10101020012 | ADVANCED | PNOLT-10101020012-FFQP-NQ |
| TIMEOUT | EE | 10101010027 | QUALIFIED | PNOEE-10101010027-TFPR-Q |
| TIMEOUT | LT | 10101010027 | QUALIFIED | PNOLT-10101010027-3640-Q |

