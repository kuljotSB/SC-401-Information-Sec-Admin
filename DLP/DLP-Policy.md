
# Lab: Create and Configure a Microsoft Purview DLP Policy

## Business Scenario

Nexora Global stores confidential employee information across Exchange Online, SharePoint Online and OneDrive.

The Information Security team wants to prevent employees from sharing sensitive employee records with unauthorized external recipients while allowing legitimate internal collaboration.

## Lab Objectives

- Create a custom DLP policy.
- Configure content-based detection using a custom SIT.
- Configure DLP rules and protective actions.
- Configure policy tips and user notifications.
- Configure user overrides and business justification.
- Test policies in simulation mode.
- Enforce and monitor DLP policies.

## Task 1: Prepare Testing Data

Create an unlabelled Word document named:

`Nexora_Employee_Record.docx`

Add the following content:

```text
NEXORA GLOBAL - EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
Annual Salary: USD 86,400
```

Create another document named:

`Nexora_Company_Announcement.docx`

```text
NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will be held
next Friday at the corporate headquarters.

All employees are invited to participate.
```

The second document acts as a negative test case.

## Task 2: Create a DLP Policy

Navigate to:

Microsoft Purview > Solutions > Data Loss Prevention > Policies

Select Create policy.

| Setting | Value |
|---|---|
| Category | Custom |
| Template | Custom policy |
| Policy Name | Nexora Global - Employee Data Protection |
| Description | Prevent unauthorized external sharing of confidential employee records |
| Administrative Units | Full directory |

## Task 3: Configure Policy Locations

| Location | Status |
|---|---|
| Exchange email | Enabled |
| SharePoint sites | Enabled |
| OneDrive accounts | Enabled |
| Teams chat and channel messages | Disabled |
| Devices | Disabled |
| Other locations | Disabled |

Scope the policy to the relevant lab resources:

- Exchange: Selected lab users.
- SharePoint: Nexora Global HR site.
- OneDrive: Selected lab users.

## Task 4: Configure an Advanced DLP Rule

Select Create or customize advanced DLP rules.

Create a new rule.

| Setting | Value |
|---|---|
| Rule Name | Block External Sharing of Employee Records |
| Description | Prevent external disclosure of employee identifiers |

### Condition 1: Content Contains

Select Sensitive information types.

| Setting | Value |
|---|---|
| SIT | Nexora Global Employee ID |
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

### Condition 2: External Sharing

Add the following condition:

Content is shared from Microsoft 365

Select:

With people outside my organization

Configure the conditions using AND logic.

### Rule Logic

```text
IF
    Content contains Nexora Global Employee ID
    AND
    Content is shared outside the organization
THEN
    Restrict external access
    Notify the user
    Generate an alert
```

## Task 5: Configure Protective Actions

Select:

Restrict access or encrypt the content in Microsoft 365 locations

Configure:

| Setting | Value |
|---|---|
| Action | Block users from accessing shared content |
| Blocking Scope | Block only people outside your organization |

This allows authorized internal users to continue accessing the content while restricting external disclosure.

## Task 6: Configure User Notifications

Enable user notifications.

| Setting | Value |
|---|---|
| User Notifications | On |
| Policy Tips | Enabled |
| Email Notifications | Enabled, where supported |

Configure a custom policy tip:

```text
This content contains confidential Nexora Global
employee information.

Sharing employee records outside the organization
is restricted by the Nexora Global Data Protection Policy.
```

## Task 7: Configure User Overrides

Initially configure:

| Setting | Value |
|---|---|
| Allow User Overrides | Disabled |

This implements a strict blocking policy.

User overrides will be enabled later in the lab.

## Task 8: Configure Incident Reports and Alerts

| Setting | Value |
|---|---|
| Severity | High |
| Send Alerts to Administrators | Enabled |
| Alert Frequency | Every matching activity |
| Alert Recipient | Lab administrator |

Enable incident reports if required.

## Task 9: Enable Simulation Mode

Configure the policy mode:

Run the policy in simulation mode.

Enable policy tips during simulation if available.

Create the policy.

Allow time for policy deployment.

Simulation mode evaluates policy matches without
enforcing the configured blocking actions.

## Task 10: Test Exchange Online DLP

Open Outlook and compose a new email.

Recipient: External Outlook.com account

Subject: Nexora Global - Employee Record

```text
Hi Team,

Please review the following employee information.

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources

Regards,
Nexora Global HR
```

Observe:

- DLP policy tip, if supported by the client.
- Sensitive information detection.
- Policy match in simulation results.
- Message delivery because enforcement is disabled.

Repeat the test by attaching the
Nexora_Employee_Record.docx document.

## Task 11: Test SharePoint Online DLP

Navigate to the Nexora Global HR SharePoint site.

Upload:

- Nexora_Employee_Record.docx
- Nexora_Company_Announcement.docx

Attempt to share both documents with an external account.

Review the simulation results.

Expected:

- Employee record generates a DLP match.
- Company announcement does not generate a match.
- DLP does not enforce blocking during simulation.

Ensure SharePoint external sharing is otherwise permitted
for the test site.

## Task 12: Test OneDrive DLP

Upload Nexora_Employee_Record.docx to OneDrive.

Attempt to share the document with an external account.

Review the DLP simulation results.

Allow time for content inspection and policy evaluation.

## Task 13: Review Simulation Results

Navigate to:

Microsoft Purview > Data Loss Prevention > Policies

Select:

Nexora Global - Employee Data Protection

Review the available simulation results:

- Matching items.
- Matching DLP rules.
- Sensitive information types.
- Affected users.
- Affected workloads.
- Potential false positives.

Verify that only documents containing the configured
employee identifier trigger the rule.

## Task 14: Enable Policy Enforcement

Edit the DLP policy.

Change the policy mode to:

Turn the policy on immediately.

Save the policy and allow time for propagation.

Repeat the Exchange, SharePoint and OneDrive tests.

### Expected Results

| Test | Expected Result |
|---|---|
| Employee ID sent externally | Blocked |
| Employee ID sent internally | Allowed |
| Employee document shared externally | External access restricted |
| Employee document shared internally | Allowed |
| Non-sensitive document shared externally | Allowed |
| Invalid employee identifier shared externally | Allowed |

Results assume no other policies restrict the activity.

## Task 15: Enable User Overrides

Edit the existing DLP rule.

Navigate to User overrides.

| Setting | Value |
|---|---|
| Allow User Overrides | Enabled |
| Business Justification | Required |

Save the policy.

Send another email containing sensitive employee
information to an external recipient.

Where supported, select the option to override
the policy restriction.

Enter the following business justification:

```text
Employee information is being shared with an
authorized external payroll processing provider
for legitimate business purposes.
```

Observe whether the message can be sent after the override.

Review the override activity in Microsoft Purview.

## Task 16: Review DLP Alerts

Navigate to:

Microsoft Purview > Data Loss Prevention > Alerts

Review the generated alerts.

Inspect:

- Alert severity.
- DLP policy name.
- DLP rule name.
- User involved.
- Workload.
- Sensitive information detected.
- Protective action taken.

## Task 17: Explore Activity Explorer

Navigate to Activity Explorer in Microsoft Purview.

Apply relevant filters:

| Filter | Value |
|---|---|
| DLP Policy | Nexora Global - Employee Data Protection |
| Activity | DLP rule matched |
| User | Lab user |
| Location | Exchange, SharePoint or OneDrive |

Explore available policy matches, actions and user
override activities.

Reporting data may take time to appear.

## Task 18: Test Sensitivity Label-Based DLP (Optional)

Create a separate DLP rule.

| Setting | Value |
|---|---|
| Rule Name | Protect Confidential Documents |
| Condition 1 | Content contains sensitivity label |
| Sensitivity Label | Nexora Confidential |
| Condition 2 | Content shared outside the organization |
| Action | Block external access |

Apply the Nexora Confidential sensitivity label
to a document that does not contain an employee ID.

Attempt to share it externally.

Expected:

The document is restricted because of its sensitivity
label rather than its sensitive information content.

## Task 19: Clean Up

- Disable the lab-specific DLP policy.
- Remove external sharing links from test documents.
- Remove test documents if required.
- Retain the custom SIT and sensitivity label for
  subsequent labs.

## Important Notes

- DLP can detect sensitive information independently
  of sensitivity labels.
- DLP supports content-based and context-based conditions.
- Simulation mode does not enforce blocking actions.
- Policy tips educate users before sensitive data is shared.
- User overrides support legitimate business exceptions.
- Overrides should be monitored and audited.
- DLP evaluation is not instantaneous across every workload.
- Available actions and conditions vary by workload.
- DLP does not automatically encrypt content unless
  an encryption action is explicitly configured.
- DLP policies and sensitivity labels complement each other.

## References

- https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp
- https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy
- https://learn.microsoft.com/en-us/purview/dlp-policy-reference
- https://learn.microsoft.com/en-us/purview/dlp-simulation-mode-learn
