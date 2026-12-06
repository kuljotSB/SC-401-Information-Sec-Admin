
# Lab: Create and Use Custom Sensitive Information Types

## 1. Lab Overview

- **Organization:** Nexora Global
- **Platform:** Microsoft Purview
- **Difficulty:** Beginner to Intermediate
- **Estimated Duration:** 15–20 minutes
- **Certification:** SC-401 – Microsoft Information Security Administrator

## 2. Business Scenario

Nexora Global is a multinational technology and consulting company that handles sensitive employee, customer, financial and business information.

The organization assigns a unique employee identification number to every employee. These identifiers are frequently used in HR documents, payroll records, onboarding forms and internal communications.

The Information Security team wants to automatically identify documents containing employee IDs to:

- Classify sensitive employee information.
- Automatically apply sensitivity labels.
- Prevent unauthorized sharing of employee records.
- Monitor sensitive data activities.
- Protect employee information across Microsoft 365 workloads.

Since Nexora Global uses a proprietary employee ID format, the organization must create a custom Sensitive Information Type (SIT) in Microsoft Purview.

## 3. Lab Objectives

By the end of this lab, you will be able to:

- Explore pre-built Sensitive Information Types.
- Create a custom Sensitive Information Type.
- Configure regular expressions as primary elements.
- Configure keyword lists as supporting elements.
- Understand confidence levels and character proximity.
- Test and validate custom Sensitive Information Types.

## 4. Prerequisites

- Access to a Microsoft 365 tenant.
- Microsoft 365 E5 or appropriate Microsoft Purview licensing.
- Access to the Microsoft Purview portal.
- Appropriate permissions to create and manage Sensitive Information Types.
- A text editor such as Notepad or Visual Studio Code.

## 5. Nexora Global Employee ID Format

Nexora Global uses the following employee identification format:

```text
NXG-EMP-10452
```

| Component | Description |
|---|---|
| NXG | Nexora Global company identifier |
| EMP | Employee identifier prefix |
| 10452 | Unique five-digit employee number |

### Sample Employee Records

| Employee Name | Department | Employee ID |
|---|---|---|
| Sarah Mitchell | Human Resources | NXG-EMP-10452 |
| James Anderson | Finance | NXG-EMP-10453 |
| Priya Sharma | IT and Security | NXG-EMP-10454 |
| Michael Chen | Research and Development | NXG-EMP-10455 |
| Emily Wilson | Legal | NXG-EMP-10456 |

> All employee records and identifiers used in this lab are fictional and intended exclusively for educational purposes.

## 6. Task 1: Explore Pre-Built Sensitive Information Types

1. Navigate to the Microsoft Purview portal:
   https://purview.microsoft.com

2. Navigate to:

   **Solutions > Information Protection > Classifiers > Sensitive info types**

3. Explore the available pre-built Sensitive Information Types.

4. Search for the following examples:

   - Credit Card Number
   - U.S. Social Security Number
   - India Aadhaar Number
   - International Banking Account Number (IBAN)

5. Select a pre-built Sensitive Information Type and examine its configuration.

Observe the following components:

- Primary elements
- Supporting elements
- Confidence levels
- Character proximity

## 7. Task 2: Create a Custom Sensitive Information Type

Select **Create sensitive info type**.

Configure the following properties:

| Setting | Value |
|---|---|
| Name | Nexora Global Employee ID |
| Description | Identifies proprietary Nexora Global employee identification numbers present in HR records, payroll documents, onboarding forms and internal business communications. |

Select **Next**.

## 8. Task 3: Configure a High-Confidence Pattern

Select **Create pattern**.

Configure the following settings:

| Setting | Value |
|---|---|
| Confidence level | High confidence |
| Confidence value | 85 |
| Primary element | Regular expression |
| Character proximity | 100 characters |
| Supporting element | Keyword list |
| Additional checks | None |

### 8.1 Configure the Primary Element

Select **Regular expression** as the primary element.

**Regular Expression Name:**

```text
Nexora Employee ID Regex
```

**Regular Expression:**

```regex
\b(NXG-EMP-[0-9]{5})\b
```

### Understanding the Regular Expression

| Component | Description |
|---|---|
| `\b` | Specifies a word boundary |
| `NXG` | Matches the company identifier |
| `-EMP-` | Matches the employee identifier prefix |
| `[0-9]{5}` | Matches exactly five numerical digits |
| `()` | Defines the capturing group |
| `\b` | Specifies the ending word boundary |

### Valid Examples

```text
NXG-EMP-10452
NXG-EMP-10453
NXG-EMP-99999
```

### Invalid Examples

```text
NXG-EMP-1234
NXG-EMP-123456
NXG-EMP-ABCDE
NXG-CUS-10452
```

### 8.2 Configure the Supporting Element

Add a keyword list as supporting evidence.

**Keyword List Name:**

```text
Nexora Employee ID Keywords
```

**Keywords:**

```text
Employee ID
Employee Number
Employee Identifier
Staff ID
Personnel Number
Payroll ID
```

Configure the keywords as case-insensitive matches.

### 8.3 Configure Character Proximity

Set character proximity to:

```text
100
```

Microsoft Purview evaluates whether supporting evidence is present within the configured proximity of the primary element.

### 8.4 High-Confidence Detection Logic

```text
Regular Expression Match
          +
Supporting Keyword Match
          +
Character Proximity Requirement
          =
High Confidence Detection (85)
```

Save the pattern.

## 9. Task 4: Configure a Medium-Confidence Pattern

Create another pattern within the same Sensitive Information Type.

Configure the following settings:

| Setting | Value |
|---|---|
| Confidence level | Medium confidence |
| Confidence value | 75 |
| Primary element | Nexora Employee ID Regex |
| Supporting elements | None |
| Character proximity | 100 characters |
| Additional checks | None |

This pattern detects employee IDs even when supporting keywords are not present.

### Medium-Confidence Detection Logic

```text
Regular Expression Match
          =
Medium Confidence Detection (75)
```

Save the pattern.

## 10. Task 5: Review and Create the Sensitive Information Type

Set the recommended confidence level to **High confidence**.

Review the configuration.

| Pattern | Primary Element | Supporting Evidence | Confidence |
|---|---|---|---|
| Pattern 1 | Regular expression | Keyword list | High (85) |
| Pattern 2 | Regular expression | None | Medium (75) |

Select **Create** to create the Sensitive Information Type.

## 11. Task 6: Prepare Sample Testing Files

Create the following text files on your local machine.

### Test File 1: HR_Record.txt

```text
NEXORA GLOBAL
Human Resources Department

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
Employment Status: Active
```

**Expected Result:** High-confidence detection.

**Reason:** Both the regular expression and supporting keyword are present.

---

### Test File 2: Internal_Reference.txt

```text
NEXORA GLOBAL
Internal Communication

The following reference has been approved:

NXG-EMP-10453

Please proceed with the request.
```

**Expected Result:** Medium-confidence detection.

**Reason:** The regular expression matches, but supporting keywords are absent.

---

### Test File 3: Invalid_Employee_Record.txt

```text
NEXORA GLOBAL
Employee Record

Employee Name: Michael Chen
Employee ID: NXG-EMP-123456
Department: Research and Development
```

**Expected Result:** No detection.

**Reason:** The employee ID contains six digits instead of five.

---

### Test File 4: Payroll_Records.txt

```text
NEXORA GLOBAL
CONFIDENTIAL PAYROLL RECORDS

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Monthly Salary: USD 8500

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Monthly Salary: USD 7200

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Monthly Salary: USD 9100
```

**Expected Result:** Three high-confidence instances.

**Reason:** Three valid employee IDs are present with supporting keywords.

---

### Test File 5: Proximity_Test.txt

```text
Employee ID

This document contains general organizational information
intended for internal administrative use. All departmental
records must be reviewed and approved before being
transferred to the central administrative repository.

NXG-EMP-10455
```

**Expected Result:** Medium-confidence detection.

**Reason:** The supporting keyword is outside the configured 100-character proximity.

---

### Test File 6: Keyword_Only.txt

```text
NEXORA GLOBAL
Human Resources Department

Employee ID:
Employee Number:
Staff ID:

The employee identification number has not yet been assigned.
```

**Expected Result:** No detection.

**Reason:** Supporting keywords are present, but the mandatory primary element is absent.

## 12. Task 7: Test the Custom Sensitive Information Type

1. Navigate to the Microsoft Purview portal.
2. Navigate to **Information Protection > Classifiers > Sensitive info types**.
3. Search for **Nexora Global Employee ID**.
4. Select the Sensitive Information Type.
5. Select **Test**.
6. Upload one of the sample text files.
7. Run the test.
8. Review the classification results.
9. Repeat the process for the remaining files.

### Expected Testing Results

| Test File | Expected Instances | Expected Confidence |
|---|---:|---|
| HR_Record.txt | 1 | High (85) |
| Internal_Reference.txt | 1 | Medium (75) |
| Invalid_Employee_Record.txt | 0 | No match |
| Payroll_Records.txt | 3 | High (85) |
| Proximity_Test.txt | 1 | Medium (75) |
| Keyword_Only.txt | 0 | No match |

> These results represent the expected behavior based on the configured patterns. Validate the actual results in your Microsoft Purview tenant.

## 13. Understanding Confidence Levels

Microsoft Purview supports three standard confidence levels.

| Confidence Level | Value | Description |
|---|---:|---|
| Low | 65 | Lower strength of matching evidence |
| Medium | 75 | Moderate strength of matching evidence |
| High | 85 | Higher strength of matching evidence |

Confidence levels represent the strength of evidence used for classification. They are not statistically calculated probabilities.

Higher confidence requirements generally help reduce false positives, while lower confidence requirements can help detect a broader range of sensitive information.

## 14. Key Concepts

### Primary Element

The mandatory element used to identify sensitive information.

Examples:

- Regular expressions
- Keywords
- Keyword dictionaries
- Built-in functions

### Supporting Element

Additional contextual evidence used to strengthen the classification.

### Character Proximity

Defines the character window within which supporting evidence is evaluated relative to the primary element.

### Confidence Level

Represents the strength of evidence supporting the classification.

### Instance Count

Represents the number of detected sensitive information instances.

### False Positive

Occurs when non-sensitive information is incorrectly classified as sensitive information.

### False Negative

Occurs when sensitive information is not detected by the classification mechanism.

## 15. Business Applications at Nexora Global

The custom Sensitive Information Type created in this lab can be reused across multiple Microsoft Purview solutions.

| Microsoft Purview Capability | Business Application |
|---|---|
| Information Protection | Identify sensitive employee documents |
| Auto-Labelling | Automatically label confidential HR records |
| Data Loss Prevention | Prevent unauthorized sharing of employee IDs |
| Endpoint DLP | Restrict sensitive data transfers to removable devices |
| Insider Risk Management | Identify risky activities involving employee records |
| Data Security for AI | Support sensitive data detection in applicable AI security scenarios |
| Data Explorer | Discover classified employee information |

## 16. Resource Cleanup

Do not delete the custom Sensitive Information Type created in this lab.

The **Nexora Global Employee ID** Sensitive Information Type will be reused in subsequent labs involving:

- Sensitivity labels
- Auto-labelling policies
- Data Loss Prevention
- Endpoint Data Loss Prevention
- Insider Risk Management
- AI security

## 17. Lab Summary

In this lab, you:

- Explored pre-built Sensitive Information Types.
- Created a custom Sensitive Information Type for Nexora Global.
- Configured a regular expression as the primary element.
- Configured a keyword list as supporting evidence.
- Implemented high and medium-confidence patterns.
- Configured character proximity.
- Tested sensitive information detection using synthetic employee records.

The custom Sensitive Information Type establishes the foundation for implementing information protection and data loss prevention across Nexora Global.

## 18. References

- [Learn about Sensitive Information Types](https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about)
- [Create a Custom Sensitive Information Type](https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type)
- [Microsoft Purview Portal](https://purview.microsoft.com)
