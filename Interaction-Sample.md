Sample requests with app visualization:
 
<table>
<tr>
<td style="width:60%"> Request </td> <td colspan="2"> App visualization</td>
</tr>
<tr>
<td rowspan="2">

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
<td colspan="2">
<img src="images/displayTextAndPIN_1.png" width="200">
</td>
</tr>
<tr>

<td><img src="images/displayTextAndPIN_1_watch.png" width="200"></td>
<td><img src="images/displayTextAndPIN_1_watch_pinentry.PNG" width="200"></td>
</tr>
<tr>
<td style="width:60%" rowspan="2">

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
<img src="images/verificationCodeChoice_1.png" width="200">
</td><td>
<img src="images/verificationCodeChoice_2.png" width="200">

</td>
</tr>
<tr>
<td><img src="images/verificationCodeChoice_1_watch.png" width="200"></td>
<td><img src="images/displayTextAndPIN_1_watch_pinentry.PNG" width="200"></td>
</tr>
<tr>
<td style="width:60%" rowspan="2">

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
<img src="images/confirmationMessage_1.png" width="200">
</td><td>
<img src="images/confirmationMessage_2.png" width="200">

</td>
</tr>
<tr>
<td><img src="images/confirmationMessage_1_watch.PNG" width="200"></td>
<td><img src="images/displayTextAndPIN_1_watch_pinentry.PNG" width="200"></td>
</tr>
<tr>
<td style="width:60%" rowspan="2">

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
            "displayText200": 
"confirmationMessageAndVerificationCodeChoice, max 200 chars of text"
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
<img src="images/confirmationMessageAndVerificationCodeChoice_1.png" width="200">
</td><td>
<img src="images/confirmationMessageAndVerificationCodeChoice_2.png" width="200">
</td>
</tr>
<tr>
<td><img src="images/confirmationMessageAndVerificationCodeChoice_1_watch.png" width="200"></td>
<td><img src="images/displayTextAndPIN_1_watch_pinentry.PNG" width="200"></td>
</tr>
</table>