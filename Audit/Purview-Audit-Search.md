
# Lab: Run Audit Searches in Microsoft Purview

## Business Scenario

The Nexora Global security team wants to investigate
activities involving confidential employee records.

The security administrator must determine:

- Who accessed confidential documents?
- Who downloaded or modified documents?
- Were documents shared externally?
- Who deleted organizational content?
- Who created or modified compliance policies?

Microsoft Purview Audit provides a centralized
audit log for investigating these activities.

## Prerequisites

- Microsoft Purview Audit Standard or Premium.
- Audit Reader or Audit Manager role group membership.
- Unified audit logging enabled.
- SharePoint Online and OneDrive for Business.
- Existing Nexora Global HR SharePoint site.
- Exchange Online PowerShell module.

## Task 1: Verify Audit Logging

Navigate to:

Microsoft Purview > Solutions > Audit

If auditing is not enabled, select the option
to start recording user and administrator activity.

Alternatively, connect to Exchange Online PowerShell:

```powershell
Connect-ExchangeOnline
```

Verify the audit ingestion configuration:

```powershell
Get-AdminAuditLogConfig |
    Format-List UnifiedAuditLogIngestionEnabled
```

Expected output:

UnifiedAuditLogIngestionEnabled : True

If auditing is disabled, an authorized
administrator can enable it using:

```powershell
Set-AdminAuditLogConfig `
    -UnifiedAuditLogIngestionEnabled $true
```

Do not disable auditing during the lab.

## Task 2: Generate Sample Audit Activities

Create a Word document:

Nexora_Audit_Employee_Record.docx

Document contents:

NEXORA GLOBAL - CONFIDENTIAL

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
Annual Salary: USD 86,400

Navigate to the Nexora Global HR SharePoint site.

Perform the following activities:

1. Upload the document.
2. Open the document.
3. Modify the annual salary to USD 90,000.
4. Save the document.
5. Download the document.
6. Share the document with an authorized internal user.
7. Rename the document to Nexora_Audit_Payroll.docx.
8. Delete the document.
9. Restore the document from the recycle bin.

Repeat selected activities in OneDrive for Business.

Record the approximate time of each activity.

Allow time for audit events to become searchable.

## Task 3: Run a User-Based Audit Search

Navigate to:

Microsoft Purview > Solutions > Audit > Search

Configure:

| Setting | Value |
|---|---|
| Date and Time Range | Last 24 hours |
| Search Name | Nexora - Employee Activity Investigation |
| Users | prabhjot@getwings.co |
| Activities | Leave blank |
| Record Types | Leave blank |
| Workloads | Leave blank |
| Administrative Units | Leave blank |

Select Search.

Monitor the search job status:

- Queued
- In progress
- Completed

Once completed, select the search job
to review the results.

This search provides a broad view of audited
activities performed by the selected user.

## Task 4: Investigate SharePoint File Activities

Create another audit search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - SharePoint File Investigation |
| Date and Time Range | Last 24 hours |
| Users | prabhjot@getwings.co |
| Workloads | SharePoint |
| File, Folder or Site | Nexora_Audit |

Under Activities - friendly names, select:

- Uploaded file
- Accessed file
- Modified file
- Downloaded file
- Renamed file
- Deleted file
- Restored file

Alternatively, use Activities - operations names:

FileUploaded,FileAccessed,FileModified,FileDownloaded,FileRenamed,FileDeleted,FileRecycled,FileRestored

Use either friendly names or operation names
for this demonstration.

Select Search.

## Task 5: Review Individual Audit Records

Open the completed SharePoint audit search.

Select an individual FileDownloaded event.

Review the available information:

| Property | Description |
|---|---|
| Date | Time of the activity in UTC |
| User | Identity performing the activity |
| Activity | Audited operation |
| IP Address | Associated client IP address |
| Record Type | Category of audit record |
| Object ID | Resource associated with the activity |
| Workload | Microsoft 365 service |
| Site URL | Associated SharePoint site |
| Source File Name | Name of the affected document |
| User Agent | Client application or browser, if recorded |

Inspect the detailed audit record.

Repeat for FileModified and FileDeleted
or FileRecycled events.

Available properties vary by operation.

## Task 6: Investigate File Sharing Activities

Create another audit search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - File Sharing Investigation |
| Date and Time Range | Last 24 hours |
| Users | prabhjot@getwings.co |
| Workloads | SharePoint, OneDrive |

Under Activities - operations names, enter:

SharingSet,SharingInvitationCreated,SharingInvitationAccepted,SecureLinkCreated,AddedToSecureLink,AnonymousLinkCreated

Select Search.

Review available records to determine:

- Who initiated the sharing activity?
- Which document was shared?
- When was the sharing activity performed?
- Who was the intended recipient, if recorded?
- What type of sharing link was created?

Optional:

Attempt external sharing with an external account
controlled by the instructor, if existing security
policies permit it.

Do not weaken existing DLP or external sharing
restrictions to generate audit events.

## Task 7: Investigate OneDrive Activities

Create another search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - OneDrive Activity Investigation |
| Date and Time Range | Last 24 hours |
| Users | prabhjot@getwings.co |
| Workloads | OneDrive |

Activities - operations names:

FileUploaded,FileAccessed,FileDownloaded,FileModified,FileRecycled,FileDeleted

Run the search.

Compare the results with the SharePoint search.

OneDrive and SharePoint use many of the same
file operation names.

## Task 8: Investigate Exchange Online Activities

Sign in to the designated test mailbox.

Perform the following activities:

1. Send an email to an internal test user.
2. Create a temporary inbox rule.
3. Modify the inbox rule.
4. Delete the inbox rule.
5. Delete a synthetic test email.

Create another audit search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - Exchange Mailbox Investigation |
| Date and Time Range | Last 24 hours |
| Users | prabhjot@getwings.co |
| Workloads | Exchange |

Activities - operations names:

New-InboxRule,Set-InboxRule,Remove-InboxRule,UpdateInboxRules,MoveToDeletedItems,SoftDelete,HardDelete

Run the search.

Review available mailbox activities.

Note:

The exact recorded operation can depend on
the client used, mailbox auditing configuration
and licensing.

## Task 9: Investigate Purview Administrative Activities

Create another audit search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - Compliance Administration |
| Date and Time Range | Last 7 days |
| Users | Administrator account |
| Workloads | Security & Compliance Center, if available |

Under Activities - operations names, enter:

New-DlpCompliancePolicy, Set-DlpCompliancePolicy, New-DlpComplianceRule, Set-DlpComplianceRule, New-Label, Set-Label, New-ComplianceTag, New-RetentionCompliancePolicy

Run the search.

Review available events from previous labs.

Determine:

- Which administrator performed the operation?
- Which compliance policy was affected?
- When was the operation performed?
- Which parameters were recorded?

If the workload filter excludes expected events,
remove it and rerun the search.

## Task 10: Audit the Audit Search Activities

Microsoft Purview also records supported
administrative activities performed within Audit.

Create another search.

Configure:

| Setting | Value |
|---|---|
| Search Name | Nexora - Audit Administration Review |
| Date and Time Range | Last 24 hours |
| Users | Administrator account |

Activities - operations names:

AuditSearchCreated,AuditSearchCompleted,AuditSearchExportJobCreated,AuditSearchExportJobCompleted,AuditSearchDeleted

Run the search.

Review available records associated with
the audit searches performed during this lab.

This demonstrates administrative accountability.

## Task 11: Export Audit Search Results

Open the completed SharePoint investigation.

Select Export.

Download the CSV file.

Suggested filename:

Nexora_SharePoint_Audit_Results.csv

Open the file in Microsoft Excel.

Review the available columns, including:

- CreationDate
- UserIds
- Operations
- RecordType
- AuditData

The AuditData column contains detailed
audit information in JSON format.

## Task 12: Analyze Audit Records Using Power Query

Open Microsoft Excel.

Navigate to:

Data > Get Data > From File > From Text/CSV

Select the exported audit CSV file.

Select Transform Data.

In Power Query:

1. Select the AuditData column.
2. Navigate to Transform > Parse > JSON.
3. Expand the resulting record column.
4. Select relevant properties:

   - Operation
   - UserId
   - ClientIP
   - ObjectId
   - Workload
   - SiteUrl
   - SourceFileName

5. Select Close & Load.

Use Excel filters to identify:

- File downloads.
- File deletion activities.
- Sharing activities.
- Activities performed by specific users.

## Task 13: Run Audit Searches Using PowerShell

Connect to Exchange Online:

```powershell
Connect-ExchangeOnline
```

Define the search parameters:

```powershell
$startDate = (Get-Date).ToUniversalTime().AddDays(-1)
$endDate = (Get-Date).ToUniversalTime()
$user = "prabhjot@getwings.co"
```

Retrieve user audit activities:

```powershell
$results = Search-UnifiedAuditLog `
    -StartDate $startDate `
    -EndDate $endDate `
    -UserIds $user `
    -ResultSize 5000
```

Display the results:

```powershell
$results |
    Select-Object CreationDate, UserIds, Operations |
    Format-Table
```

Search specifically for SharePoint file activities:

```powershell
$fileEvents = Search-UnifiedAuditLog `
    -StartDate $startDate `
    -EndDate $endDate `
    -UserIds $user `
    -Operations FileUploaded,FileDownloaded,FileModified,FileDeleted,FileRecycled `
    -ResultSize 5000
```

Parse the AuditData JSON:

```powershell
$fileEvents |
    ForEach-Object {
        $_.AuditData | ConvertFrom-Json
    } |
    Select-Object CreationTime, UserId, Operation,
        ClientIP, ObjectId, SiteUrl, SourceFileName |
    Format-Table
```

Export the results:

```powershell
$fileEvents |
    Export-Csv `
    -Path ".\Nexora_Audit_Results.csv" `
    -NoTypeInformation
```

Note:

These commands are intended for small lab searches.
Large investigations require pagination and
appropriate result-handling logic.

## Task 14: Explore Audit Retention Policies

Navigate to:

Microsoft Purview > Solutions > Audit >
Audit retention policies

Review available audit retention policies.

Explore:

- Policy name.
- Users.
- Record types.
- Activities.
- Retention duration.
- Policy priority.

Custom audit retention policies require
appropriate Audit Premium licensing.

Do not modify existing retention policies
during this lab.

## Task 15: Clean Up

- Remove temporary inbox rules.
- Remove unnecessary sharing permissions.
- Delete synthetic documents where permitted.
- Securely store or delete exported audit CSV files.
- Delete unnecessary audit search jobs.

Deleting an audit search job does not delete
the underlying unified audit log records.

## Important Notes

- Audit records user and administrative activities.
- Audit does not directly block risky activities.
- Audit searches use UTC timestamps.
- A single portal search supports a maximum
  date range of 180 days.
- Audit records are not immediately available.
- Available activities depend on workload,
  licensing and audit configuration.
- AuditData contains detailed JSON information.
- Audit searches can continue after the
  browser window is closed.
- Search-UnifiedAuditLog runs through
  Exchange Online PowerShell.
- Audit retention is different from document
  and email retention.

## References

https://learn.microsoft.com/en-us/purview/audit-search

https://learn.microsoft.com/en-us/purview/audit-log-activities

https://learn.microsoft.com/en-us/purview/audit-log-export-records

https://learn.microsoft.com/en-us/purview/audit-log-detailed-properties

https://learn.microsoft.com/en-us/purview/audit-log-retention-policies
