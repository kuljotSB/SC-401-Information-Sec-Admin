
# Lab: Configure a Retention Policy for Microsoft 365 Copilot

## Business Scenario

Nexora Global has adopted Microsoft 365 Copilot
to improve employee productivity.

The compliance team wants to preserve employee
interactions with Copilot for future security
investigations and regulatory compliance.

The organization wants to:

- Retain user prompts.
- Retain AI-generated responses.
- Preserve deleted Copilot conversations.
- Discover retained interactions using eDiscovery.
- Automatically delete interactions after the
  configured retention period.

## Prerequisites

- Appropriate Microsoft Purview licensing.
- Data Lifecycle Management permissions.
- Microsoft 365 Copilot or Copilot Chat access.
- Exchange Online mailbox.
- eDiscovery Manager permissions.
- Designated test user: prabhjot@getwings.co.

## Task 1: Review Existing Copilot Interactions

Navigate to:

https://m365.cloud.microsoft/chat

Sign in using the designated test user.

Review existing conversations from the
previous Microsoft 365 Copilot DLP lab.

Identify an existing conversation that can
be used for the retention demonstration.

Alternatively, submit the following prompts:

### Prompt 1

Create an employee onboarding checklist
for Nexora Global.

### Prompt 2

Explain the importance of information
security policies at Nexora Global.

### Prompt 3

Create a data protection awareness
training plan for Nexora Global employees.

No additional documents are required.

## Task 2: Create a Retention Policy

Navigate to:

Microsoft Purview > Solutions >
Data Lifecycle Management > Retention policies

Select New retention policy.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora Global - Copilot Interaction Retention |
| Description | Retain Microsoft 365 Copilot prompts and responses for compliance and investigation purposes. |

Select Next.

## Task 3: Configure Administrative Units

Select:

Full directory

This allows the policy to be configured
without administrative unit restrictions.

We will restrict the actual policy scope
to the designated test user.

## Task 4: Configure Policy Scope

Select:

Static

Static policies allow administrators to
explicitly select the users covered by
the retention policy.

Adaptive scopes can alternatively be used
for dynamic membership based on supported
organizational attributes.

## Task 5: Configure Retention Locations

Enable:

Microsoft Copilot experiences

Select Choose under the included users.

Add:

prabhjot@getwings.co

Disable other available locations:

- Exchange mailboxes.
- SharePoint sites.
- OneDrive accounts.
- Microsoft 365 Groups.
- Teams chats.
- Teams channel messages.
- Enterprise AI apps.
- Other AI apps.
- Viva Engage.

Note:

Microsoft Copilot experiences covers supported
Copilot experiences, including Microsoft 365
Copilot, Security Copilot, Copilot in Fabric
and Copilot Studio.

The location is not exclusively limited to
Microsoft 365 Copilot.

## Task 6: Configure Retention Settings

Under retention settings, select:

Retain items for a specific period

Configure:

| Setting | Value |
|---|---|
| Retention Period | 1 year |
| Start Retention Period | When items were created |
| At End of Retention Period | Delete items automatically |

This configuration ensures that applicable
Copilot interactions are retained for one
year from their creation date.

After the retention period expires, the
interactions become eligible for deletion,
subject to other retention policies and holds.

## Task 7: Review and Submit the Policy

Review the configuration:

| Setting | Value |
|---|---|
| Policy Name | Nexora Global - Copilot Interaction Retention |
| Scope | Static |
| Location | Microsoft Copilot experiences |
| Included User | prabhjot@getwings.co |
| Retention Duration | 1 year |
| Retention Start | Item creation |
| Expiration Action | Automatically delete |

Select Submit.

## Task 8: Verify Policy Deployment

Navigate to:

Data Lifecycle Management > Retention policies

Select:

Nexora Global - Copilot Interaction Retention

Review:

- Policy status.
- Distribution status.
- Included users.
- Configured retention settings.
- Errors or warnings.

Wait until the policy has been successfully
distributed and applied.

Retention policies can take up to seven
days to become effective.

Do not perform the deletion demonstration
until the policy is effective.

## Task 9: Explore Policy Lookup

Navigate to:

Data Lifecycle Management > Policy lookup

Search using:

prabhjot@getwings.co

Review the applicable retention policies.

Verify the Copilot retention policy
where supported by the lookup experience.

Also review any existing retention policies
that may affect the test user.

## Task 10: Create an eDiscovery Search

Navigate to:

Microsoft Purview > Solutions >
eDiscovery > Cases

Create a new case:

Nexora Global - Copilot Interaction Investigation

Alternatively, reuse an existing open
eDiscovery case from the previous lab.

Navigate to Searches.

Create a search:

Nexora - Copilot Interaction Search

Select the Exchange Online mailbox of:

prabhjot@getwings.co

Copilot interaction records are stored
in hidden folders within Exchange Online
mailboxes.

## Task 11: Search for Copilot Interactions

Open the KeyQL query editor.

Enter:

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.*
```

Run the search.

Generate statistics and sample results.

This query identifies Microsoft 365 Copilot
interaction records within the selected mailbox.

Review the available prompts and responses.

## Task 12: Perform Targeted Copilot Searches

### Query 1: All Copilot Interactions

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.*
```

### Query 2: Nexora Global Interactions

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.* AND "Nexora Global"
```

### Query 3: Employee Onboarding Interactions

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.* AND onboarding
```

### Query 4: Information Security Interactions

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.* AND "information security"
```

### Query 5: Data Protection Interactions

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.* AND "data protection"
```

Run selected queries.

Review matching prompts and responses.

Record the results before deleting
a test conversation.

## Task 13: Delete a Copilot Conversation

Verify that the retention policy has
been successfully applied.

Return to:

https://m365.cloud.microsoft/chat

Locate an existing disposable conversation
associated with Nexora Global.

Select the conversation menu.

Select Delete, if available.

Confirm the deletion.

Verify that the conversation is no longer
visible in the Copilot conversation history.

Do not delete all Copilot interaction history.

## Task 14: Discover the Deleted Conversation

Return to the eDiscovery case.

Open:

Nexora - Copilot Interaction Search

Search for the deleted conversation using
the relevant keywords.

Example:

```text
ItemClass:IPM.SkypeTeams.Message.Copilot.* AND "employee onboarding"
```

Run the search again.

Generate fresh statistics and sample results.

Expected behavior:

- The conversation is no longer visible
  in the user's Copilot chat history.
- Applicable interaction records remain
  preserved for compliance purposes.
- Authorized investigators can still
  discover the preserved records.

Allow time for backend processing.

## Task 15: Understand Backend Preservation

Explain that Copilot prompts and responses
are stored in hidden mailbox folders.

When retained Copilot interactions are
deleted, applicable records are preserved
in the SubstrateHolds folder.

Folder hierarchy:

Exchange Online Mailbox
    Recoverable Items
        SubstrateHolds

This folder is not directly accessible
through the normal Outlook interface.

Authorized administrators can discover
preserved content using eDiscovery.

## Task 16: Inspect Recoverable Items Using PowerShell

Optional demonstration.

Connect to Exchange Online:

```powershell
Connect-ExchangeOnline
```

Run:

```powershell
Get-MailboxFolderStatistics `
    -Identity "prabhjot@getwings.co" `
    -FolderScope RecoverableItems |
    Select-Object Name, ItemsInFolder, FolderSize |
    Format-Table -AutoSize
```

Locate:

SubstrateHolds

Review the available folder statistics.

Note:

This command displays aggregate folder
statistics, not individual Copilot messages.

Other supported workloads can also use
SubstrateHolds, so folder statistics alone
do not prove that a particular Copilot
conversation has been preserved.

Use eDiscovery for content-level verification.

## Task 17: Explore Alternative Retention Settings

Return to the retention policy configuration.

Explore the following options:

### Retain Only

Retain Copilot interactions for one year
without automatically deleting active
interactions at expiration.

### Retain and Delete

Retain Copilot interactions for one year
and make them eligible for automatic
deletion after expiration.

### Delete Only

Automatically delete Copilot interactions
after a specified period without guaranteeing
preservation throughout that period.

Retain the original lab configuration:

Retain for one year and then delete.

## Task 18: Explore Retention of Referenced Files

Explain that retaining Copilot prompts and
responses does not automatically preserve
the exact versions of all referenced files.

Navigate to:

Data Lifecycle Management > Label policies

Explore the auto-apply retention label option:

Apply label to cloud attachments and links
shared in Exchange, Teams, Viva Engage,
and Copilot.

This capability can preserve the version
of a supported file referenced during
a Copilot interaction.

Do not create an additional label policy
for this lab.

## Task 19: Clean Up

- Retain the Copilot retention policy if
  required for future demonstrations.
- Otherwise, remove the lab-specific policy
  after reviewing the preservation impact.
- Retain the existing sensitivity labels
  and DLP policies.
- Remove unnecessary eDiscovery search jobs.
- Securely handle any exported interaction data.

Do not remove existing organizational holds
or retention policies.

## Important Notes

- Retention applies to both user prompts
  and Copilot-generated responses.
- Retention is independent of Copilot DLP.
- Retention does not prevent users from
  deleting conversations from their interface.
- Copilot interactions are stored in
  hidden Exchange Online mailbox folders.
- Deleted retained interactions can be
  preserved in SubstrateHolds.
- eDiscovery can discover retained interactions.
- Retention does not automatically preserve
  the exact versions of referenced files.
- Existing interactions can also be covered
  if they remain available and are within
  the configured retention period.
- Permanently deleted interactions cannot
  be recovered by creating a new policy.
- Other retention policies and legal holds
  can prevent permanent deletion.
- Retention enforcement is asynchronous.

## References

https://learn.microsoft.com/en-us/purview/retention-policies-copilot

https://learn.microsoft.com/en-us/purview/create-retention-policies

https://learn.microsoft.com/en-us/purview/ai-m365-copilot
