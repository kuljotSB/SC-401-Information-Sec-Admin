
# Lab: Configure Adaptive Protection and Insider Risk Levels

## Business Scenario

Nexora Global wants to dynamically enforce data
protection restrictions based on employee risk levels.

Instead of applying the same restrictions to every
employee, the organization wants to:

- Audit activities performed by minor-risk users.
- Audit activities performed by moderate-risk users.
- Block external sharing by elevated-risk users.
- Automatically adjust restrictions as risk levels change.

## Prerequisites

- Microsoft Purview Insider Risk Management licensing.
- Microsoft Purview DLP licensing.
- Appropriate IRM and DLP administrative permissions.
- Existing Nexora Global - Insider Data Leak Detection
  IRM policy.
- Existing Nexora Global - Employee Data Protection
  DLP policy.
- Dedicated test user account.
- Exchange Online mailbox.

## Task 1: Navigate to Adaptive Protection

Navigate to:

Microsoft Purview > Solutions >
Insider Risk Management > Adaptive Protection

Explore the following sections:

- Dashboard
- Insider risk levels
- Users assigned insider risk levels
- Conditional Access
- Data Loss Prevention
- Adaptive Protection settings

Use the custom configuration approach instead
of Quick Setup.

Quick Setup creates additional policies that
are not required for this lab.

## Task 2: Associate the Insider Risk Management Policy

Navigate to:

Adaptive Protection > Insider risk levels

Under Insider risk policy, select:

Nexora Global - Insider Data Leak Detection

This policy provides the activity and alert signals
required to assign insider risk levels.

Verify that the designated test user is included
in the associated IRM policy.

## Task 3: Configure Elevated Risk Level

Under Elevated risk level, select Edit.

Configure:

| Setting | Value |
|---|---|
| Insider risk level based on | Alert generated or confirmed for a user |
| Condition | Severity for confirmed alerts |
| Severity | High, Medium, Low |

Remove the generated alert condition if present.

Save the configuration.

Expected behavior:

A user with a qualifying confirmed IRM alert
can be assigned the Elevated risk level.

This allows an analyst to validate an alert
before stronger restrictions are applied.

## Task 4: Configure Moderate Risk Level

Under Moderate risk level, select Edit.

Configure:

| Setting | Value |
|---|---|
| Insider risk level based on | Alert generated or confirmed for a user |
| Condition | Severity for generated alerts |
| Severity | High |

Remove the confirmed alert condition if present.

Save the configuration.

Expected behavior:

A user with a qualifying high-severity IRM alert
can be assigned the Moderate risk level.

## Task 5: Configure Minor Risk Level

Under Minor risk level, select Edit.

Configure:

| Setting | Value |
|---|---|
| Insider risk level based on | Alert generated or confirmed for a user |
| Condition | Severity for generated alerts |
| Severity | Low, Medium |

Remove the confirmed alert condition if present.

Save the configuration.

Expected behavior:

A user with a qualifying low or medium-severity
IRM alert can be assigned the Minor risk level.

## Task 6: Explore Activity-Based Risk Levels

Edit one of the insider risk levels.

Explore the alternative option:

Specific user activity

Review the available configuration settings:

- Activities
- Activity severity
- Activity occurrences during detection window

Example configuration:

| Setting | Value |
|---|---|
| Activity | Data exfiltration activities |
| Activity Severity | High |
| Activity Occurrences | 2 |

Available activities depend on the indicators
configured in the associated IRM policy.

Activity-based conditions allow risk levels
to be assigned without relying exclusively
on generated or confirmed alerts.

Cancel these changes and retain the alert-based
configuration for this lab.

## Task 7: Explore Risk Level Timeframes

Review the available insider risk level
timeframe settings.

Explore:

- Past activity detection window.
- Duration of assigned insider risk levels.
- Conditions for resetting risk levels.

Retain the default values for this lab.

Risk levels are not intended to be permanent
classifications of employees.

## Task 8: Create an Adaptive Protection DLP Policy

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Policies

Select Create policy.

Configure:

| Setting | Value |
|---|---|
| Template | Custom |
| Name | Nexora Global - Adaptive Data Protection |
| Description | Dynamically enforce data protection restrictions based on employee insider risk levels |
| Administrative Units | Full directory |

## Task 9: Configure Policy Locations

Enable:

- Exchange Online

Disable:

- SharePoint Online
- OneDrive
- Microsoft Teams
- Devices
- Other locations

Include the designated test mailbox only.

Select Create or customize advanced DLP rules.

## Task 10: Create the Elevated Risk DLP Rule

Create a new rule.

Rule name:

Elevated Risk - Block External Sharing

### Conditions

Condition 1:

User's insider risk level for Adaptive Protection is

Select:

Elevated risk

AND

Condition 2:

Content is shared from Microsoft 365

Select:

With people outside my organization

### Actions

Select:

Restrict access or encrypt the content
in Microsoft 365 locations

Configure:

Block only people outside your organization

### User Notifications

Enable user email notifications.

Disable policy tips.

### User Overrides

Disabled.

### Incident Reports

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | High |
| Alert Frequency | Every matching activity |

Save the rule.

## Task 11: Create the Moderate Risk DLP Rule

Create another rule.

Rule name:

Moderate Risk - Audit External Sharing

### Conditions

User's insider risk level for Adaptive Protection is

Moderate risk

AND

Content is shared from Microsoft 365

With people outside my organization

### Actions

Do not configure a blocking action.

### Incident Reports

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | Medium |
| Alert Frequency | Every matching activity |

Save the rule.

## Task 12: Create the Minor Risk DLP Rule

Create another rule.

Rule name:

Minor Risk - Audit External Sharing

### Conditions

User's insider risk level for Adaptive Protection is

Minor risk

AND

Content is shared from Microsoft 365

With people outside my organization

### Actions

Do not configure a blocking action.

### Incident Reports

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | Low |
| Alert Frequency | Every matching activity |

Save the rule.

## Task 13: Configure Policy Mode

Initially select:

Run the policy in simulation mode

Do not enable policy tips.

Review the policy configuration and submit.

Once testing is successful, change the policy
to Turn the policy on.

## Task 14: Enable Adaptive Protection

Navigate to:

Insider Risk Management > Adaptive Protection >
Adaptive Protection settings

Set:

Adaptive Protection: On

Save the configuration.

Allow time for risk evaluation and policy
propagation.

Adaptive Protection can take up to 36 hours
before risk levels and associated protection
actions are applied.

## Task 15: Generate Insider Risk Activities

Sign in using the designated test user.

Create the following email.

Recipient:

An external email account controlled by
the instructor.

Subject:

Nexora Global Employee Payroll Records

Body:

NEXORA GLOBAL - CONFIDENTIAL

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Annual Salary: USD 86,400

Attempt to send the email.

Expected behavior:

- The existing employee data protection
  DLP policy detects the sensitive information.
- A qualifying high-severity DLP alert is generated.
- The DLP alert triggers IRM evaluation.
- IRM evaluates relevant user activities.

Perform additional activities as required:

- Download synthetic employee records from SharePoint.
- Attempt external sharing of employee records.
- Attempt additional external email transfers.

Use synthetic information only.

## Task 16: Review the Insider Risk Alert

Navigate to:

Insider Risk Management > Alerts

Locate an alert associated with:

Nexora Global - Insider Data Leak Detection

Review:

- Alert severity.
- Triggering event.
- Associated user activities.
- Risk factors.
- Policy indicators.
- Activity timeline.

Wait for an applicable IRM alert to be generated.

A high-severity DLP alert does not necessarily
produce a high-severity IRM alert.

## Task 17: Verify the Assigned Insider Risk Level

Navigate to:

Insider Risk Management > Adaptive Protection >
Users assigned insider risk levels

Locate the designated test user.

Expected risk assignment:

| IRM Alert Status | Adaptive Risk Level |
|---|---|
| Generated Low-severity alert | Minor |
| Generated Medium-severity alert | Minor |
| Generated High-severity alert | Moderate |
| Confirmed alert of any severity | Elevated |

This mapping is based on the custom risk level
conditions configured earlier.

Review:

- Assigned insider risk level.
- Associated policies.
- Risk level reset date.

## Task 18: Test Moderate or Minor Risk Enforcement

Once the user is assigned a Minor or Moderate
risk level, send the following email.

Subject:

Nexora Global Team Meeting

Body:

The next team meeting is scheduled for Monday.

Please confirm your availability.

Send the email to the controlled external account.

Expected behavior:

- The Adaptive Protection DLP rule matches.
- The activity is audited.
- The corresponding DLP alert is generated.
- The email is not blocked by this adaptive rule.

Use non-sensitive content to avoid triggering
the existing employee data protection policy.

## Task 19: Confirm the Insider Risk Alert

Navigate to:

Insider Risk Management > Alerts

Select the synthetic test alert.

Confirm the alert and create a case.

Case name:

Nexora - Adaptive Protection Investigation

Description:

Authorized simulation of risky employee
activities for Adaptive Protection testing.

Wait for the risk level to be reevaluated.

Navigate to:

Adaptive Protection >
Users assigned insider risk levels

Verify that the test user is assigned:

Elevated risk

## Task 20: Test Elevated Risk Enforcement

Ensure the Adaptive Protection DLP policy
is enabled and successfully deployed.

Send another email with non-sensitive content.

Subject:

Nexora Global Team Meeting

Body:

The next team meeting is scheduled for Monday.

Please confirm your availability.

Recipient:

The same controlled external account.

Expected behavior:

- The user's Elevated risk level matches
  the Adaptive Protection DLP rule.
- External email delivery is blocked.
- A DLP alert is generated.

Send the same email to an internal recipient.

Expected behavior:

The Adaptive Protection rule does not block
the email because the external sharing
condition is not satisfied.

Other applicable security policies may still
affect email delivery.

## Task 21: Review the Adaptive Protection Dashboard

Navigate to:

Insider Risk Management >
Adaptive Protection > Dashboard

Review:

- Users assigned Minor risk.
- Users assigned Moderate risk.
- Users assigned Elevated risk.
- Policies using insider risk levels.
- Associated DLP policies.

Navigate to the Data Loss Prevention tab.

Verify that the Nexora Global - Adaptive Data
Protection policy appears.

## Task 22: Explore Conditional Access Integration

Navigate to:

Adaptive Protection > Conditional Access

Explore the integration with Microsoft Entra
Conditional Access.

Example configuration:

| Setting | Value |
|---|---|
| Users | Designated test user |
| Target Resources | Selected Microsoft 365 applications |
| Condition | Insider risk |
| Risk Level | Elevated |
| Grant Control | Block access |
| Policy Mode | Report-only |

Do not enable an access-blocking policy
for administrator accounts.

Conditional Access enforcement is optional
for this lab and requires appropriate licensing.

## Task 23: Explore Proactive Data Preservation

Review the Adaptive Protection integration
with Data Lifecycle Management.

When configured, proactive data preservation
helps protect supported content from deletion
by users assigned Elevated risk.

Review the setting without enabling it for
this lab.

## Task 24: Clean Up

- Resolve the synthetic IRM investigation case.
- Reset the test user's insider risk level,
  where appropriate and supported.
- Disable the lab-specific Adaptive Protection
  DLP policy.
- Remove any optional Conditional Access policy.
- Retain the original IRM and DLP policies.
- Restore previous Adaptive Protection settings
  if this is a dedicated test tenant.

Disabling Adaptive Protection affects all users
and associated integrations in the tenant.

## Important Notes

- IRM alert severity and adaptive insider risk
  levels are different concepts.
- Risk levels are assigned to users.
- Alert severity is associated with alerts.
- Adaptive Protection does not directly block
  activities without an enforcement integration.
- DLP and Conditional Access consume the assigned
  insider risk levels.
- Adaptive Protection in DLP supports Exchange,
  Microsoft Teams and Devices.
- SharePoint and OneDrive activities can still
  contribute to IRM risk evaluation.
- Users without an assigned risk level do not
  match the adaptive risk level conditions.
- Risk assignment and enforcement are asynchronous.
- Existing DLP policies continue to apply.
- Adaptive Protection policy tips are not supported.

## References

https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection

https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection-guide
