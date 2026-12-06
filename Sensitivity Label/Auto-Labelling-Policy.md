
# Lab: Create an Auto-Labelling Policy

## Business Scenario

Nexora Global wants to automatically classify documents and emails containing employee identifiers without relying on employees to manually apply sensitivity labels.

The Information Security team will implement a service-side auto-labelling policy using Microsoft Purview.

## Prerequisites

- Microsoft 365 E5 or appropriate Purview licensing.
- Sensitivity Label: `Nexora Confidential`
- Custom SIT: `Nexora Global Employee ID`
- SharePoint site: `Nexora Global HR`
- Sensitivity label support enabled for SharePoint and OneDrive.

Disable default and mandatory labelling from the previous lab to isolate automatic labelling behaviour.

## Task 1: Create an Auto-Labelling Policy

Navigate to:

**Purview > Information Protection > Auto-labelling policies > Create auto-labelling policy**

| Setting | Value |
|---|---|
| Template | Custom |
| Policy Name | Nexora Global - Employee Records Auto-Labelling |
| Description | Automatically labels content containing Nexora employee identifiers. |

## Task 2: Configure Policy Locations

| Location | Configuration |
|---|---|
| Exchange | Selected lab users |
| SharePoint | Nexora Global HR site |
| OneDrive | Selected lab users |

Select common rules for all locations.

## Task 3: Configure the Auto-Labelling Rule

| Setting | Value |
|---|---|
| Rule Name | Detect Nexora Employee IDs |
| Condition | Content contains sensitive information |
| Sensitive Information Type | Nexora Global Employee ID |
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

## Task 4: Select the Sensitivity Label

| Setting | Value |
|---|---|
| Sensitivity Label | Nexora Confidential |
| Replace Manually Applied Labels | Disabled, where available |

Review the policy and run it in simulation mode.

## Task 5: Prepare Testing Documents

Create the following unlabelled Word documents and upload them to the Nexora Global HR SharePoint site.

### Document 1: Employee_Record.docx

```text
NEXORA GLOBAL
EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
```

Expected: Match.

### Document 2: Multiple_Employee_Records.docx

```text
NEXORA GLOBAL
EMPLOYEE DIRECTORY

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security
```

Expected: Match.

### Document 3: Invalid_Employee_Record.docx

```text
NEXORA GLOBAL

Employee Name: Michael Chen
Employee ID: NXG-EMP-123456
Department: Research
```

Expected: No match.

### Document 4: Employee_Announcement.docx

```text
NEXORA GLOBAL

The Human Resources department will conduct
an employee engagement session next Monday.

All employees are encouraged to participate.
```

Expected: No match.

### Document 5: Nonexistent_Employee.docx

```text
NEXORA GLOBAL

Employee Name: Robert Williams
Employee ID: NXG-EMP-99999
Department: Finance
```

Expected: Match, because the custom SIT validates the pattern rather than the existence of the employee record.

## Task 6: Review Simulation Results

Navigate to:

**Information Protection > Auto-labelling policies**

Select the created policy and review:

- Simulation status.
- Matched items.
- Matched locations.
- Sensitive information detected.
- Potential false positives.

| Document | Expected Match |
|---|---|
| Employee_Record.docx | Yes |
| Multiple_Employee_Records.docx | Yes |
| Invalid_Employee_Record.docx | No |
| Employee_Announcement.docx | No |
| Nonexistent_Employee.docx | Yes |

Simulation mode identifies matching content without applying the sensitivity label.

## Task 7: Enable the Auto-Labelling Policy

After reviewing the simulation results:

- Turn on the auto-labelling policy.
- Allow time for policy processing.
- Navigate to the SharePoint document library.
- Verify the Sensitivity column.
- Open matching documents and verify the applied label.

Expected label: `Nexora Confidential`

## Task 8: Test Automatic Labelling in Exchange

Send the following unlabelled email to a lab user.

```text
Subject: Employee Onboarding Details

Hi Team,

Please process the following employee record.

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources

Regards,
Nexora Global HR
```

Expected: Nexora Confidential is applied during email processing when the message meets the policy conditions.

## Task 9: Improve Classification Using EDM (Optional)

Edit the auto-labelling rule.

Replace:

`Nexora Global Employee ID`

With:

`Nexora Global Employee Records EDM`

Configure the appropriate confidence level based on the EDM patterns created earlier.

Rerun the simulation.

Verify that `NXG-EMP-99999` no longer matches because it does not exist in the reference dataset.

## Important Notes

- Service-side auto-labelling does not require user interaction.
- SharePoint and OneDrive policies can evaluate existing and newly added supported files.
- Exchange policies evaluate emails in transit.
- Simulation mode does not apply labels.
- Simulation and automatic labelling are asynchronous and can take time.
- Manually applied labels are generally preserved by default.
- Label priority influences replacement of automatically applied labels.
- Service-side auto-labelling does not apply content markings to existing SharePoint and OneDrive files.
- Retain the policy for subsequent information protection labs.

## References

- [Apply a Sensitivity Label Automatically](https://learn.microsoft.com/en-us/purview/apply-sensitivity-label-automatically)
