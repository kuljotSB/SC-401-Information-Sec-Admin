
# Lab: Implement Document Fingerprinting

## Business Scenario

Nexora Global uses a standardized employee onboarding form to collect personal, employment and banking information.

The Information Security team wants to detect completed copies of this form, regardless of the employee information entered.

## Task 1: Prepare the Document Template

Create a Word document named `Nexora_Employee_Onboarding_Template.docx` with the following content:

---

# NEXORA GLOBAL
## CONFIDENTIAL EMPLOYEE ONBOARDING FORM

### Section A: Personal Information

- Full Legal Name:
- Date of Birth:
- Personal Email Address:
- Contact Number:
- Residential Address:

### Section B: Employment Information

- Employee ID:
- Department:
- Job Designation:
- Employment Start Date:
- Reporting Manager:
- Employment Type:

### Section C: Banking Information

- Bank Name:
- Account Holder Name:
- Bank Account Number:
- Bank Routing Code:

### Section D: Emergency Contact

- Emergency Contact Name:
- Relationship:
- Emergency Contact Number:

### Section E: Employee Declaration

I hereby confirm that the information provided in this form is accurate and complete. I authorize Nexora Global to process this information for employment administration, payroll processing and statutory compliance.

Employee Signature:

Date:

**Classification: Confidential — Human Resources**

---

Save the document without filling in any employee information.

## Task 2: Create a Document Fingerprint SIT

Navigate to:

**Purview > Information Protection > Classifiers > Sensitive info types**

Select **Create fingerprint based SIT**.

| Setting | Value |
|---|---|
| Name | Nexora Employee Onboarding Form |
| Description | Detects standardized employee onboarding forms |
| Fingerprint File | Nexora_Employee_Onboarding_Template.docx |
| Fingerprint Name | Nexora HR Onboarding Template |

Configure the available matching thresholds.

| Confidence | Recommended Match Threshold |
|---|---:|
| High (85) | 90% |
| Medium (75) | 75% |
| Low (65) | 50% |

Review and create the SIT.

## Task 3: Prepare Testing Documents

### Test 1: Completed Onboarding Form

Create a copy of the original template:

`Sarah_Mitchell_Onboarding.docx`

Populate the corresponding fields:

| Field | Value |
|---|---|
| Full Legal Name | Sarah Mitchell |
| Date of Birth | 15 March 1995 |
| Personal Email Address | sarah.mitchell@example.com |
| Contact Number | 202-555-0142 |
| Residential Address | 120 Example Avenue |
| Employee ID | NXG-EMP-10452 |
| Department | Human Resources |
| Job Designation | HR Manager |
| Employment Start Date | 1 December 2026 |
| Reporting Manager | David Clark |
| Employment Type | Full-Time |
| Bank Name | Example National Bank |
| Account Holder Name | Sarah Mitchell |
| Bank Account Number | 000123456789 |
| Bank Routing Code | 000000000 |
| Emergency Contact Name | John Mitchell |
| Relationship | Brother |
| Emergency Contact Number | 202-555-0143 |

Retain all original headings, field names and declaration text.

Expected: High-confidence match.

### Test 2: Modified Onboarding Form

Create `Modified_Onboarding_Form.docx`.

- Copy the original template.
- Remove Section C: Banking Information.
- Remove Section D: Emergency Contact.
- Retain the remaining content.

Expected: Potential partial fingerprint match.

### Test 3: Reformatted Onboarding Form

Create `Reformatted_Onboarding_Form.docx`.

- Copy the original template.
- Change font styles and sizes.
- Change text colours.
- Modify page margins.
- Add a company logo.
- Retain the original text.

Expected: Match, since document fingerprinting primarily evaluates textual content rather than visual formatting.

### Test 4: Unrelated Employee Document

Create `Employee_Announcement.docx`.

```text
NEXORA GLOBAL

EMPLOYEE ANNOUNCEMENT

Sarah Mitchell has joined the Human Resources
department as an HR Manager.

Employee ID: NXG-EMP-10452

Please welcome Sarah to the organization.
```

Expected: No fingerprint match.

## Task 4: Test the Fingerprint SIT

Select the newly created SIT and use the Test option.

Upload the testing documents individually.

| Test Document | Expected Result |
|---|---|
| Original Template | High-confidence match |
| Completed Onboarding Form | Match |
| Modified Onboarding Form | Potential partial match |
| Reformatted Onboarding Form | Match |
| Employee Announcement | No match |

Actual confidence levels depend on the fingerprint matching thresholds and extracted document text.

## Important Notes

- Document fingerprinting converts a document template into a sensitive information type.
- It identifies documents containing matching template text.
- It does not require training datasets or reference databases.
- Multiple document fingerprints can be associated with a single SIT.
- The source template must contain at least 256 characters of text.
- Password-protected documents and image-only documents are unsuitable.
- Matching thresholds determine tolerance for document modifications.
- Document fingerprinting is different from cryptographic file hashing.
- Retain the SIT for subsequent DLP labs.

## References

- [Learn About Document Fingerprinting](https://learn.microsoft.com/en-us/purview/document-fingerprinting)
