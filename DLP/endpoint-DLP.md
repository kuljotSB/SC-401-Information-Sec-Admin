
# Lab: Configure and Test Endpoint DLP

## Business Scenario

Nexora Global employees regularly access confidential
employee records on their corporate Windows devices.

The Information Security team wants to prevent sensitive
information from being transferred to removable storage,
personal cloud storage and unauthorized applications.

## Prerequisites

- Microsoft Purview Endpoint DLP licensing.
- Windows 11 test device.
- Microsoft 365 licensed test user.
- Appropriate Purview administrative permissions.
- Custom SIT: Nexora Global Employee ID.
- Microsoft Edge browser.
- USB storage device (optional).

## Task 1: Enable Device Onboarding

Navigate to:

Microsoft Purview > Settings > Device onboarding > Devices

Enable device onboarding if not already enabled.

Navigate to:

Device onboarding > Onboarding

Configure:

| Setting | Value |
|---|---|
| Operating System | Windows 10 and Windows 11 |
| Deployment Method | Local script |

Download and extract the onboarding package.

Run the onboarding script as Administrator
on the Windows test device.

If the device is already onboarded through Microsoft
Defender for Endpoint, additional onboarding is
generally not required.

## Task 2: Verify Device Onboarding

Navigate to:

Microsoft Purview > Settings > Device onboarding > Devices

Verify that the Windows device appears in the inventory.

Review:

- Device name.
- Operating system.
- Onboarding status.
- Configuration status.
- Last seen.

Optionally, run the following PowerShell commands
as Administrator on the Windows device:

```powershell
Get-Service Sense

Get-MpComputerStatus
```

Check the onboarding state:

```powershell
Get-ItemProperty `
  -Path "HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status" `
  -Name OnboardingState
```

Expected onboarding state: 1

Ensure the device is reporting to Microsoft Purview
before proceeding.

## Task 3: Configure Endpoint DLP Settings

Navigate to:

Microsoft Purview > Settings >
Data Loss Prevention > Endpoint DLP settings

### Browser and Domain Restrictions to Sensitive Data

Expand Service domains.

Configure the service domain list in Block mode.

Add the following domains:

- drive.google.com
- mail.google.com
- www.dropbox.com
- *.box.com

These domains will be subject to the restrictions
configured in the Endpoint DLP policy.

Use Microsoft Edge for testing.

Google Chrome and Mozilla Firefox require the
appropriate Microsoft Purview browser extension
for supported browser-based enforcement.

### Always Audit File Activity for Devices

Enable this setting if you want to demonstrate
general endpoint file activity monitoring.

Save the configuration.

## Task 4: Create an Endpoint DLP Policy

Navigate to:

Microsoft Purview > Solutions >
Data Loss Prevention > Policies > Create policy

Configure:

| Setting | Value |
|---|---|
| Information to Protect | Enterprise applications & devices |
| Category | Custom |
| Template | Custom policy |
| Policy Name | Nexora Global - Endpoint Data Protection |
| Admin Units | Full directory |
| Description | Prevent unauthorized transfer of confidential employee records from corporate devices |

## Task 5: Configure Policy Locations

Enable only the Devices location.

| Location | Status |
|---|---|
| Exchange Online | Disabled |
| SharePoint Online | Disabled |
| OneDrive Accounts | Disabled |
| Teams | Disabled |
| Devices | Enabled |
| Microsoft 365 Copilot | Disabled |

Scope the policy to the designated test user
and test device or device group.

## Task 6: Configure an Advanced DLP Rule

Select Create or customize advanced DLP rules.

Create a new rule.

| Setting | Value |
|---|---|
| Rule Name | Prevent Endpoint Employee Data Leakage |
| Description | Restrict unauthorized transfer of sensitive employee records |

### Conditions

Select Content contains.

| Setting | Value |
|---|---|
| Sensitive Information Type | Nexora Global Employee ID |
| Confidence Level | High |
| Minimum Instance Count | 1 |
| Maximum Instance Count | Any |

No external sharing condition is required.

### Actions

Select:

Audit or restrict activities on devices

Configure the following activities:

| Activity | Action |
|---|---|
| Upload to a restricted cloud service domain or access from an unallowed browser | Block |
| Copy to clipboard | Block |
| Copy to a removable USB device | Block |
| Copy to a network share | Block |
| Print | Block with override |
| Copy or move using unallowed Bluetooth app | Audit only |
| Copy or move using RDP | Audit only |

Under File activities for all apps, select:

Apply restrictions to specific activities

Leave restricted app activities unconfigured
for the initial demonstration.

### User Notifications

Enable user notifications.

Enable endpoint policy tip notifications.

Configure the notification:

Title:

Nexora Global Data Protection

Message:

This document contains confidential employee
information. The requested activity is restricted
by the organizational data protection policy.

Contact the Information Security team if you
require an exception.

### Incident Reports

| Setting | Value |
|---|---|
| Severity | High |
| Send alerts to administrators | Enabled |
| Alert Frequency | Every matching activity |

Save the rule.

## Task 7: Deploy the Endpoint DLP Policy

Initially select:

Run the policy in simulation mode

Review matching activities before enforcement.

After reviewing the simulation results,
edit the policy and select:

Turn the policy on immediately

Allow time for the policy to synchronize
with the Windows device.

## Task 8: Prepare Testing Documents

Create a local folder:

C:\Nexora-DLP-Lab

Create the following Word documents.

### Document 1: Employee_Record.docx

NEXORA GLOBAL - EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Designation: HR Manager
Annual Salary: USD 86,400

### Document 2: Payroll_Record.docx

NEXORA GLOBAL - PAYROLL RECORD

Employee Name: James Anderson
Employee ID: NXG-EMP-10453
Department: Finance
Monthly Salary: USD 8,500

### Document 3: Company_Announcement.docx

NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will take
place next Friday.

All employees are invited to participate.

### Document 4: Invalid_Employee_Record.docx

Employee Name: Michael Chen
Employee ID: NXG-EMP-123
Department: Research

Save all documents locally.

Do not manually apply sensitivity labels.

This ensures the demonstration is based on
content inspection using the custom SIT.

## Task 9: Test USB Storage Restrictions

Connect a removable USB storage device.

Attempt to copy Employee_Record.docx
to the USB device using File Explorer.

Expected result:

- File transfer is blocked.
- Endpoint DLP notification is displayed.
- DLP activity is recorded.

Repeat using Company_Announcement.docx.

Expected result:

- File transfer is permitted.

## Task 10: Test Clipboard Restrictions

Open Employee_Record.docx in Microsoft Word.

Select and copy the sensitive employee information.

Attempt to paste the information into Notepad.

Expected result:

- Clipboard transfer is restricted.
- Endpoint DLP notification is displayed.

Repeat using Company_Announcement.docx.

Expected result:

- Clipboard transfer is permitted.

Copying within the same Microsoft Office application
can remain permitted by design.

## Task 11: Test Printing Restrictions

Open Employee_Record.docx in Microsoft Word.

Attempt to print the document.

Expected result:

- Printing is initially restricted.
- The user receives an override option.

Select the override option and provide a
business justification, if prompted:

Required for an authorized internal HR audit.

Retry printing if necessary.

Expected result:

- Printing is permitted after the override.
- The override activity is recorded.

## Task 12: Test Cloud Upload Restrictions

Open Microsoft Edge.

Navigate to:

https://drive.google.com

Sign in using a test Google account.

Attempt to upload Employee_Record.docx.

Expected result:

- Upload is blocked.
- Endpoint DLP notification is displayed.

Attempt to upload Company_Announcement.docx.

Expected result:

- Upload is permitted.

Optionally repeat the demonstration with
Gmail, Dropbox or Box.

A Defender for Cloud Apps connector is not
required for this browser-based restriction.

## Task 13: Test Network Share Restrictions

Optional: Create a network share on another
Windows device or server.

Example:

\\NEXORA-SERVER\SharedFiles

Attempt to copy Employee_Record.docx
to the network share.

Expected result:

- File transfer is blocked.

Repeat using Company_Announcement.docx.

Expected result:

- File transfer is permitted.

## Task 14: Configure Restricted Applications

Navigate to:

Microsoft Purview > Settings >
Data Loss Prevention > Endpoint DLP settings

Expand Restricted apps and app groups.

Add the following restricted application:

| Setting | Value |
|---|---|
| Application Name | Notepad |
| Executable Name | notepad.exe |

Save the configuration.

Edit the existing Endpoint DLP rule.

Under Restricted app activities, configure:

| Setting | Value |
|---|---|
| Access by restricted apps | Block |

Save the policy.

Create a local TXT file named:

Sensitive_Employee_Record.txt

Contents:

Employee Name: Priya Sharma
Employee ID: NXG-EMP-10454
Department: Security

Attempt to open the file using Notepad.

Expected result:

- Access is blocked once the file is classified.
- Endpoint DLP notification is displayed.

Use a supported application to create the test file
before attempting access through Notepad.

## Task 15: Configure an Authorized USB Device Group

Optional advanced configuration.

Navigate to:

Endpoint DLP settings > Removable USB device groups

Create a group:

Nexora Approved USB Devices

Add the authorized USB device using its
available hardware identifiers.

Edit the Endpoint DLP policy.

Configure the removable USB device activity
to use the authorized device group.

| USB Device | Action |
|---|---|
| Nexora Approved USB Devices | Allow |
| Other removable USB devices | Block |

Test copying a sensitive document to both
an authorized and unauthorized USB device.

## Task 16: Investigate Endpoint Activities

Navigate to:

Microsoft Purview > Data Loss Prevention >
Activity explorer

Filter using:

- Location: Devices.
- DLP policy: Nexora Global - Endpoint Data Protection.
- User: Test user.
- Device name: Windows test device.

Review the recorded activities:

- Copy to removable media.
- Copy to clipboard.
- Print.
- File upload.
- Copy to network share.
- Restricted application access.

Inspect:

- File name.
- User identity.
- Device name.
- Matched sensitive information.
- DLP rule.
- Enforcement action.
- Override justification, where available.

## Task 17: Investigate DLP Alerts

Navigate to:

Microsoft Purview > Data Loss Prevention > Alerts

Open the generated Endpoint DLP alerts.

Review:

- Alert severity.
- Affected user.
- Affected device.
- Matched policy and rule.
- Sensitive information detected.
- Activity performed.
- Enforcement result.

Optionally investigate the alerts in
Microsoft Defender XDR, if surfaced there.

## Task 18: Clean Up

- Disable the lab-specific Endpoint DLP policy.
- Remove the lab-specific restricted application.
- Remove the lab-specific USB device group.
- Restore the original service domain settings.
- Delete synthetic testing documents.
- Retain device onboarding for future labs.

## Important Notes

- Endpoint DLP protects supported files on onboarded devices.
- Endpoint DLP does not require the Information Protection client.
- Endpoint DLP can classify files without sensitivity labels.
- Device onboarding alone does not configure DLP enforcement.
- Endpoint DLP settings define reusable restrictions and groups.
- DLP policies determine the enforcement actions.
- Block with override permits authorized user exceptions.
- Browser upload restrictions do not require SaaS API connectors.
- Clipboard restrictions and browser paste restrictions are
  separate Endpoint DLP activities.
- Policy synchronization and alert generation are asynchronous.

## References

https://learn.microsoft.com/en-us/purview/endpoint-dlp-getting-started

https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about

https://learn.microsoft.com/en-us/purview/dlp-configure-endpoint-settings

https://learn.microsoft.com/en-us/purview/dlp-policy-reference
