
# Lab: Microsoft Purview Information Protection Client

## Business Scenario

Nexora Global employees store sensitive information in local files, including PDF documents and images.

The Information Security team wants to extend sensitivity labelling beyond Microsoft 365 applications using the Microsoft Purview Information Protection client.

## Prerequisites

- Windows 10 or Windows 11.
- Local administrator permissions.
- Published sensitivity label: `Nexora Confidential`.
- Existing label publishing policy.

## Task 1: Install the Information Protection Client

Download the Microsoft Purview Information Protection client:

https://www.microsoft.com/en-us/download/details.aspx?id=53018

Install the client using the downloaded installer.

The installation includes:

- Information Protection File Labeler.
- Information Protection Viewer.
- PurviewInformationProtection PowerShell module.

Restart Windows if prompted.

## Task 2: Prepare Testing Files

Create the following directory:

```powershell
New-Item -ItemType Directory -Path "C:\NexoraHR" -Force
```

Prepare the following files:

| File | Description |
|---|---|
| Employee_Onboarding.docx | Reuse the previous lab document |
| Employee_Onboarding.pdf | Export the Word document as PDF |
| Employee_ID_Card.png | Reuse the OCR lab image |
| Employee_Records.txt | Plain-text employee information |
| Employee_Records.csv | Reuse the EDM reference dataset |

Sample content for `Employee_Records.txt`:

```text
NEXORA GLOBAL - EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
```

## Task 3: Apply a Label Using File Explorer

- Right-click `Employee_Onboarding.docx`.
- Select Show more options, if required.
- Select Apply sensitivity label.
- Sign in using the lab user account if prompted.
- Select Nexora Confidential.
- Apply the label.

Open the document in Microsoft Word and verify the sensitivity label.

## Task 4: Label Non-Office Files

Repeat the labelling process for:

- Employee_Onboarding.pdf
- Employee_ID_Card.png
- Employee_Records.txt
- Employee_Records.csv

Observe the differences in supported labelling behaviour.

| File Type | Labelling Without Encryption |
|---|---|
| DOCX | Supported |
| PDF | Supported |
| PNG | Supported |
| TXT | Not supported |
| CSV | Not supported |

TXT and CSV files require an encryption-enabled label for protection through the client.

## Task 5: Perform Bulk Labelling

- Select multiple supported files in File Explorer.
- Right-click and select Apply sensitivity label.
- Select Nexora Confidential.
- Apply the label.

Alternatively, apply the label to the NexoraHR folder.

The client processes supported files within the folder rather than assigning a sensitivity label to the folder itself.

## Task 6: Inspect Labels Using PowerShell

Open Windows PowerShell.

```powershell
Import-Module PurviewInformationProtection
```

Inspect a single file:

```powershell
Get-FileStatus -Path "C:\NexoraHR\Employee_Onboarding.docx"
```

Inspect all files:

```powershell
Get-FileStatus -Path "C:\NexoraHR"
```

Display selected properties:

```powershell
Get-FileStatus -Path "C:\NexoraHR" |
    Format-Table FileName, IsLabeled, MainLabelName, IsRMSProtected
```

Observe:

- Label name and ID.
- Labelling method.
- Labelling date.
- Rights Management protection status.

## Task 7: Apply Labels Using PowerShell

Retrieve the label ID from an already labelled document.

```powershell
$labelId = (
    Get-FileStatus -Path "C:\NexoraHR\Employee_Onboarding.docx"
).MainLabelId
```

Apply the label to a PDF document:

```powershell
Set-FileLabel `
    -Path "C:\NexoraHR\Employee_Onboarding.pdf" `
    -LabelId $labelId
```

Apply the label to supported, unlabelled Word documents:

```powershell
Get-ChildItem "C:\NexoraHR" -Filter *.docx -File -Recurse |
    Get-FileStatus |
    Where-Object { $_.IsLabeled -eq $false } |
    Set-FileLabel -LabelId $labelId
```

Verify:

```powershell
Get-FileStatus -Path "C:\NexoraHR"
```

## Task 8: Export a Classification Report

```powershell
Get-FileStatus -Path "C:\NexoraHR" |
    Export-Csv -Path "C:\NexoraClassificationReport.csv" `
    -NoTypeInformation
```

Open the CSV report and review the classification and protection status.

## Task 9: Demonstrate Generic Encryption (Optional)

Edit the Nexora Confidential sensitivity label.

| Setting | Value |
|---|---|
| Encryption | Enabled |
| Permissions | Assign permissions now |
| Authorized Users | Selected Nexora HR users |
| Permissions Level | Co-Owner for lab testing |

Wait for policy propagation.

Apply the updated label to:

```text
Employee_Records.txt
```

Observe:

- Protected file extension.
- Authentication requirements.
- Access through the Information Protection Viewer.
- Access denied when using an unauthorized account.

Generic encryption typically produces a .pfile extension or another configured protected extension.

Use copies of the original files for encryption testing.

## Task 10: Remove a Sensitivity Label

Select a labelled file in File Explorer.

- Select Apply sensitivity label.
- Remove the label, if permitted.
- Provide justification if prompted.

Verify using:

```powershell
Get-FileStatus -Path "C:\NexoraHR"
```

## Important Notes

- Modern Microsoft 365 applications have built-in sensitivity labelling.
- The Information Protection client is not required for native Office labelling.
- The client extends labelling to File Explorer and PowerShell.
- Native encryption and generic encryption behave differently.
- File inspection support does not necessarily imply labelling support.
- Folder labelling processes individual files.
- The client is different from the Information Protection scanner.
- Service-side auto-labelling policies do not scan arbitrary local Windows folders.

## References

- [Information Protection Client](https://learn.microsoft.com/en-us/purview/information-protection-client)
- [Get-FileStatus](https://learn.microsoft.com/en-us/powershell/module/purviewinformationprotection/get-filestatus)
- [Set-FileLabel](https://learn.microsoft.com/en-us/powershell/module/purviewinformationprotection/set-filelabel)
