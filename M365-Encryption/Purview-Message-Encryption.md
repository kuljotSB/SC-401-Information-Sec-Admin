
# Lab: Microsoft Purview Message Encryption

## Business Scenario

Nexora Global's HR department frequently exchanges confidential employee information with internal employees and external payroll providers.

The Information Security team wants to encrypt sensitive emails and restrict unauthorized forwarding, copying and printing.

## Prerequisites

- Microsoft 365 E5 or appropriate licensing.
- Exchange Online mailbox.
- Azure Rights Management enabled.
- External email account (Gmail or Outlook.com).
- Exchange Online PowerShell module.

## Task 1: Verify Message Encryption Configuration

Install Powershell module for Exchange Online if not already installed.

```powershell
Install-Module -Name ExchangeOnlineManagement
```

Connect to Exchange Online PowerShell.

```powershell
Connect-ExchangeOnline
```

Verify Information Rights Management configuration.

```powershell
Get-IRMConfiguration
```

Verify the following properties:

| Property | Expected Value |
|---|---|
| AzureRMSLicensingEnabled | True |
| InternalLicensingEnabled | True |

If Azure RMS licensing is disabled:

```powershell
Set-IRMConfiguration -AzureRMSLicensingEnabled $true
```

Test the configuration:

```powershell
Test-IRMConfiguration `
    -Sender "admin@yourtenant.onmicrosoft.com"
```

## Task 2: Send an Email Using Encrypt-Only

Open Outlook and compose a new email to an external Gmail account.

Navigate to:

**Options > Encrypt > Encrypt**

### Sample Email

Subject: Nexora Global - Confidential Payroll Information

```text
Hi Team,

Please process the following employee payroll record.

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Monthly Salary: USD 7,200

Regards,
Nexora Global HR
```

Send the email.

### Validate Recipient Experience

- Open the email using the external Gmail account.
- Select Read the message, if presented.
- Authenticate using the available sign-in method or one-time passcode.
- Read the encrypted message.
- Attempt to reply, forward, copy and print.

Expected: The authorized recipient can read the encrypted message and generally perform standard email operations.

## Task 3: Send an Email Using Do Not Forward

Compose another email.

Navigate to:

**Options > Encrypt > Do Not Forward**

### Sample Email

Subject: Nexora Global - Confidential Employee Investigation

```text
Hi Team,

An internal investigation has been initiated
concerning the following employee record.

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance

This information must not be distributed
outside the authorized recipient list.

Regards,
Nexora Global HR
```

Send the email to an internal user and an external Gmail account.

### Validate Recipient Experience

Attempt the following operations:

| Operation | Expected Behaviour |
|---|---|
| Read | Allowed |
| Reply | Allowed |
| Forward | Restricted |
| Copy | Restricted |
| Print | Restricted |

Restrictions depend on the supported recipient application.

## Task 4: Compare Encryption Options

| Capability | Encrypt-Only | Do Not Forward |
|---|---|---|
| Message Encryption | Yes | Yes |
| Recipient Authentication | Yes | Yes |
| Forwarding | Allowed | Restricted |
| Copying | Allowed | Restricted |
| Printing | Allowed | Restricted |
| External Recipients | Supported | Supported |

## Task 5: Configure Automatic Message Encryption

Navigate to:

**Exchange admin center > Mail flow > Rules**

Create a new mail flow rule.

| Setting | Value |
|---|---|
| Rule Name | Nexora - Encrypt External HR Emails |
| Condition 1 | The recipient is located outside the organization |
| Condition 2 | The subject or body includes any of these words |
| Keyword | Nexora Confidential |
| Action | Apply Office 365 Message Encryption and rights protection |
| RMS Template | Encrypt |
| Rule Mode | Enforce |

Save and enable the rule.

Allow time for rule propagation.

## Task 6: Test Automatic Message Encryption

Send the following email to an external Gmail account without manually selecting encryption.

Subject: Nexora Confidential - Employee Payroll

```text
Hi Team,

Please review the following payroll information.

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security
Monthly Salary: USD 9,100

Regards,
Nexora Global HR
```

Expected: Exchange automatically encrypts the message.

### Additional Tests

| Recipient | Subject Contains Keyword | Expected Result |
|---|---|---|
| External | Yes | Encrypted |
| External | No | Not encrypted by this rule |
| Internal | Yes | Not encrypted by this rule |
| Internal | No | Not encrypted by this rule |

## Task 7: Customize the Encryption Portal (Optional)

Connect to Exchange Online PowerShell.

Review existing OME configurations:

```powershell
Get-OMEConfiguration
```

Create a custom branding configuration:

```powershell
New-OMEConfiguration -Identity "Nexora Branding"
```

Configure branding:

```powershell
Set-OMEConfiguration `
    -Identity "Nexora Branding" `
    -BackgroundColor "#142D4E" `
    -IntroductionText "You have received a secure message from Nexora Global." `
    -EmailText "Nexora Global Secure Messaging" `
    -DisclaimerText "This message contains confidential business information."
```

Create a separate mail flow rule to apply the custom OME branding configuration to matching encrypted messages.

Custom branding configurations require appropriate Advanced Message Encryption licensing.

## Task 8: Explore Advanced Message Encryption (Optional)

Explore the following capabilities:

- Custom encryption portal branding.
- Message expiration.
- Revocation of eligible encrypted messages.
- Control over external recipient access.

Message revocation and expiration have limitations based on how the recipient accesses the encrypted message.

## Important Notes

- Purview Message Encryption is powered by Azure Rights Management.
- External recipients do not necessarily require Microsoft 365 licences.
- Encrypt-Only protects confidentiality without restricting forwarding.
- Do Not Forward adds usage restrictions.
- Encryption can be applied manually, through sensitivity labels or Exchange mail flow rules.
- Message encryption is different from TLS transport encryption.
- Usage restrictions do not prevent every form of information capture.
- Disable the test mail flow rule after completing the lab.

## References

- [Purview Message Encryption](https://learn.microsoft.com/en-us/purview/ome)
- [Set Up Message Encryption](https://learn.microsoft.com/en-us/purview/set-up-new-message-encryption-capabilities)
- [Define Mail Flow Rules for Message Encryption](https://learn.microsoft.com/en-us/purview/define-mail-flow-rules-to-encrypt-email)
- [Advanced Message Encryption](https://learn.microsoft.com/en-us/purview/advanced-message-encryption)
