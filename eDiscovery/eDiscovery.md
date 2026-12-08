
# Lab: Conduct an eDiscovery Investigation in Microsoft Purview

## Business Scenario

Nexora Global is conducting an investigation into
the potential disclosure of confidential employee
information.

The legal and information security teams want to
identify, preserve, review and export relevant
organizational content using Microsoft Purview
eDiscovery.

We will reuse the documents and communications
generated during the previous labs.

## Prerequisites

- Microsoft Purview eDiscovery licensing.
- eDiscovery Manager role group membership.
- Existing Nexora Global HR SharePoint site.
- Existing documents in OneDrive for Business.
- Existing Exchange Online email communications.
- Premium eDiscovery capabilities for review sets
  and advanced analytics.

## Task 1: Review Existing Investigation Content

Reuse content from previous labs, including:

- Employee records.
- Employee onboarding forms.
- Payroll records.
- Confidential documents.
- Commercial proposals.
- Emails containing employee information.
- Documents protected by retention labels.
- Documents protected by sensitivity labels.

Existing organizational identifiers:

| Property | Value |
|---|---|
| Organization | Nexora Global |
| Employee ID | NXG-EMP-10452 |
| Employee Name | Sarah Mitchell |
| Sensitivity Label | Nexora Confidential |
| Retention Label | Nexora Employee Records |
| Custom SIT | Nexora Global Employee ID |
| Test User | prabhjot@getwings.co |

No additional documents are required.

## Task 2: Configure eDiscovery Permissions

Navigate to:

Microsoft Purview > Settings >
Roles and scopes > Role groups

Select:

eDiscovery Manager

Explore the available role assignments:

### eDiscovery Manager

Can create and manage cases and access
cases they create or are assigned to.

### eDiscovery Administrator

Can access and manage all eDiscovery
cases within the organization.

Assign the designated administrator as
an eDiscovery Manager if required.

## Task 3: Create an eDiscovery Case

Navigate to:

Microsoft Purview > Solutions >
eDiscovery > Cases

Select Create case.

Configure:

| Setting | Value |
|---|---|
| Case Name | Nexora Global - Employee Data Investigation |
| Description | Investigation into the potential unauthorized disclosure of confidential employee information. |

Select Create.

Explore the available case tabs:

- Searches
- Hold policies
- Data sources
- Review sets
- Exports
- Process manager
- Case settings

## Task 4: Explore Case Settings

Navigate to Case settings.

Review:

- Case information.
- Case access and permissions.
- Case members.
- Premium features.
- Search and analytics settings.

Enable premium features if appropriately
licensed and required for the demonstration.

## Task 5: Configure Investigation Data Sources

Navigate to:

Case > Data sources

Select Add data sources.

Add the existing test user:

prabhjot@getwings.co

Include:

- Exchange Online mailbox.
- OneDrive for Business account.

Add the existing SharePoint site:

Nexora Global HR

Optionally include:

Nexora Global Sales

Verify the selected data sources.

If case-level data source management is
unavailable, select the locations directly
when creating searches and holds.

## Task 6: Create an eDiscovery Hold

Navigate to:

Case > Hold policies

Select Create policy.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora - Employee Data Investigation Hold |
| Description | Preserve potentially relevant employee records and communications during the investigation. |

Select the existing test locations:

- Exchange Online mailbox.
- OneDrive for Business.
- Nexora Global HR SharePoint site.

Leave the query empty to demonstrate
location-based preservation.

This preserves all applicable content
within the selected locations.

Apply the hold.

Use dedicated test locations only.

## Task 7: Verify the Hold Status

Open the hold policy.

Review:

- Selected data sources.
- Hold deployment status.
- Successful locations.
- Errors or warnings.

Explain that an eDiscovery hold:

- Preserves applicable deleted content.
- Preserves applicable modified content.
- Does not normally prevent users from
  accessing or modifying documents.
- Does not recover permanently deleted
  content from before the hold was applied.
- Remains effective until released.

Allow time for the hold to become effective.

## Task 8: Explore Query-Based Holds

Create or explore another hold configuration.

Example name:

Nexora - Targeted Employee Records Hold

Example KeyQL query:

```text
"NXG-EMP-10452" OR "Sarah Mitchell"
```

Explain the difference:

- Location-based hold preserves all applicable
  content in selected locations.
- Query-based hold preserves content matching
  the specified conditions.

Cancel the additional hold configuration.

The original location-based hold is sufficient
for this demonstration.

## Task 9: Create an eDiscovery Search

Navigate to:

Case > Searches

Select Create search.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora - Employee Records Search |
| Description | Identify documents and communications containing employee information. |

Select the existing data sources:

- Exchange Online mailbox.
- OneDrive for Business.
- Nexora Global HR SharePoint site.

Under the condition builder, add:

| Condition | Value |
|---|---|
| Keywords | NXG-EMP-10452 |

Run the query.

Generate search statistics.

## Task 10: Review Search Statistics

Explore the available results:

- Estimated matching items.
- Estimated content size.
- Matching mailboxes.
- Matching SharePoint and OneDrive locations.
- Keyword statistics.
- Partially indexed items.

Explain that the search can identify content
across multiple Microsoft 365 workloads.

Actual results depend on the documents and
emails created during previous labs.

## Task 11: Generate Sample Results

Navigate to the Sample tab.

Generate sample results.

Review available matching items.

Inspect:

- Document names.
- Email subjects.
- Content previews.
- Source locations.
- Associated metadata.

Explain that sample results provide a subset
of matching content for initial validation.

## Task 12: Perform Advanced Searches Using KeyQL

Use the existing documents and communications
to demonstrate the following search queries.

### Query 1: Search for an Employee ID

```text
"NXG-EMP-10452"
```

Finds indexed content containing the employee ID.

### Query 2: Search for an Employee Name

```text
"Sarah Mitchell"
```

Finds documents and communications mentioning
the employee.

### Query 3: Combine Multiple Conditions

```text
"Sarah Mitchell" AND payroll
```

Finds content mentioning the employee
and payroll information.

### Query 4: Search for Multiple Employees

```text
"NXG-EMP-10452" OR "NXG-EMP-10453"
```

Finds content containing either employee ID.

### Query 5: Search for Word Documents

```text
"Sarah Mitchell" AND filetype:docx
```

Restricts results to matching Word documents.

### Query 6: Search for PDF Documents

```text
"Nexora Global" AND filetype:pdf
```

Finds matching PDF documents.

### Query 7: Search for Email Communications

```text
kind:email AND "NXG-EMP-10452"
```

Finds emails containing the employee ID.

### Query 8: Search Email Subjects

```text
kind:email AND subject:payroll
```

Finds emails with payroll in the subject.

### Query 9: Search Emails with Attachments

```text
kind:email AND hasattachment:true AND "Nexora"
```

Finds relevant emails containing attachments.

### Query 10: Search for a Specific Sender

```text
kind:email AND from:prabhjot@getwings.co
```

Finds emails sent by the designated user.

### Query 11: Search for Confidential Content

```text
"Nexora Global" AND confidential
```

Finds indexed content containing the
organization name and confidentiality keyword.

This searches textual content and does not
directly filter by sensitivity label metadata.

### Query 12: Search for a Specific Document

```text
filename:"Nexora_Employee_Record.docx"
```

Use the actual filename from the previous labs.

### Query 13: Exclude Unrelated Content

```text
"Nexora Global" AND NOT announcement
```

Excludes content containing announcement.

Run selected queries and compare the results.

## Task 13: Explore Sensitive Information Searches

Open the search condition builder.

Explore the Sensitive information type
condition, where available.

Select:

Nexora Global Employee ID

Run the search.

Review matching documents containing the
custom sensitive information type created
during the previous labs.

Explain the difference between:

- Keyword-based content searches.
- Sensitive information type searches.

Results depend on supported workloads,
classification and indexing.

If the custom SIT is unavailable in the
condition builder, continue with KeyQL searches.

## Task 14: Explore Sensitivity Label Searches

Review the Sensitivity label condition,
where available in the search experience.

Select:

Nexora Confidential

Run the search.

Review matching labeled content.

Explain the difference between searching
for the word Confidential and searching
for actual sensitivity label metadata.

Availability and results depend on
supported content types and indexing.

## Task 15: Demonstrate Evidence Preservation

Reuse an existing disposable test document
from the previous labs.

Ensure that the eDiscovery hold has been
successfully applied.

1. Search for the existing document.
2. Verify that the document is discoverable.
3. Delete the document from its original location.
4. Allow time for preservation and indexing.
5. Run the eDiscovery search again.

Expected behavior:

The document remains discoverable through
eDiscovery while it is preserved.

For SharePoint and OneDrive, explore the
Preservation Hold Library.

For Exchange Online, explain the role
of the Recoverable Items folder.

This demonstration is optional.

Existing retention policies and labels may
also preserve the same document independently.

## Task 16: Create a Review Set

Requires premium eDiscovery capabilities.

Navigate to:

Case > Review sets

Select Add review set.

Configure:

| Setting | Value |
|---|---|
| Name | Nexora - Employee Investigation Evidence |

Create the review set.

Explain that a review set contains collected
copies of content for further investigation.

## Task 17: Add Search Results to the Review Set

Navigate to:

Nexora - Employee Records Search

Use the following query:

```text
"NXG-EMP-10452" OR "NXG-EMP-10453"
```

Generate search statistics.

Select Add to review set.

Choose:

Nexora - Employee Investigation Evidence

Review available collection options:

- Indexed items.
- Partially indexed items.
- Document versions.
- Cloud attachments.
- Teams conversation context.

Collect matching indexed items for this lab.

Submit the collection process.

Monitor progress in Process manager.

## Task 18: Review Collected Evidence

Navigate to:

Case > Review sets >
Nexora - Employee Investigation Evidence

Explore the collected documents and emails.

Review available properties:

- File name.
- File type.
- Original location.
- Sender and recipients.
- Email subject.
- Created date.
- Modified date.
- Extracted text.
- Attachments.

Open selected items using the available
document and email viewers.

Explain that reviewing collected copies
does not modify the original documents.

## Task 19: Configure Review Set Tags

Navigate to the review set tagging options.

Create the following tag groups.

### Tag Group 1: Relevance

- Relevant
- Not Relevant
- Requires Further Review

### Tag Group 2: Evidence Classification

- Employee Records
- Payroll Information
- Email Communication
- Onboarding Documents

### Tag Group 3: Confidentiality

- Confidential
- Internal
- Potentially Privileged

Apply appropriate tags to the existing
documents and email communications.

Review set tags are investigation metadata.

They are not sensitivity labels or
retention labels.

## Task 20: Filter Review Set Content

Use the review set condition builder.

Explore filters for:

- Items tagged Relevant.
- Items tagged Confidential.
- Items tagged Employee Records.
- Word documents.
- Email communications.
- Items requiring further review.

Explain how investigators can narrow
the collected evidence before export.

## Task 21: Explore Review Set Analytics

Select Run analytics.

Explore available capabilities:

- Near-duplicate detection.
- Email threading.
- Themes.
- Document grouping.

Review the results generated from the
existing documents and emails.

No additional documents are required.

Some analytics may not produce meaningful
results with a small dataset.

## Task 22: Export Search Results

Navigate to:

Case > Searches >
Nexora - Employee Records Search

Select Export.

Configure:

| Setting | Value |
|---|---|
| Export Name | Nexora - Employee Records Export |
| Items | Matching indexed items |
| Export Type | Items with associated reports |
| Exchange Format | Individual messages or PST |
| SharePoint and OneDrive | Native files |

Submit the export.

Navigate to Exports.

Wait for the export process to complete.

Download and inspect the export package.

Review:

- Exported documents.
- Email communications.
- Metadata reports.
- Export summaries.

## Task 23: Export Reviewed Evidence

Navigate to:

Nexora - Employee Investigation Evidence

Filter the review set using:

Relevance = Relevant

Select Export.

Configure:

| Setting | Value |
|---|---|
| Export Name | Nexora - Reviewed Investigation Evidence |
| Items | Filtered items |
| Export Content | Native files and associated metadata |

Submit and download the export.

Explain the difference between:

- Exporting search results directly.
- Exporting reviewed and classified evidence
  from a review set.

## Task 24: Explore Process Manager

Navigate to:

Case > Process manager

Review processes associated with:

- Search statistics.
- Sample generation.
- Hold deployment.
- Review set collection.
- Analytics.
- Export generation.

Inspect process status, progress,
errors and warnings.

## Task 25: Close the eDiscovery Case

Verify that the investigation is complete.

Navigate to:

Case > Case settings

Select the option to close the case.

Review the warning regarding the release
of associated eDiscovery holds.

Close the synthetic investigation case.

Explain that content may become eligible
for permanent deletion after the hold
is released, unless protected by another
retention policy or hold.

## Important Notes

- eDiscovery does not require a new dataset.
- Creating a case does not automatically
  preserve content.
- Retention policies provide proactive
  information preservation.
- eDiscovery holds provide investigation-
  specific preservation.
- Holds cannot recover permanently deleted
  content from before their application.
- Searches identify matching content.
- Review sets contain collected copies.
- Review set tags classify evidence.
- Advanced analytics require premium features.
- Search and collection results depend on
  indexing and licensing.
- Exported evidence must be securely handled.
- Closing a case releases associated holds.

## References

https://learn.microsoft.com/en-us/purview/edisc-get-started

https://learn.microsoft.com/en-us/purview/edisc-cases-manage

https://learn.microsoft.com/en-us/purview/edisc-hold-create

https://learn.microsoft.com/en-us/purview/edisc-search-query

https://learn.microsoft.com/en-us/purview/edisc-review-set-manage
