
# Lab: Create and Publish a Sensitivity Label

## Business Scenario

Nexora Global wants employees to classify sensitive business documents and emails as confidential using Microsoft Purview sensitivity labels.

## Task 1: Create a Sensitivity Label

Navigate to:

**Purview > Information Protection > Sensitivity labels > Create a label**

### Label Configuration

| Setting | Value |
|---|---|
| Name | Nexora Confidential |
| Display Name | Nexora Confidential |
| Description for Users | Sensitive business information intended for authorized Nexora Global employees. |
| Description for Administrators | Enterprise label for confidential business information. |
| Scope | Files and emails |
| Encryption | Disabled |
| Content Marking | Enabled |
| Auto-labelling | Disabled |

### Content Marking

| Setting | Value |
|---|---|
| Header | NEXORA GLOBAL - CONFIDENTIAL |
| Header Font Size | 12 |
| Header Colour | Red |
| Footer | For Internal Use Only |
| Footer Font Size | 10 |
| Footer Colour | Gray |
| Watermark | CONFIDENTIAL |
| Watermark Colour | Red |
| Watermark Layout | Diagonal |

Review and create the sensitivity label.

## Task 2: Create a Label Publishing Policy

Navigate to:

**Purview > Information Protection > Publishing policies > Publish labels**

| Setting | Value |
|---|---|
| Policy Name | Nexora Global - Labelling Policy |
| Description | Publishes the Nexora Confidential sensitivity label. |
| Published Label | Nexora Confidential |
| Target Users | Selected lab users |

### Policy Settings

| Setting | Value |
|---|---|
| Mandatory Labelling | Disabled |
| Require Justification to Remove or Lower Labels | Enabled |
| Default Document Label | None |
| Default Email Label | None |
| Inherit Label from Email Attachments | Enabled |
| Custom Help Page | Disabled |

Review and publish the policy.

Allow up to 24 hours for policy propagation.

## Task 3: Test Manual Labelling

Open Microsoft Word using a targeted user account.

Reuse `Sarah_Mitchell_Onboarding.docx` from the document fingerprinting lab.

- Navigate to the Sensitivity menu.
- Apply Nexora Confidential.
- Verify the header, footer and watermark.
- Save and reopen the document.
- Verify label persistence.

## Task 4: Test Label Removal

Remove the Nexora Confidential label.

Provide the following justification when prompted:

```text
The document has been reviewed and no longer
contains confidential business information.
```

Verify that the label is removed.

## Task 5: Test Labelling in Outlook

Compose a new email.

```text
Subject: Confidential Employee Records

Hi Team,

Please find attached the employee onboarding
records for internal HR processing.

Regards,
Nexora Global HR
```

Apply the Nexora Confidential label.

Verify the label and supported content markings.

## Task 6: Test Attachment Label Inheritance

- Create a new unlabelled email.
- Attach the labelled employee onboarding document.
- Verify whether Outlook applies the Nexora Confidential label.

## Task 7: Explore Default and Mandatory Labelling

Edit the existing publishing policy.

| Setting | Updated Value |
|---|---|
| Default Document Label | Nexora Confidential |
| Default Email Label | Nexora Confidential |
| Mandatory Labelling | Enabled |

After policy propagation:

- Create a new Word document.
- Verify default label application.
- Create a new Outlook email.
- Verify default label application.
- Attempt to remove the label and save or send.

## Important Notes

- Creating a label does not automatically publish it.
- Publishing policies control label availability and labelling behaviour.
- Content marking does not enforce access restrictions.
- Watermarks are not applied to email bodies.
- Client behaviour depends on application support and policy propagation.
- Retain the label and publishing policy for subsequent labs.

## References

- [Sensitivity Labels](https://learn.microsoft.com/en-us/purview/sensitivity-labels)
- [Create and Publish Sensitivity Labels](https://learn.microsoft.com/en-us/purview/create-sensitivity-labels)
