
# Lab: Configure DLP for Non-Microsoft Cloud Applications

## Business Scenario

Nexora Global uses Google Workspace and Box to store
and collaborate on business documents.

The Information Security team wants to prevent confidential
employee records from being shared with external users
through these cloud applications.

## Prerequisites

- Microsoft Purview DLP licensing.
- Microsoft Defender for Cloud Apps licensing.
- Google Workspace or Box organizational account.
- Custom SIT: Nexora Global Employee ID.

## Task 1: Connect the Cloud Applications

Navigate to:

Microsoft Defender > Settings > Cloud Apps >
Connected apps > App connectors

Select Connect an app.

Connect either or both of the following applications:

- Google Workspace
- Box

Complete the application-specific authorization process
using an administrator account.

Verify that the connection status is Connected.

## Task 2: Create a DLP Policy

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Policies > Create policy

Configure:

| Setting | Value |
|---|---|
| Information to protect | Enterprise applications & devices |
| Category | Custom |
| Template | Custom policy |
| Policy Name | Nexora Global - Cloud App Data Protection |
| Admin Units | Full directory |
| Description | Prevent unauthorized external sharing of sensitive employee records through third-party cloud applications |

## Task 3: Configure Policy Locations

Enable the following locations:

| Location | Status |
|---|---|
| Google Workspace | Enabled |
| Box | Enabled |
| Dropbox | Disabled |
| Exchange Online | Disabled |
| SharePoint Online | Disabled |
| OneDrive | Disabled |
| Devices | Disabled |

Only enable applications that have been connected.

Select Edit > Specific instances > Include instances.

Select the connected test application instances.

## Task 4: Configure Advanced DLP Rules

Select Create or customize advanced DLP rules.

Create a new rule:

| Setting | Value |
|---|---|
| Rule Name | Protect Employee Records in Cloud Apps |
| Description | Detect externally shared files containing confidential employee information |

### Conditions

Configure the following conditions using AND logic:

Condition 1: Content contains

| Setting | Value |
|---|---|
| Sensitive Information Type | Nexora Global Employee ID |
| Confidence | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

Condition 2: File access level

| Setting | Value |
|---|---|
| Access Level | External |

If available, restrict the rule to a dedicated test folder.

### Actions

Select the application-specific sharing restriction
actions available in the rule editor.

Configure removal of external collaborators where supported.

The objective is to remove unauthorized external access
without deleting the original document.

### Incident Reports

| Setting | Value |
|---|---|
| Severity | High |
| Send alerts to administrators | Enabled |
| Alert Frequency | Every matching activity, if available |

Save the rule.

## Task 5: Deploy the DLP Policy

Select:

Turn the policy on immediately

Review the configuration and submit the policy.

Simulation mode is not supported for dedicated
non-Microsoft connected app locations.

## Task 6: Prepare Testing Documents

Create the following Word documents.

### Document 1: Employee_Record.docx

NEXORA GLOBAL - CONFIDENTIAL EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Annual Salary: USD 86,400

### Document 2: Payroll_Record.docx

NEXORA GLOBAL - PAYROLL RECORD

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance
Monthly Salary: USD 8,500

### Document 3: Company_Announcement.docx

NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will take
place next Friday.

All employees are invited to participate.

## Task 7: Test the DLP Policy

Create a folder named Nexora-DLP-Lab in Google Drive
or Box.

Upload the three testing documents.

Perform the following activities:

1. Share Employee_Record.docx with an external account.
2. Share Payroll_Record.docx with an internal account.
3. Share Company_Announcement.docx with an external account.

Allow time for policy evaluation.

### Expected Results

| Activity | DLP Match | Expected Action |
|---|---|---|
| Employee record shared externally | Yes | External access removed, if supported |
| Payroll record shared internally | No | No action |
| Company announcement shared externally | No | No action |

Verify the sharing permissions directly in the
respective cloud application.

## Task 8: Investigate DLP Activities

Navigate to:

Microsoft Purview > Data Loss Prevention > Alerts

Review any generated alerts.

Navigate to:

Microsoft Purview > Data Loss Prevention >
Activity explorer

Filter by the lab policy and connected application.

Review available details:

- DLP policy and rule.
- Cloud application.
- Matched sensitive information.
- Affected document.
- File owner.
- Enforcement action.

## Task 9: Clean Up

- Disable the lab-specific DLP policy.
- Remove external sharing permissions.
- Delete the testing documents.
- Retain the cloud application connectors for future labs.

## Important Notes

- Cloud applications must be connected through MDCA.
- DLP enforcement is API-based and asynchronous.
- Available actions and conditions vary by application.
- Simulation mode is not supported.
- Policy tips and user overrides are not supported.
- Non-Microsoft application locations cannot be combined
  with traditional Microsoft 365 locations.
- Dedicated non-Microsoft application locations are
  currently in preview.

## References

https://learn.microsoft.com/en-us/purview/dlp-non-microsoft-connected-applications
