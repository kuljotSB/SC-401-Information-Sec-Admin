
# Lab: Create and Publish a Retention Label

## Business Scenario

Nexora Global requires employee records and HR
documentation to be retained for seven years.

Instead of applying retention to every document
within a SharePoint site or mailbox, the organization
wants employees to classify individual records
using retention labels.

## Prerequisites

- Microsoft Purview Data Lifecycle Management licensing.
- Appropriate compliance administrator permissions.
- SharePoint Online test site.
- Exchange Online test mailbox.
- OneDrive for Business test account.

## Task 1: Create a Retention Label

Navigate to:

Microsoft Purview > Solutions >
Data Lifecycle Management > Retention labels

Select Create a label.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora Employee Records |
| Description for Users | Apply this label to employee records that must be retained for seven years. |
| Description for Admins | Retention label for Nexora Global HR and employee documentation. |

## Task 2: Configure Retention Settings

Under Define label settings, select:

Retain items forever or for a specific period.

Configure:

| Setting | Value |
|---|---|
| Retention Period | 7 years |
| Start Retention Period | When items were labeled |
| Action During Retention | Retain items |
| Action After Retention | Delete items automatically |

Do not configure the label to mark items as
records or regulatory records.

These capabilities will be covered separately
under Records Management.

Review the configuration and create the label.

## Task 3: Create a Retention Label Publishing Policy

After creating the retention label, select:

Publish this label

Alternatively, navigate to:

Data Lifecycle Management > Policies > Label policies

Select Publish labels.

Configure:

| Setting | Value |
|---|---|
| Retention Label | Nexora Employee Records |
| Administrative Units | Full directory |
| Policy Scope | Static |
| Policy Name | Nexora Global - Retention Label Policy |
| Description | Publish the employee records retention label to designated organizational locations. |

## Task 4: Configure Policy Locations

Enable the following locations:

| Location | Status |
|---|---|
| Exchange mailboxes | Enabled |
| SharePoint sites | Enabled |
| OneDrive accounts | Enabled |
| Microsoft 365 Group mailboxes and sites | As required |
| Exchange public folders | Disabled |

Include the designated test mailbox,
SharePoint site and OneDrive account.

For Microsoft 365 group-connected SharePoint sites,
use the Microsoft 365 Group mailboxes and sites
location as appropriate.

Review the configuration and publish the policy.

Allow up to seven days for the retention label
to become available in the selected locations.

## Task 5: Prepare Testing Documents

Create the following documents.

### Employee_Record.docx

NEXORA GLOBAL - EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Annual Salary: USD 86,400

### Company_Announcement.docx

NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will
take place next Friday.

All employees are invited to participate.

Upload both documents to the designated
SharePoint document library.

## Task 6: Manually Apply a Retention Label

Navigate to the SharePoint document library.

Select Employee_Record.docx.

Open the Details pane.

Locate the Apply label field.

Select:

Nexora Employee Records

Leave Company_Announcement.docx unlabelled.

Verify the retention label applied to the
employee record.

The retention period begins when the label
is applied to the document.

## Task 7: Test Retention Behavior

Modify Employee_Record.docx.

Change the annual salary to USD 90,000.

Save the document.

Attempt to delete the document.

Depending on tenant retention settings,
the deletion may be allowed or restricted.

If deletion is permitted, the retained content
is preserved in the Preservation Hold Library.

The label does not declare the document as
a record, so record-specific restrictions
do not apply.

## Task 8: Configure a Default Retention Label

Create a dedicated SharePoint document library:

Nexora HR Records

Navigate to:

Library settings >
Apply label to items in this list or library

Configure:

| Setting | Value |
|---|---|
| Default Retention Label | Nexora Employee Records |
| Apply to Existing Items | Enabled, if available |

Upload a new document:

Payroll_Record.docx

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance
Monthly Salary: USD 8,500

Verify that the default retention label
is automatically applied.

This demonstrates location-based default
retention labelling without requiring
an auto-apply retention label policy.

## Task 9: Apply a Retention Label in OneDrive

Navigate to the test user's OneDrive.

Upload a copy of Employee_Record.docx.

Open the document's Details pane.

Select the retention label:

Nexora Employee Records

Verify that the label has been applied.

## Task 10: Apply a Retention Label in Outlook

Send an email to the designated test mailbox.

Subject:

Nexora Global - Employee Payroll Record

Body:

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security
Monthly Salary: USD 7,500

Open Outlook on the web.

Select the email.

Select Assign policy from the available
message actions.

Under Retention policy, select:

Nexora Employee Records

Verify the applied retention policy
on the email.

## Task 11: Verify the Configuration Using PowerShell

Connect to Security & Compliance PowerShell:

```powershell
Connect-IPPSSession
```

Retrieve the retention label:

```powershell
Get-ComplianceTag `
    -Identity "Nexora Employee Records" |
    Format-List
```

Retrieve the publishing policy:

```powershell
Get-RetentionCompliancePolicy `
    -Identity "Nexora Global - Retention Label Policy" `
    -DistributionDetail |
    Format-List
```

Retrieve the associated publishing rule:

```powershell
Get-RetentionComplianceRule `
    -Policy "Nexora Global - Retention Label Policy" |
    Format-List
```

## Task 12: Clean Up

- Remove the default library retention label.
- Remove retention labels from test items where permitted.
- Disable or remove the label publishing policy.
- Delete synthetic testing documents where permitted.
- Retain the retention label for subsequent labs.

Removing a publishing policy does not automatically
remove retention labels already applied to content.

## Important Notes

- Retention labels apply at the individual item level.
- Publishing policies make retention labels available
  for manual application.
- Publishing a label does not automatically apply it.
- A document can have one retention label and one
  sensitivity label simultaneously.
- Retention labels persist when content is moved
  between supported Microsoft 365 locations.
- Default retention labels can be configured for
  SharePoint libraries, folders and document sets.
- Auto-apply retention label policies can apply
  labels based on supported content conditions.
- Retention label publishing can take up to seven days.
- Retention labels do not necessarily prevent deletion.

## References

https://learn.microsoft.com/en-us/purview/create-apply-retention-labels

https://learn.microsoft.com/en-us/purview/retention

https://learn.microsoft.com/en-us/purview/retention-settings
