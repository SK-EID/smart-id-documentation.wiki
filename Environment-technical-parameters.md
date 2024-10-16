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
| 07FFF49BD963A210A7F0B079283704D6 | 2024.10.03 00:00.00 -<br>2025.10.15 23:59:59 | in use from 03.10.2024 |​ [DER](certificates/sid_demo_sk_ee_2024_DER.crt "Certificate in DER format"), [PEM](certificates/sid_demo_sk_ee_2024_PEM.crt "Certificate in PEM format") |
| 0D3E86BEA5BF360917F73F5B1C41F892| 2023.09.18 00:00.00 -<br>2024.10.14 23:59:59 | Not in use |​  |

Smart-ID login buttons. Free to use! [Download](https://github.com/SK-EID/smart-id-documentation/raw/master/files/Smart-ID_login.zip)  


## Smart-ID Basic (ADVANCED) level accounts

DEMO relyingPartyUUID has no access to Smart-ID Basic accounts. If you would like to test with Smart-ID Basic accounts please write to support@sk.ee .

*   When using "certificateLevel":"ADVANCED" with wrong relyingPartyUUID in requests then HTTP error _403 Forbidden_ is returned.
*   When user has only Smart-ID Basic account then HTTP error _404 Not Found_ is returned.



# Test accounts for automated testing

### Accounts
> [!NOTE]  
> Account numbers with EndResult!=OK have changed on 16.10.2024 (New CA chains!)

|  EndResult | Country | Document Number | Comment |
|---|---|---|---|
| OK | EE<br/>LT<br/>LV<br/>BE | PNOEE-40504040001-MOCK-Q<br />PNOLT-40504040001-MOCK-Q<br />PNOLV-050404-10008-MOCK-Q<br/>PNOBE-05040400032-MOCK-Q | Issued using:<br />**TEST of SK ID Solutions EID-Q 2024E**|
| OK | LT<br/>LV | PNOLT-40504049999-MOCK-NQ<br />PNOLV-050404-19993-MOCK-NQ | Issued using:<br />**TEST of SK ID Solutions EID-NQ 2021E**|
| OK | EE<br/>LT<br/>LV<br/>BE | PNOEE-50609019996-MOCK-Q<br />PNOLT-50609019996-MOCK-Q<br />PNOLV-010906-29990-MOCK-Q<br/>PNOBE-06090199964-MOCK-Q | New EID16 Certificate profile|
| OK | LT<br/>LV | PNOLT-50609019985-MOCK-NQ<br />PNOLV-010906-29982-MOCK-NQ | New NQSK16 Certificate profile|
| OK | EE<br/>LT<br/>LV<br/>BE | PNOEE-50001029996-MOCK-Q<br />PNOLT-50001029996-MOCK-Q<br />PNOLV-020100-29990-MOCK-Q<br/>PNOBE-00010299944-MOCK-Q | Adult |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039914-MOCK-Q<br />PNOLT-30303039914-MOCK-Q<br />PNOLV-030303-10012-MOCK-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039816-MOCK-Q<br />PNOLT-30303039816-MOCK-Q<br /> PNOLV-030303-10215-MOCK-Q| User has other active account|
| OK | EE<br>LT<br/>LV | PNOEE-50701019992-MOCK-Q<br />PNOLT-50701019992-MOCK-Q<br />PNOLV-010107-20007-MOCK-Q<br />PNOLV-329999-88807-MOCK-Q | User age is under 18 (01.01.2007) |
| OK | EE<br/>LT<br/>LV | PNOEE-30303039903-MOCK-Q<br />PNOLT-30303039903-MOCK-Q<br />PNOLV-030303-10004-MOCK-Q | No numbers in names|
| OK | EE<br/>LT<br/>LV | PNOEE-40404049996-MOCK-Q<br />PNOLT-40404049996-MOCK-Q<br />PNOLV-040404-19999-MOCK-Q | |
| OK | EE<br/>LT<br/>LV | PNOEE-40404049985-MOCK-Q<br />PNOLT-40404049985-MOCK-Q<br />PNOLV-040404-19980-MOCK-Q | |
| OK | LV | PNOLV-311299-19993-MOCK-Q<br />PNOLV-329999-99901-MOCK-Q | dateOfBirth in separate field |
| OK | LV | PNOLV-329999-99709-MOCK-Q | No dateOfBirth in separate field |
| OK | LT<br/>LV | PNOLT-49912318881-MOCK-NQ<br />PNOLV-311299-18886-MOCK-NQ | |
| USER_REFUSED | EE<br/>LT<br/>LV<br/>BE | PNOEE-30403039917-MOCK-Q<br/> PNOLT-30403039917-MOCK-Q<br/> PNOLV-030403-10016-MOCK-Q<br/>PNOBE-00010238349-MOCK-Q | |
| USER_REFUSED<br/>_DISPLAYTEXTANDPIN | EE<br/>LT<br/>LV<br/>BE | PNOEE-30403039928-MOCK-Q<br />PNOLT-30403039928-MOCK-Q<br />PNOLV-030403-10024-MOCK-Q<br/>PNOBE-00010267350-MOCK-Q  | v1 response USER_REFUSED|
| USER_REFUSED<br/>_VC_CHOICE | EE<br/>LT<br/>LV<br/>BE |PNOEE-30403039939-MOCK-Q<br/>PNOLT-30403039939-MOCK-Q<br/>PNOLV-030403-10032-MOCK-Q<br/>PNOBE-00010266756-MOCK-Q  | v1 response USER_REFUSED|
| USER_REFUSED<br/>_CONFIRMATIONMESSAGE|EE<br/>LT<br/>LV<br/>BE| PNOEE-30403039946-MOCK-Q<br />PNOLT-30403039946-MOCK-Q<br />PNOLV-030403-10040-MOCK-Q<br/>PNOBE-00010232708-MOCK-Q | v1 response USER_REFUSED|
| USER_REFUSED<br/>_CONFIRMATIONMESSAGE<br />_WITH_VC_CHOICE  |EE<br/>LT<br/>LV<br/>BE| PNOEE-30403039950-MOCK-Q<br/>PNOLT-30403039950-MOCK-Q<br/>PNOLV-030403-10059-MOCK-Q<br/>PNOBE-00010211724-MOCK-Q | v1 response USER_REFUSED|
| USER_REFUSED<br/>_CERT_CHOICE  |EE<br/>LT<br/>LV<br/>BE|PNOEE-30403039961-MOCK-Q<br/>PNOLT-30403039961-MOCK-Q<br/>PNOLV-030403-10067-MOCK-Q<br/>PNOBE-00010221523-MOCK-Q | v1 response USER_REFUSED|
| WRONG_VC  |EE<br/>LT<br/>LV<br/>BE|PNOEE-30403039972-MOCK-Q<br/>PNOLT-30403039972-MOCK-Q<br/>PNOLV-030403-10075-MOCK-Q<br/>PNOBE-00010216276-MOCK-Q  | |
| TIMEOUT |EE<br/>LT<br/>LV<br/>BE| PNOEE-30403039983-MOCK-Q<br/>PNOLT-30403039983-MOCK-Q<br/>PNOLV-030403-10083-MOCK-Q<br/>PNOBE-00010220335-MOCK-Q | |
