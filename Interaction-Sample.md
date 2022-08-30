Sample requests with app visualization:

<table>
<tr>
<td> Request </td> <td> App visualization</td>
</tr>
<tr>
<td>

```
{
    "relyingPartyUUID": "00000000-0000-0000-0000-000000000000",
    "relyingPartyName": "DEMO",
    "certificateLevel":"QUALIFIED",
    "hash": "f0V3/BMEKtvftIRhR+x...",
    "hashType": "SHA512",
    "allowedInteractionsOrder": [
        {
            "type": "displayTextAndPIN",
            "displayText60": "displayTextAndPIN, max 60 chars of text"
        }
  ]
}
```
</td>
<td>
![](https://github.com/SK-EID/smart-id-documentation/wiki/images/displayTextAndPIN_1.png|width=300)
</td>
</tr>
<tr>
<td>

```
{
    "relyingPartyUUID": "00000000-0000-0000-0000-000000000000",
    "relyingPartyName": "DEMO",
    "certificateLevel":"QUALIFIED",
    "hash": "f0V3/BMEKtvftIRhR+x...",
    "hashType": "SHA512",
    "allowedInteractionsOrder": [
        {
            "type": "verificationCodeChoice",
            "displayText60": "verificationCodeChoice, max 60 chars of text"
        }
  ]

}
```
</td>
<td> 
![](images/verificationCodeChoice_1.png|width=300)
![](images/verificationCodeChoice_2.png|width=300)
</td>
</tr>

<tr>
<td>

```
{
    "relyingPartyUUID": "00000000-0000-0000-0000-000000000000",
    "relyingPartyName": "DEMO",
    "certificateLevel":"QUALIFIED",
    "hash": "f0V3/BMEKtvftIRhR+x...",
    "hashType": "SHA512",
    "allowedInteractionsOrder": [
        {
            "type": "confirmationMessage",
            "displayText200": "confirmationMessage, max 200 chars of text"
        },
        {
            "type": "displayTextAndPIN",
            "displayText60": "displayTextAndPIN, max 60 chars of text"
        }
  ]
}
```
</td>
<td> 
![](images/confirmationMessage_1.png|width=300)
![](images/confirmationMessage_2.png|width=300)
</td>
</tr>

<tr>
<td>

```
{
    "relyingPartyUUID": "00000000-0000-0000-0000-000000000000",
    "relyingPartyName": "DEMO",
    "certificateLevel":"QUALIFIED",
    "hash": "f0V3/BMEKtvftIRhR+x...",
    "hashType": "SHA512",
    "allowedInteractionsOrder": [
        {
            "type": "confirmationMessageAndVerificationCodeChoice",
            "displayText200": "confirmationMessageAndVerificationCodeChoice, max 200 chars of text"
        },
        {
            "type": "verificationCodeChoice",
            "displayText60": "verificationCodeChoice, max 60 chars of text"
        }
  ]

}
```
</td>
<td> 
![](images/confirmationMessageAndVerificationCodeChoice_1.png|width=300)
![](images/confirmationMessageAndVerificationCodeChoice_2.png|width=300)
</td>
</tr>
</table>