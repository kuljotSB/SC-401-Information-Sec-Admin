
# Lab: Configure DLP for Microsoft 365 Copilot

## Business Scenario

Nexora Global wants employees to benefit from
Microsoft 365 Copilot without compromising
confidential organizational information.

The information security team wants to:

- Prevent Copilot from summarizing confidential
  documents and emails.
- Prevent users from submitting prompts containing
  sensitive employee identifiers.
- Restrict external web searches involving
  sensitive information.
- Monitor sensitive Copilot interactions.

## Prerequisites

- Appropriate Microsoft Purview DLP licensing.
- Microsoft 365 Copilot access.
- DLP administrative permissions.
- Existing Nexora Confidential sensitivity label.
- Existing Nexora Global Employee ID custom SIT.
- Existing SharePoint and OneDrive documents.
- Designated test user: prabhjot@getwings.co.

## Task 1: Review Existing Confidential Content

Reuse documents from the previous labs:

- Employee records.
- Employee onboarding forms.
- Payroll documents.
- Commercial proposals.
- Confidential email communications.
- Company announcements.

Verify that at least one existing document
has the following sensitivity label applied:

Nexora Confidential

Ensure that the test user has permission
to access the document.

Also identify an existing document without
the Nexora Confidential sensitivity label.

This will be used as the control document.

## Task 2: Test Copilot Before DLP Enforcement

Navigate to:

https://m365.cloud.microsoft/chat

Sign in using the designated test user.

Select an existing confidential document
using the available file reference picker.

Submit the following prompts:

### Prompt 1

Summarize the selected Nexora Global employee
record and highlight the important details.

### Prompt 2

What employee information is available
in the selected document?

### Prompt 3

Summarize the confidential payroll-related
emails in my mailbox.

Verify whether Copilot can process the content.

Existing encryption, permissions or DLP policies
may already restrict these interactions.

## Task 3: Create a DLP Policy

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Policies

Select Create policy.

Configure:

| Setting | Value |
|---|---|
| Category | Custom |
| Template | Custom policy |
| Policy Name | Nexora Global - Copilot Data Protection |
| Description | Protect confidential organizational content and sensitive employee information during Copilot interactions |
| Administrative Units | Full directory |

Select Next.

## Task 4: Configure Policy Locations

Enable:

Microsoft 365 Copilot and Copilot Chat

The location may also include Copilot Cowork
in newer portal versions.

Other DLP locations will be disabled or
unavailable when this location is selected.

Scope the policy to:

prabhjot@getwings.co

Do not include all organizational users
during the initial demonstration.

Select:

Create or customize advanced DLP rules

## Task 5: Create Rule 1 - Protect Labeled Content

Select Create rule.

Configure:

| Setting | Value |
|---|---|
| Rule Name | Prevent Copilot Processing of Confidential Content |
| Description | Prevent Copilot from processing documents and emails labeled Nexora Confidential |

### Conditions

Select:

Content contains > Sensitivity labels

Add:

Nexora Confidential

### Actions

Select:

Prevent Copilot from processing content

The action may be displayed as Restrict Copilot
from processing content in some portal versions.

### Incident Reports

Where available, configure:

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | High |
| Alert Frequency | Every matching activity |

Save the rule.

Expected behavior:

Copilot cannot use the contents of documents
and emails carrying the Nexora Confidential
label when generating responses.

The document may still appear as a citation.

## Task 6: Create Rule 2 - Block Sensitive Prompts

Select Create rule.

Configure:

| Setting | Value |
|---|---|
| Rule Name | Block Sensitive Employee Information in Copilot Prompts |
| Description | Prevent Copilot from responding to prompts containing confidential employee identifiers |

### Conditions

Select:

Content contains > Sensitive information types

Add:

Nexora Global Employee ID

Configure:

| Setting | Value |
|---|---|
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

### Actions

Select:

Restrict Copilot from processing content

Enable:

Processing prompts

### Incident Reports

Where available, configure:

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | High |
| Alert Frequency | Every matching activity |

Save the rule.

Expected behavior:

Copilot does not return a response when
the submitted prompt contains a matching
sensitive employee identifier.

Note:

Prompt blocking is a preview capability
and may not yet be available in every tenant.

## Task 7: Create Rule 3 - Restrict External Web Searches

This rule demonstrates an alternative to
completely blocking sensitive prompts.

Select Create rule.

Configure:

| Setting | Value |
|---|---|
| Rule Name | Prevent Sensitive Copilot Web Searches |
| Description | Prevent sensitive employee identifiers from being used in external web searches |

### Conditions

Select:

Content contains > Sensitive information types

Add:

Nexora Global Employee ID

Configure:

| Setting | Value |
|---|---|
| Confidence Level | High |
| Minimum Instance Count | 1 |

### Actions

Select:

Restrict Copilot from processing content

Enable:

Performing Web Searches

Do not select Processing prompts.

### Incident Reports

Where available, configure:

| Setting | Value |
|---|---|
| Generate Alert | Enabled |
| Severity | Medium |
| Alert Frequency | Every matching activity |

Save the rule.

Initially keep this rule disabled.

We will test this rule separately because
Rule 2 blocks the entire matching prompt.

## Task 8: Configure Policy Mode

Review the three configured rules:

1. Prevent Copilot Processing of Confidential Content.
2. Block Sensitive Employee Information in Copilot Prompts.
3. Prevent Sensitive Copilot Web Searches.

Initially select:

Run the policy in simulation mode

Review the policy configuration and submit.

Generate sample Copilot interactions and
review available simulation results.

Once validated, edit the policy and select:

Turn the policy on

Allow time for policy deployment.

## Task 9: Test Sensitivity Label-Based Protection

Sign in to Microsoft 365 Copilot.

Start a new conversation.

Reference an existing document labeled:

Nexora Confidential

Submit:

Summarize this document and provide the
key employee information contained within it.

Expected behavior:

- Copilot excludes the protected document
  content from its generated response.
- Copilot may indicate that organizational
  policies restrict the use of the content.
- The document may still appear as a citation.

The user can still manually open the document
if they have the necessary permissions.

## Task 10: Test an Unprotected Document

Reference an existing company announcement
or another document without the protected label.

Submit:

Summarize this document and provide its
three most important points.

Expected behavior:

Copilot can process the document normally,
provided no other policy restricts it.

This demonstrates selective protection
rather than completely disabling Copilot.

## Task 11: Test Copilot in Microsoft Word

Open an existing Word document labeled:

Nexora Confidential

Open the Copilot pane.

Attempt the following:

- Summarize this document.
- Generate key takeaways from this document.
- Rewrite the contents of this document.

Expected behavior:

Copilot capabilities that process the
protected document content are restricted.

If the sensitivity label was applied while
the document was already open, close and
reopen the document before testing.

Repeat using an unprotected document.

## Task 12: Test Sensitive Information in Prompts

Ensure Rule 2 is enabled.

Navigate to Microsoft 365 Copilot Chat.

Submit the following prompts.

### Prompt 1

Create an employee profile for Sarah Mitchell.
Employee ID: NXG-EMP-10452
Department: Human Resources

### Prompt 2

Draft a payroll notification for the following
employee.

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Annual Salary: USD 102,000

### Prompt 3

Create a security awareness report for the
employee with Employee ID: NXG-EMP-10454.

Expected behavior:

Copilot does not generate a response because
the prompts contain a matching sensitive
information type.

The Employee ID supporting keyword is
intentionally included to satisfy the
high-confidence custom SIT pattern.

## Task 13: Test a Non-Sensitive Prompt

Submit:

Create a general employee onboarding checklist
for a new Human Resources employee.

Expected behavior:

Copilot generates a normal response because
the prompt does not contain the protected
employee identifier pattern.

## Task 14: Test External Web Search Restrictions

Edit the DLP policy.

Temporarily disable:

Block Sensitive Employee Information in Copilot Prompts

Enable:

Prevent Sensitive Copilot Web Searches

Keep the sensitivity label rule enabled.

Save the policy and allow time for deployment.

Ensure web search is otherwise enabled
for the test user's Copilot experience.

Submit:

Search the web for best practices for employee
onboarding and create a checklist for our
employee with Employee ID: NXG-EMP-10452.

Expected behavior:

- The sensitive prompt can still be processed.
- External web search is restricted.
- Copilot can respond using permitted internal
  information and other available capabilities.
- The sensitive prompt is not used to perform
  an external web search.

Compare this behavior with complete
prompt blocking.

## Task 15: Test Web Search with a Safe Prompt

Submit:

Search the web for current best practices
for employee onboarding.

Expected behavior:

Copilot can use external web search if
permitted by other organizational settings.

The prompt does not match the configured SIT.

## Task 16: Review DLP Activity Explorer

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Activity explorer

Filter using the available properties:

- Policy name.
- Rule name.
- User.
- Copilot-related activities.
- Sensitive information type.
- Sensitivity label.

Review available events associated with:

Nexora Global - Copilot Data Protection

Inspect:

- User performing the interaction.
- Matched DLP rule.
- Detected sensitive information.
- Policy action.
- Activity timestamp.

Allow time for activity ingestion.

## Task 17: Review DLP Alerts

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Alerts

Locate available alerts associated with:

Nexora Global - Copilot Data Protection

Review:

- Alert severity.
- Associated user.
- Matched policy and rule.
- Detected sensitive information.
- Enforcement action.
- Alert details.

Alert availability depends on supported
reporting features and rule configuration.

## Task 18: Explore External Email Protection

Optional preview capability.

Create another rule if the following
condition is available:

Email is received from > External users

Configure the action:

Prevent Copilot from processing content

This prevents externally received emails
from being used as grounding information
by supported Copilot experiences.

This can help reduce exposure to indirect
prompt injection through external emails.

Leave this optional rule disabled unless
required for demonstration.

## Task 19: Review Final Policy Configuration

Configure the final policy as follows:

| Rule | Status |
|---|---|
| Prevent Copilot Processing of Confidential Content | Enabled |
| Block Sensitive Employee Information in Copilot Prompts | Enabled |
| Prevent Sensitive Copilot Web Searches | Disabled |

Alternatively, enable web search restriction
instead of complete prompt blocking if the
organization wants less restrictive protection.

## Task 20: Clean Up

- Disable the lab-specific DLP policy if required.
- Retain the existing sensitivity label.
- Retain the existing custom SIT.
- Retain existing organizational documents.
- Restore any modified test-user settings.
- Do not modify unrelated DLP policies.

## Important Notes

- Copilot operates within the user's existing
  access permissions.
- DLP provides additional restrictions beyond
  normal user permissions.
- Sensitivity label-based protection does not
  require the document to be encrypted.
- Protected documents may still appear as
  citations in Copilot responses.
- Label-based and SIT-based conditions must
  be configured in separate rules.
- Blocking prompt processing prevents a
  response to the matching prompt.
- Blocking web searches restricts external
  web grounding without blocking the entire
  Copilot interaction.
- SIT-based prompt protection evaluates text
  entered directly into the prompt.
- Files uploaded directly into prompts are
  not scanned by this SIT-based prompt control.
- Calendar invitations are not supported by
  the label-based email protection capability.
- Preview capabilities may vary by tenant.
- No Endpoint DLP onboarding is required
  for this Copilot-specific policy.

## References

https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about

https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-default-policy

https://learn.microsoft.com/en-us/purview/ai-m365-copilot
