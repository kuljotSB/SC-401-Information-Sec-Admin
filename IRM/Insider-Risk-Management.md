
# Lab: Configure Insider Risk Management in Microsoft Purview

## Business Scenario

Nexora Global wants to identify employees performing
potentially risky activities involving sensitive
organizational information.

The security team wants to detect:

- External sharing of sensitive documents.
- Unusual downloads from SharePoint and OneDrive.
- Emails containing sensitive information sent externally.
- Transfers of sensitive files to personal cloud storage.
- Potential data exfiltration through endpoint devices.

The organization wants to correlate these activities
and investigate potentially risky user behavior.

## Prerequisites

- Microsoft Purview Insider Risk Management licensing.
- Microsoft Purview Audit enabled.
- Insider Risk Management role group permissions.
- Dedicated test user account.
- SharePoint Online and Exchange Online.
- Existing Nexora Global Employee ID custom SIT.
- Existing Nexora Confidential sensitivity label.
- Existing Nexora Global - Employee Data Protection
  DLP policy.

## Task 1: Configure Insider Risk Management Permissions

Navigate to:

Microsoft Purview > Settings >
Roles and scopes > Role groups

Review the following role groups:

| Role Group | Purpose |
|---|---|
| Insider Risk Management | Full solution access |
| Insider Risk Management Admins | Configure policies and settings |
| Insider Risk Management Analysts | Review and triage alerts |
| Insider Risk Management Investigators | Investigate cases and associated content |
| Insider Risk Management Auditors | Review administrative audit activities |
| Insider Risk Management Approvers | Approve supported investigation requests |

For the lab, assign the administrator account to
the Insider Risk Management role group.

Allow time for permissions to propagate.

## Task 2: Configure Privacy Settings

Navigate to:

Microsoft Purview > Settings >
Insider Risk Management > Privacy

Configure:

| Setting | Value |
|---|---|
| Anonymize user identities | Enabled |

This protects employee identities during the
initial investigation process.

Only authorized personnel should be permitted
to investigate potentially risky activities.

## Task 3: Configure Policy Indicators

Navigate to:

Settings > Insider Risk Management >
Policy indicators > Built-in indicators

Enable relevant indicators from the following
categories.

### Microsoft 365 Indicators

- Downloading content from SharePoint.
- Downloading content from OneDrive.
- Sharing files externally.
- Sending emails with attachments externally.
- Deleting SharePoint or OneDrive content.

### Device Indicators

If an onboarded endpoint is available, enable:

- Copying files to removable storage.
- Copying files to network shares.
- Printing files.
- Uploading files to cloud services.
- Copying sensitive information to clipboard,
  where supported.

### Data Loss Prevention Indicators

Select Add DLP policies.

Add:

Nexora Global - Employee Data Protection

Enable the indicator for alerts generated
by selected DLP policies.

Save the settings.

## Task 4: Configure Insider Risk Analytics

Navigate to:

Settings > Insider Risk Management > Analytics

Enable Insider Risk Analytics.

Navigate to:

Insider Risk Management > Reports > Analytics

Explore the available insights:

- Potential data leaks.
- Potential data theft.
- Data exfiltration activities.

Analytics provides aggregated risk insights
without requiring an existing IRM policy.

Analytics results may not be immediately available.

## Task 5: Verify the Existing DLP Policy

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Policies

Open:

Nexora Global - Employee Data Protection

Verify the existing rule:

Block External Sharing of Employee Records

Configure or verify:

| Setting | Value |
|---|---|
| Sensitive Information Type | Nexora Global Employee ID |
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Sharing Condition | Outside the organization |
| Alert Severity | High |
| Alert Frequency | Every matching activity |

Ensure the DLP policy includes the designated
test user and Exchange Online workload.

Verify that the DLP policy is enabled.

## Task 6: Create an Insider Risk Management Policy

Navigate to:

Microsoft Purview > Solutions >
Insider Risk Management > Policies

Select Create policy > Custom policy.

Configure:

| Setting | Value |
|---|---|
| Policy Template | Data leaks |
| Policy Name | Nexora Global - Insider Data Leak Detection |
| Description | Detect potentially risky activities involving sensitive employee and organizational information. |
| Administrative Units | Full directory |
| Users and Groups | Designated test users only |

Do not include all organizational users
for this demonstration.

## Task 7: Configure Priority Content

Configure the following priority content:

| Content Type | Value |
|---|---|
| Sensitive Information Type | Nexora Global Employee ID |
| Sensitivity Label | Nexora Confidential |
| SharePoint Site | Nexora Global HR |

Under scoring, select:

Get alerts for all activity.

Activities involving prioritized content can
receive increased risk scores.

## Task 8: Configure Triggering Events

Under Triggers for this policy, select:

User matches a data loss prevention (DLP) policy.

Select:

Nexora Global - Employee Data Protection

A qualifying high-severity DLP alert brings
the associated in-scope user into active
risk evaluation.

## Task 9: Configure Policy Indicators

Select the relevant indicators enabled earlier.

Include:

- SharePoint file downloads.
- OneDrive file downloads.
- External file sharing.
- External emails with attachments.
- Selected DLP policy alerts.
- Endpoint exfiltration activities, if available.

These indicators contribute to the user's
risk evaluation after a triggering event.

## Task 10: Configure Sequence Detection

Enable available sequences involving:

- Collection followed by exfiltration.
- Collection followed by exfiltration and deletion.

Example:

1. User downloads confidential SharePoint documents.
2. User sends the documents to an external recipient.
3. User deletes the source documents.

Sequence detection helps identify related
activities instead of evaluating each event
in isolation.

## Task 11: Configure Risk Thresholds

For the initial lab, select:

Use default thresholds (Recommended).

For demonstration purposes, explore custom
thresholds for supported indicators.

Where available, configure a low threshold
for external sharing or external email activity
to make testing easier.

Avoid applying low thresholds in production
without evaluating false positives.

Review and create the policy.

## Task 12: Prepare Testing Documents

Create the following synthetic documents.

### Nexora_Employee_Payroll.docx

NEXORA GLOBAL - CONFIDENTIAL

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Annual Salary: USD 86,400

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance
Annual Salary: USD 102,000

### Nexora_Security_Personnel.docx

NEXORA GLOBAL - CONFIDENTIAL

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security
Designation: Security Analyst

Employee Name: Michael Chen
Employee ID: NXG-EMP-10455
Department: Research
Designation: Research Engineer

Apply the Nexora Confidential sensitivity label.

Upload the documents to the Nexora Global HR
SharePoint site.

## Task 13: Generate a Triggering Event

Sign in using the designated test user.

Compose an email in Outlook.

Recipient:

An external email account controlled by the instructor.

Subject:

Nexora Global Employee Payroll Information

Body:

Please find the requested employee payroll
information attached.

Employee ID: NXG-EMP-10452

Attach:

Nexora_Employee_Payroll.docx

Attempt to send the email.

Expected behavior:

- The DLP policy detects the sensitive information.
- The configured DLP enforcement action is applied.
- A high-severity DLP alert is generated if the
  activity meets the configured rule conditions.
- The qualifying alert becomes a triggering event
  for Insider Risk Management.

Verify the alert in the DLP Alerts dashboard.

## Task 14: Generate Additional Risk Activities

Using the same test user, perform the following
activities with synthetic documents.

### Activity 1: SharePoint Downloads

Download the employee payroll and security
personnel documents from SharePoint.

### Activity 2: External Sharing

Attempt to share a sensitive document with
the controlled external account.

### Activity 3: External Email

Attempt to send another email containing
employee records to the external account.

### Activity 4: Endpoint Exfiltration (Optional)

Using the onboarded Windows endpoint:

- Attempt to upload a sensitive document to Google Drive.
- Attempt to print a sensitive document.
- Attempt to copy a sensitive document to a USB device,
  if available.

These activities provide additional signals
where the relevant indicators and integrations
are configured.

Do not disable existing security controls
to perform these activities.

## Task 15: Review Insider Risk Alerts

Navigate to:

Microsoft Purview > Solutions >
Insider Risk Management > Alerts

Filter by policy:

Nexora Global - Insider Data Leak Detection

Review available alerts.

Inspect:

- Alert severity.
- Triggering event.
- User risk factors.
- Policy matches.
- Priority content.
- Associated activities.
- Activity timestamps.

User identities should remain anonymized
according to the privacy configuration.

## Task 16: Investigate User Activity

Select an available alert.

Explore:

- Alert overview.
- User activity.
- Activity explorer.
- User activity timeline.
- Risk factors.
- Sequence detections, if available.

Correlate the DLP event with other
activities performed by the test user.

A risk alert indicates potentially risky behavior.
It does not establish malicious intent.

## Task 17: Create an Insider Risk Case

Select an alert requiring investigation.

Confirm the alert and create a case.

Configure:

| Setting | Value |
|---|---|
| Case Name | Nexora - Employee Data Leak Investigation |
| Description | Investigate simulated external transfer of sensitive employee records. |

Navigate to:

Insider Risk Management > Cases

Open the newly created case.

Review:

- Case overview.
- Associated alerts.
- User activity.
- Activity timeline.
- Content explorer, where available.
- Case notes.

## Task 18: Resolve the Case

Add an investigation note:

The detected activities were performed as part
of an authorized Nexora Global security testing
exercise using synthetic employee records.

No actual employee information was exposed.

Resolve the case using the appropriate
resolution classification.

## Task 19: Clean Up

- Resolve or dismiss synthetic test alerts.
- Disable the lab-specific IRM policy if no longer needed.
- Remove synthetic test documents where permitted.
- Retain existing DLP policies and sensitivity labels.
- Retain privacy protections.
- Do not delete actual organizational audit evidence.

## Important Notes

- IRM evaluates potentially risky user behavior.
- DLP protects sensitive information.
- Triggering events activate user risk evaluation.
- Policy indicators contribute to risk scoring.
- Priority content increases the significance
  of activities involving sensitive information.
- A high-severity DLP alert does not automatically
  mean a high-severity IRM alert.
- Endpoint-only DLP alerts cannot be used as the
  DLP alert trigger for this policy.
- IRM alerts are not necessarily generated immediately.
- IRM does not directly block user activities.
- Adaptive Protection can use insider risk levels
  to dynamically enforce supported security controls.

## References

https://learn.microsoft.com/en-us/purview/insider-risk-management

https://learn.microsoft.com/en-us/purview/insider-risk-management-configure

https://learn.microsoft.com/en-us/purview/insider-risk-management-policy-templates

https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-policy-indicators

https://learn.microsoft.com/en-us/purview/insider-risk-management-policies
