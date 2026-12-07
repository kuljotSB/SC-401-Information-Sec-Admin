
# Lab: Microsoft Purview Advanced Message Encryption

## Business Scenario

Nexora Global frequently shares confidential payroll information, employee records and commercial agreements with external business partners.

The Information Security team wants to implement additional controls over encrypted messages, including:

- Organization-specific encryption portal branding.
- Time-limited access to confidential emails.
- Revocation of access after email delivery.
- Monitoring external recipient activity.

## Prerequisites

- Microsoft 365 E5 or equivalent Advanced Message Encryption licensing.
- Microsoft Purview Message Encryption configured.
- Exchange Online PowerShell module.
- Appropriate Exchange administrator permissions.
- External Gmail account for testing.

## Task 1: Connect to Exchange Online

```powershell
Connect-ExchangeOnline
```

Review existing encryption configurations:

```powershell
Get-OMEConfiguration
```

Inspect the default configuration:

```powershell
Get-OMEConfiguration -Identity "OME Configuration" |
    Format-List
```

## Task 2: Create a Custom Encryption Template

Create a dedicated encryption template for Nexora Global HR.

```powershell
New-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging"
```

Configure the branding:

```powershell
Set-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" `
    -BackgroundColor "#142D4E" `
    -IntroductionText "You have received a secure message from Nexora Global." `
    -EmailText "Nexora Global HR - Confidential Communication" `
    -PortalText "Nexora Global Secure Messaging Portal" `
    -ReadButtonText "Read Secure Message" `
    -DisclaimerText "This communication contains confidential employee information intended only for authorized recipients."
```

### Optional: Upload a Company Logo

```powershell
Set-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" `
    -Image ([System.IO.File]::ReadAllBytes("C:\Nexora\logo.png"))
```

Recommended logo specifications:

- Dimensions: 170 x 70 pixels.
- File size: Less than 40 KB.
- Format: PNG.

## Task 3: Configure Recipient Authentication

Enable one-time passcode authentication.

Disable social identity authentication to demonstrate OTP-based access.

```powershell
Set-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" `
    -OTPEnabled $true `
    -SocialIdSignIn $false
```

| Authentication Setting | Value |
|---|---|
| One-Time Passcode | Enabled |
| Social Identity Sign-In | Disabled |

## Task 4: Configure Message Expiration

Configure encrypted messages to expire after one day.

```powershell
Set-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" `
    -ExternalMailExpiryInDays 1
```

Verify the configuration:

```powershell
Get-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" |
    Format-List
```

Review the ExternalMailExpiryInterval property.

| Setting | Value |
|---|---|
| Expiration Period | 1 day |
| Applicable Recipients | External |
| Access Method | Encryption Portal |

Supported expiration periods range from 1 to 730 days.

A value of 0 disables expiration.

## Task 5: Create an Exchange Mail Flow Rule

Navigate to:

Exchange admin center > Mail flow > Rules

Create a new rule.

| Setting | Value |
|---|---|
| Rule Name | Nexora - Advanced HR Message Encryption |
| Condition 1 | Recipient is located outside the organization |
| Condition 2 | Subject includes any of these words |
| Keyword | Nexora Secure HR |
| Action 1 | Apply Office 365 Message Encryption and rights protection |
| RMS Template | Do Not Forward |
| Action 2 | Apply custom branding to OME messages |
| Branding Template | Nexora HR Secure Messaging |
| Rule Mode | Enforce |

Save and enable the rule.

Alternatively, create the rule using PowerShell:

```powershell
New-TransportRule `
    -Name "Nexora - Advanced HR Message Encryption" `
    -SentToScope NotInOrganization `
    -SubjectContainsWords "Nexora Secure HR" `
    -ApplyRightsProtectionTemplate "Do Not Forward" `
    -ApplyRightsProtectionCustomizationTemplate "Nexora HR Secure Messaging" `
    -Mode Enforce
```

Ensure the rule does not conflict with encryption rules from previous labs.

Allow time for rule propagation.

## Task 6: Test Advanced Message Encryption

Send an email to an external Gmail account.

Do not manually enable encryption.

### Sample Email 1

Subject: Nexora Secure HR - Employee Payroll

```text
Hi Team,

Please process the following confidential payroll record.

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Monthly Salary: USD 7,200

This information is provided for payroll processing only.

Regards,
Nexora Global HR
```

### Validate the Recipient Experience

Open the email from the external Gmail account.

Verify:

- Nexora Global custom branding.
- Customized introduction and disclaimer.
- Customized Read Secure Message button.
- One-time passcode authentication.
- Message expiration information.
- Restricted forwarding, copying and printing.

Authenticate using the one-time passcode and read the message.

## Task 7: Revoke a Message as the Sender

Open Outlook on the web.

Navigate to:

Sent Items > Previously sent encrypted message

Select Remove external access, if available.

Confirm the revocation.

Return to the external Gmail account and attempt to access the encrypted message again.

Expected Result:

The recipient is informed that the sender has revoked access.

The notification email remains in the recipient's mailbox, but the protected content can no longer be accessed through the encryption portal.

## Task 8: Revoke a Message as an Administrator

Send another encrypted message to the external Gmail account.

### Sample Email 2

Subject: Nexora Secure HR - Employee Investigation

```text
Hi Team,

Please review the following confidential employee record.

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance

This information must remain restricted to authorized recipients.

Regards,
Nexora Global HR
```

### Retrieve the Message ID

Navigate to:

Exchange admin center > Mail flow > Message trace

Search using the sender and recipient addresses.

Open the message details and copy the Message ID.

Alternatively, retrieve the message using PowerShell:

```powershell
Get-MessageTraceV2 `
    -SenderAddress "admin@yourtenant.onmicrosoft.com" `
    -RecipientAddress "externaluser@gmail.com" `
    -StartDate (Get-Date).AddHours(-2) `
    -EndDate (Get-Date) |
    Format-Table Subject, MessageId, Status
```

Store the Message ID:

```powershell
$messageId = "<MESSAGE-ID>"
```

### Verify Revocation Eligibility

```powershell
Get-OMEMessageStatus -MessageId $messageId |
    Format-Table Subject, IsRevocable, Revoked
```

Expected:

| Property | Value |
|---|---|
| IsRevocable | True |
| Revoked | False |

### Revoke the Message

```powershell
Set-OMEMessageRevocation `
    -MessageId $messageId `
    -Revoke $true
```

Verify:

```powershell
Get-OMEMessageStatus -MessageId $messageId |
    Format-Table Subject, Revoked
```

Expected:

Revoked: True

Attempt to reopen the encrypted message using the external Gmail account.

## Task 9: Validate Message Expiration

Send a third encrypted message.

### Sample Email 3

Subject: Nexora Secure HR - Temporary Employee Access

```text
Hi Team,

Please verify the following employee record.

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security

This information is available for a limited period only.

Regards,
Nexora Global HR
```

Verify that the message can be accessed before expiration.

Do not revoke this message.

After 24 hours, attempt to access the message again through the encryption portal.

Expected Result:

- The notification email remains available.
- The protected message can no longer be opened.
- The encryption portal displays an expiration-related error.

## Task 10: Monitor Encrypted Message Activity

Explore the Message Encryption report in the Microsoft Purview portal.

Review available information:

- Sender and recipient.
- Message subject.
- Message ID.
- Encryption status.
- Revocation status.

Explore encrypted message portal activity logs to monitor external recipient interactions.

Allow time for reporting data to become available.

## Task 11: Test Rule Conditions

| Test | Recipient | Keyword Present | Expected Result |
|---|---|---|---|
| 1 | External | Yes | Advanced Message Encryption |
| 2 | External | No | Rule not triggered |
| 3 | Internal | Yes | Rule not triggered |
| 4 | Internal | No | Rule not triggered |

Other configured encryption policies may still apply.

## Task 12: Clean Up

Disable the lab-specific mail flow rule:

```powershell
Disable-TransportRule `
    -Identity "Nexora - Advanced HR Message Encryption"
```

Get encryption template:
```powershell
Get-OMEConfiguration | Format-Table Identity
```

Delete the lab-specific encryption template:
```powershell
Remove-OMEConfiguration `
    -Identity "Nexora HR Secure Messaging" `
    -Confirm:$false
```

Verify deletion:
```powershell
Get-OMEConfiguration | Format-Table Identity
```

## Important Notes

- Advanced Message Encryption extends standard Purview Message Encryption.
- Multiple custom encryption templates can be created.
- Custom branding can enforce a portal-based recipient experience.
- Expiration and revocation apply to eligible external, portal-accessed messages.
- Revocation does not delete the notification email.
- Revocation cannot undo information already captured by a recipient.
- Message expiration is different from retention and deletion.
- Message revocation is different from Outlook message recall.
- One-time passcode expiration is different from message expiration.
- The minimum configurable message expiration period is one day.

## References

- https://learn.microsoft.com/en-us/purview/ome-advanced-message-encryption
- https://learn.microsoft.com/en-us/purview/ome-advanced-expiration
- https://learn.microsoft.com/en-us/purview/revoke-ome-encrypted-mail
- https://learn.microsoft.com/en-us/purview/add-your-organization-brand-to-encrypted-messages
