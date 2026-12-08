
# Lab: Create and Configure a Retention Policy

## Business Scenario

Nexora Global requires employee emails, HR documents
and business records to be retained for seven years.

Employees should be able to continue modifying and
deleting content during their normal business activities.

However, the organization must preserve copies of
the relevant content for compliance purposes.

After seven years, eligible content should be
automatically deleted.

## Prerequisites

- Microsoft Purview Data Lifecycle Management licensing.
- Appropriate compliance administrator permissions.
- Exchange Online test mailbox.
- SharePoint test site.
- OneDrive for Business test account.

## Task 1: Create a Retention Policy

Navigate to:

Microsoft Purview > Solutions >
Data Lifecycle Management > Policies >
Retention policies

Select New retention policy.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora Global - Corporate Data Retention |
| Description | Retain corporate emails and documents for seven years to meet organizational compliance requirements |
| Administrative Units | Full directory |
| Policy Scope | Static |

## Task 2: Configure Policy Locations

Configure the following locations:

| Location | Status |
|---|---|
| Exchange mailboxes | Enabled |
| SharePoint sites | Enabled |
| OneDrive accounts | Enabled |
| Microsoft 365 Group mailboxes and sites | Disabled |
| Exchange public folders | Disabled |
| Other locations | Disabled |

Configure specific inclusions:

### Exchange Online

Include the designated test mailbox.

### SharePoint Online

Include a dedicated Nexora Global test site.

If the site is connected to a Microsoft 365 group,
use the Microsoft 365 Group mailboxes and sites
location for that site instead.

### OneDrive

Include the designated test user's OneDrive account.

Do not apply the policy to all organizational
mailboxes and sites.

## Task 3: Configure Retention Settings

Under Decide if you want to retain content,
delete it, or both, configure:

| Setting | Value |
|---|---|
| Retention Action | Retain items for a specific period |
| Retention Period | 7 years |
| Start Retention Period | When items were created |
| At End of Retention Period | Delete items automatically |

Review the configuration and submit the policy.

Do not enable Preservation Lock for this lab.

## Task 4: Verify Policy Deployment

Navigate to:

Data Lifecycle Management > Policies >
Retention policies

Select:

Nexora Global - Corporate Data Retention

Review the policy distribution status.

Wait until the policy has been successfully deployed.

Retention policies can take up to seven days
to become effective.

## Task 5: Prepare Testing Documents

Create the following document:

Nexora_Employee_Record.docx

Contents:

NEXORA GLOBAL - EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
Annual Salary: USD 86,400

Create another document:

Nexora_Company_Announcement.docx

Contents:

NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will take
place next Friday.

All employees are invited to participate.

Upload both documents to the SharePoint test site.

Upload copies to the test user's OneDrive.

Note that retention policies apply at the container
level and do not require sensitive information
types or sensitivity labels.

## Task 6: Test SharePoint Retention

Once the retention policy is effective:

1. Open the SharePoint document library.
2. Modify Nexora_Employee_Record.docx.
3. Change the annual salary to USD 90,000.
4. Save the document.
5. Delete the document.
6. Remove the synthetic document from the recycle bin.

Expected behavior:

- The user can modify the document.
- The user can delete the document.
- The original content is preserved for compliance.
- Retained copies are stored in the Preservation
  Hold Library.

## Task 7: Explore the Preservation Hold Library

Sign in as a site collection administrator.

Navigate to:

SharePoint site > Settings > Site contents

Locate the Preservation Hold Library, if visible.

Alternatively, navigate to:

https://<tenant>.sharepoint.com/sites/<site>/PreservationHoldLibrary

Review the retained file information, if available.

The library is automatically created when SharePoint
needs to preserve content.

Do not manually modify, move or delete files
inside the Preservation Hold Library.

For supported content investigation and retrieval,
use Microsoft Purview eDiscovery.

## Task 8: Test OneDrive Retention

Open the test user's OneDrive.

Modify and delete the synthetic employee record.

Expected behavior:

- The document disappears from the user's normal
  OneDrive view.
- The retained content remains preserved for
  compliance purposes.

OneDrive also uses a Preservation Hold Library
to store retained content.

## Task 9: Test Exchange Online Retention

Send an email to the designated test mailbox.

Subject:

Nexora Global - Employee Payroll Record

Body:

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance
Monthly Salary: USD 8,500

After confirming receipt:

1. Delete the email.
2. Remove the email from Deleted Items.
3. Purge the synthetic email from recoverable
   items if the option is available.

Expected behavior:

Exchange preserves the content required by
the retention policy in Recoverable Items.

The email can disappear from the user's normal
mailbox view while remaining available for
compliance investigations.

## Task 10: Verify Retention Using PowerShell

Install the Exchange Online PowerShell module
if not already installed:

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

Connect to Security & Compliance PowerShell:

```powershell
Connect-IPPSSession
```

Retrieve the retention policy:

```powershell
Get-RetentionCompliancePolicy `
    -Identity "Nexora Global - Corporate Data Retention" `
    -DistributionDetail | Format-List
```

Retrieve the associated retention rule:

```powershell
Get-RetentionComplianceRule `
    -Policy "Nexora Global - Corporate Data Retention" |
    Format-List
```

Review:

- Policy name.
- Enabled status.
- Distribution status.
- Exchange locations.
- SharePoint locations.
- OneDrive locations.
- Retention duration.
- Retention action.

## Task 11: Verify Policy Scope Using Policy Lookup

Navigate to:

Data Lifecycle Management > Policy lookup

Search using:

- Test user's email address.
- SharePoint site URL.
- OneDrive site URL.

Verify that the Nexora Global retention policy
applies to the selected locations.

## Task 12: Explore Retention Configuration Options

Edit the retention policy and explore the following
configuration options without saving the changes:

| Configuration | Behavior |
|---|---|
| Retain items forever | Preserve content indefinitely |
| Retain for a specific period, then do nothing | Preserve content for the specified period without automatic deletion |
| Retain for a specific period, then delete | Preserve content and automatically delete eligible content after expiration |
| Only delete items when they reach a certain age | Automatically delete aging content without imposing a retention requirement |

## Task 13: Explore Static vs Adaptive Scopes

Review the available policy scope types.

### Static Scope

Administrators explicitly select users, sites
or groups to include or exclude.

### Adaptive Scope

Membership is dynamically determined using
configured attributes and query conditions.

Example:

Department equals Human Resources

New users matching the adaptive scope criteria
can automatically become subject to the policy.

Adaptive scopes must be created before they
can be selected in a retention policy.

## Task 14: Explore Preservation Lock

Explain that Preservation Lock prevents
administrators from disabling, deleting or
making a retention policy less restrictive.

Do not enable Preservation Lock in the lab.

Once locked, the policy cannot be unlocked.

## Task 15: Clean Up

- Disable or remove the lab-specific retention policy.
- Delete synthetic testing documents where permitted.
- Retain the existing sensitivity labels and DLP policies.
- Do not manually delete Preservation Hold Library content.

Removal of retention settings and subsequent cleanup
may not occur immediately.

## Important Notes

- Retention policies apply at the container level.
- Retention labels apply at the individual item level.
- Retention does not necessarily prevent user deletion.
- Deleted content can be preserved for compliance.
- Retention takes precedence over deletion under
  the standard principles of retention.
- The longest applicable retention period wins.
- Retention periods can begin from creation or,
  for supported file locations, last modification.
- Retention policy deployment can take up to seven days.
- Automatic deletion is asynchronous.
- Preservation Lock is irreversible.

## References

https://learn.microsoft.com/en-us/purview/create-retention-policies

https://learn.microsoft.com/en-us/purview/retention

https://learn.microsoft.com/en-us/purview/retention-policies-sharepoint

https://learn.microsoft.com/en-us/purview/retention-settings
