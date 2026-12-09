
# Lab: Configure DLP for Inline Web Traffic

## Business Scenario

Nexora Global allows employees to use
external generative AI applications for
general productivity purposes.

However, employees must not disclose
confidential employee identifiers to
these applications.

The information security team wants to:

- Detect sensitive information in AI prompts.
- Block manually typed sensitive information
  from being submitted to AI applications.
- Block pasted sensitive information.
- Allow non-sensitive AI interactions.
- Generate alerts for policy violations.

## Prerequisites

- Appropriate Microsoft Purview DLP licensing.
- Microsoft Intune licensing.
- Microsoft Edge for Business.
- Intune-managed Windows device.
- Microsoft Purview DLP permissions.
- Directory Reader permissions.
- Microsoft Edge administration permissions.
- Microsoft Intune administration permissions.
- Existing Nexora Global Employee ID custom SIT.
- Designated test user: prabhjot@getwings.co.

For network-level enforcement:

- Supported SASE, firewall or secure browser
  integration with Microsoft Purview.

## Task 1: Prepare the Test Device

Reuse the existing Windows 11 Azure VM:

sc401vm

Verify that the device is enrolled in
Microsoft Intune.

Navigate to:

https://intune.microsoft.com

Select:

Devices > All devices

Locate:

sc401vm

Verify that the device is managed by Intune.

Note:

Onboarding a device to Endpoint DLP or
Microsoft Defender for Endpoint does not
automatically enroll it in Intune.

Intune management is required for this
unmanaged cloud app protection scenario
using Edge for Business.

## Task 2: Prepare Microsoft Edge

Open Microsoft Edge on the test device.

Sign in using the organizational account:

prabhjot@getwings.co

Verify that Microsoft Edge is up to date.

Navigate to:

edge://management

Review the browser management status.

Navigate to:

edge://policy

Review the applied browser policies.

## Task 3: Test Baseline AI Interactions

Open:

https://chatgpt.com

Submit the following synthetic prompt:

Create an employee profile for Sarah Mitchell.

Employee ID: NXG-EMP-10452
Department: Human Resources

Verify whether the prompt is processed.

Existing organizational policies may
already restrict this interaction.

Repeat using a non-sensitive prompt:

Create a general employee onboarding checklist.

No additional documents are required.

## Task 4: Create an Inline Web Traffic DLP Policy

Navigate to:

https://purview.microsoft.com

Select:

Solutions > Data Loss Prevention > Policies

Select Create policy.

Choose the policy type:

Inline web traffic

Configure:

| Setting | Value |
|---|---|
| Category | Custom |
| Template | Custom policy |
| Policy Name | Nexora Global - Inline AI Data Protection |
| Description | Prevent sensitive employee identifiers from being submitted to external generative AI applications |

Select Next.

## Task 5: Select Cloud Applications

On the Choose cloud apps page, select:

Add cloud apps

Navigate to:

Unmanaged cloud apps

Search for and select:

- ChatGPT
- Google Gemini
- DeepSeek

For network-level enforcement, also search
for the relevant Anthropic or Claude entry
in the cloud application catalog.

Alternatively, navigate to:

Adaptive app scopes

Select:

All unmanaged AI apps

This dynamically targets supported
unmanaged generative AI applications.

For this initial lab, select specific
applications to demonstrate targeted
protection.

## Task 6: Configure Application Scope

Select Edit scope.

Choose:

Include only specific

Select:

Add inclusions > Specific users and groups

Add:

prabhjot@getwings.co

Alternatively, select a dedicated
Nexora Global test security group.

Save the scope.

Verify that the policy does not
unnecessarily affect other users.

## Task 7: Choose the Enforcement Method

On the Choose where to enforce the policy
page, review:

- Edge for Business
- Network and non-Microsoft secure browsers

For the initial demonstration, enable:

Edge for Business

Disable:

Network and non-Microsoft secure browsers

The second option requires a supported
network or secure browser integration.

Edge for Business provides inline
inspection of supported cloud app traffic.

## Task 8: Configure Advanced DLP Rules

Select:

Create or customize advanced DLP rules

Select Create rule.

Configure:

| Setting | Value |
|---|---|
| Rule Name | Block Sensitive Employee IDs in AI Prompts |
| Description | Prevent employees from submitting sensitive employee identifiers to external AI applications |

## Task 9: Configure the Rule Conditions

Under Conditions, select:

Add condition > Content contains

Select:

Add > Sensitive info types

Search for:

Nexora Global Employee ID

Configure:

| Setting | Value |
|---|---|
| Sensitive Information Type | Nexora Global Employee ID |
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

Set the group operator to:

Any of these

No sensitivity label condition is required.

The policy evaluates sensitive text
submitted directly to the cloud application.

## Task 10: Configure the Restriction Action

Under Actions, select:

Add an action >
Restrict browser and network activities

Configure:

| Activity | Action |
|---|---|
| Text sent to or shared with cloud or AI apps | Block |
| File uploaded to or shared with cloud or AI apps | Not configured |

The first activity is the primary
focus of this demonstration.

It covers sensitive text submitted
through supported AI interactions.

Do not enable Block with override
for the initial demonstration.

Optionally enable file upload blocking
in a later demonstration.

## Task 11: Configure User Notifications

Where supported, enable user notifications.

Configure a custom notification:

Your request contains sensitive Nexora Global
employee information. Organizational data
protection policies prevent this information
from being submitted to external AI applications.

The exact notification options and
display behavior depend on the
enforcement method.

## Task 12: Configure Incident Reports

Under Incident reports, configure:

| Setting | Value |
|---|---|
| Severity | High |
| Send an alert to admins | On |
| Alert Frequency | Every matching activity |
| Alert Recipients | Designated security administrator |

Save the rule.

Verify that the rule status is On.

## Task 13: Configure Policy Mode

Initially select:

Run the policy in simulation mode

Submit the policy.

Review the detected activities after
the policy becomes effective.

Once validated, edit the policy and select:

Turn the policy on immediately

Allow time for policy synchronization.

Simulation mode does not actively
block sensitive submissions.

## Task 14: Verify Browser Policy Activation

When the first unmanaged cloud app DLP
policy is created, Microsoft Edge
management service automatically creates
the required supporting configurations.

These configurations use Microsoft Intune
to activate protection in Edge for Business.

Review the policy activation status
in Microsoft Purview.

Resolve any configuration or
synchronization errors.

On the test device, navigate to:

edge://policy

Select Reload policies.

Also synchronize the device from Intune.

Restart Microsoft Edge if necessary.

Do not begin the blocking demonstration
until browser protection is active.

## Task 15: Test Manually Typed Sensitive Information

Open ChatGPT using Microsoft Edge.

Manually type the following prompt:

Create an employee profile for Sarah Mitchell.

Employee ID: NXG-EMP-10452
Department: Human Resources

Attempt to submit the prompt.

Expected behavior:

- The browser evaluates the submitted text.
- The custom SIT detects the employee ID.
- The DLP policy blocks the matching submission.
- A restriction notification may appear.
- The sensitive prompt is not processed
  through the blocked request.

Important:

The policy is designed to prevent sensitive
text transmission. It does not necessarily
prevent the user from typing characters
into the prompt box.

## Task 16: Test Pasted Sensitive Information

Copy the following synthetic text:

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance

Paste the text into the ChatGPT prompt box.

Attempt to submit the prompt.

Expected behavior:

The sensitive submission is blocked.

This demonstrates that inline web traffic
DLP is not limited to clipboard activities.

It evaluates supported text submissions
regardless of whether the content was
typed or pasted.

## Task 17: Test Additional Sensitive Prompts

### Prompt 1

Draft a payroll notification for
Employee ID: NXG-EMP-10454.

### Prompt 2

Create an employee access review for
Employee ID: NXG-EMP-10455.

### Prompt 3

Generate an employee onboarding report
for Employee ID: NXG-EMP-10456.

Expected behavior:

Matching sensitive text submissions
are blocked.

The supporting keyword Employee ID
is intentionally included to satisfy
the existing high-confidence SIT pattern.

## Task 18: Test Non-Sensitive Prompts

Submit the following prompts.

### Prompt 1

Create an employee onboarding checklist.

### Prompt 2

Explain the importance of data loss prevention.

### Prompt 3

Draft a general workplace security policy.

### Prompt 4

Create a professional welcome email
for a new employee.

Expected behavior:

The prompts are processed normally
because they do not match the custom SIT.

This demonstrates selective data
protection rather than blocking
access to the entire AI application.

## Task 19: Test SIT Confidence Levels

Submit:

NXG-EMP-10452

The identifier is provided without
the supporting Employee ID keyword.

Expected behavior:

The existing custom SIT may classify
this as a medium-confidence match.

Because the DLP policy requires high
confidence, the prompt may be allowed.

Now submit:

Employee ID: NXG-EMP-10452

Expected behavior:

The supporting keyword satisfies
the high-confidence pattern and
the submission is blocked.

This demonstrates the importance of
SIT confidence levels.

If the organization wants to block
standalone identifiers as well, configure
the rule to include medium-confidence
matches and validate the impact.

## Task 20: Test Other Supported AI Applications

Open:

https://gemini.google.com

Submit:

Create a profile for Employee ID:
NXG-EMP-10452.

Repeat using:

https://chat.deepseek.com

Expected behavior:

Matching submissions are blocked
when the applications are included
in the policy and the traffic is
supported by browser inspection.

Repeat using a non-sensitive prompt.

Verify that normal interactions
remain available.

## Task 21: Test Different Edge Profiles

On the Intune-managed device,
explore the following Edge profiles:

- Organizational work profile.
- Personal profile.
- InPrivate browsing.

Repeat the sensitive prompt test.

Unmanaged cloud app browser protection
is designed to apply across Edge profiles
on Intune-managed devices.

Verify actual enforcement in each
supported browsing context.

## Task 22: Configure Network-Level Enforcement

Optional advanced demonstration.

To protect Anthropic Claude and extend
protection beyond Microsoft Edge,
configure Network Data Security.

Navigate to:

Microsoft Purview > Data Loss Prevention >
Security Store

Explore supported integrations:

- Microsoft Entra Global Secure Access.
- Azure Firewall, where supported.
- Non-Microsoft SASE providers.
- Non-Microsoft secure enterprise browsers.

Complete the required provider integration.

For Microsoft Entra Global Secure Access:

- Configure the required Internet Access
  traffic forwarding.
- Install and configure the Global
  Secure Access client on the test device.
- Configure the required TLS inspection.
- Create a network content policy.
- Configure the applicable AI destinations.
- Select Scan with Purview for the
  applicable text traffic.
- Assign the relevant security profile
  to the test user.

Refer to the provider-specific setup
instructions before enabling enforcement.

Non-Microsoft integrations may require
Microsoft Purview pay-as-you-go billing.

## Task 23: Extend the DLP Policy to Claude

Edit:

Nexora Global - Inline AI Data Protection

Under Cloud apps, add the relevant
Anthropic Claude catalog entry.

Alternatively, use:

All unmanaged AI apps

Under enforcement methods, enable:

Network and non-Microsoft secure browsers

Retain the existing rule:

Content contains:
Nexora Global Employee ID

Action:
Text sent to or shared with cloud
or AI apps > Block

Save the policy.

Verify the network provider integration,
traffic routing and policy deployment.

## Task 24: Test Anthropic Claude

Using the protected network connection,
navigate to:

https://claude.ai

Submit:

Create an employee profile using
Employee ID: NXG-EMP-10452.

Expected behavior:

- The applicable network request is inspected.
- Purview detects the custom SIT.
- The network integration enforces
  the blocking decision.

Submit a non-sensitive prompt:

Explain the concept of information security.

Verify that normal interactions remain
available.

Repeat using another supported browser
such as Google Chrome.

Network protection requires the traffic
to traverse the configured inspection
and enforcement infrastructure.

## Task 25: Review DLP Activity Explorer

Navigate to:

Microsoft Purview > Data Loss Prevention >
Explorers > Activity explorer

Configure the available filters:

| Filter | Value |
|---|---|
| Policy | Nexora Global - Inline AI Data Protection |
| Rule | Block Sensitive Employee IDs in AI Prompts |
| User | prabhjot@getwings.co |
| Sensitive Information Type | Nexora Global Employee ID |
| Enforcement Plane | Browser or Network |

Review available events.

Inspect:

- Destination application.
- User identity.
- Activity timestamp.
- Detected sensitive information.
- Matched policy and rule.
- Enforcement action.
- Enforcement plane.

Allow time for activity ingestion.

## Task 26: Review DLP Alerts

Navigate to:

Data Loss Prevention > Alerts

Locate alerts associated with:

Nexora Global - Inline AI Data Protection

Review:

- Alert severity.
- Associated user.
- Destination application.
- Sensitive information detected.
- Policy match.
- Enforcement action.

Investigate and resolve the synthetic
lab alerts where appropriate.

## Task 27: Explore File Upload Protection

Optional demonstration.

Edit the existing DLP rule.

Under Restrict browser and network activities,
configure:

File uploaded to or shared with
cloud or AI apps > Block

Reuse an existing Nexora Global employee
record containing the custom SIT.

Attempt to upload the document to ChatGPT.

Expected behavior:

The matching file upload is blocked
when supported by the enforcement
method and inspection limits.

No additional documents are required.

## Task 28: Clean Up

- Disable the lab-specific DLP policy
  if no longer required.
- Retain the existing custom SIT.
- Retain existing organizational documents.
- Resolve synthetic DLP alerts.
- Review the impact before removing
  network provider integrations.
- Do not modify unrelated Endpoint DLP
  or Microsoft 365 Copilot DLP policies.

## Important Notes

- Inline web traffic DLP evaluates
  supported outbound application traffic.
- Manually typed and pasted sensitive
  text can both be detected.
- The policy blocks transmission,
  not necessarily typing itself.
- Edge for Business protection for
  unmanaged apps requires Intune management.
- Endpoint DLP onboarding alone
  is insufficient.
- Network-level protection requires
  an integrated enforcement provider.
- Claude requires a supported network
  enforcement integration for this lab.
- Not all cloud applications are
  supported by browser enforcement.
- Encoded traffic and changing application
  endpoints can affect inspection.
- No new sensitive information type
  or dataset is required.
- Policy deployment is asynchronous.
- Only use synthetic data for testing.

## References

https://learn.microsoft.com/en-us/purview/dlp-browser-dlp-learn

https://learn.microsoft.com/en-us/purview/dlp-create-policy-block-to-ai-via-edge

https://learn.microsoft.com/en-us/purview/dlp-network-data-security-learn

https://learn.microsoft.com/en-us/purview/dlp-create-policy-ai-network-data-security

https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-network-content-filtering
