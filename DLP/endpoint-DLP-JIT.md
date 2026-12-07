
# Lab: Configure Just-in-Time Protection in Endpoint DLP

## Business Scenario

Nexora Global employees frequently create and modify
documents containing confidential employee information.

The Information Security team wants to prevent employees
from transferring files before Endpoint DLP has completed
classification and policy evaluation.

## Prerequisites

- Onboarded Windows 11 device.
- Functional Endpoint DLP policy.
- Custom SIT: Nexora Global Employee ID.
- Microsoft Edge browser.
- Microsoft Defender antimalware client version
  4.18.23080 or later.

Version 4.18.25080 or later is recommended for
an improved JIT user experience.

## Task 1: Verify Endpoint DLP Configuration

Reuse the existing DLP policy:

Nexora Global - Endpoint Data Protection

Verify the following configuration:

| Setting | Value |
|---|---|
| Location | Devices |
| Policy Mode | Enabled |
| Condition | Nexora Global Employee ID |
| Confidence | High |
| Minimum Instances | 1 |
| Upload to restricted cloud domains | Block |
| Print | Block |
| Copy to clipboard | Block |

Ensure that the policy has synchronized with
the Windows device.

Verify the antimalware client version using PowerShell:

```powershell
Get-MpComputerStatus | Select-Object `
    AMProductVersion, `
    RealTimeProtectionEnabled, `
    BehaviorMonitorEnabled
```

## Task 2: Enable Just-in-Time Protection

Navigate to:

Microsoft Purview > Settings >
Data Loss Prevention > Just-in-time protection

Under Choose which locations to monitor:

Enable Devices.

Restrict the scope to the designated test users.

Configure:

| Setting | Value |
|---|---|
| Devices | Enabled |
| Fallback action in case of failure | Allow users to complete actions |
| Control copying to clipboard | Disabled initially |
| App exclusions | None |
| File extension exclusions | None |
| File path exclusions | None |

Save the configuration.

Allow at least one hour for the JIT settings
to synchronize with the endpoint.

## Task 3: Understand Fallback Actions

Explore the two available fallback actions.

### Allow users to complete actions

If classification fails, the requested activity
is permitted.

### Block users from completing actions

If classification fails, the requested activity
is restricted.

Both settings can temporarily block activities
while classification is pending.

The fallback action determines what happens
when classification fails, not whether JIT
protection is triggered.

## Task 4: Prepare a Newly Created Sensitive File

Run the following PowerShell commands on the VM:

```powershell
New-Item -ItemType Directory `
    -Path "C:\Nexora-JIT-Lab" -Force

@"
NEXORA GLOBAL - CONFIDENTIAL EMPLOYEE RECORD

Employee Name: Sarah Mitchell
Employee ID: NXG-EMP-10452
Department: Human Resources
Annual Salary: USD 86,400
"@ | Set-Content "C:\Nexora-JIT-Lab\Employee_Record.txt"
```

Immediately attempt to upload the newly created
file to Google Drive using Microsoft Edge.

Google Drive must be configured as a restricted
service domain in Endpoint DLP settings.

## Task 5: Observe the JIT User Experience

If classification is still pending, JIT protection
may temporarily restrict the upload.

Observe the following notifications, if displayed:

- Just-in-time protection evaluation in progress.
- Just-in-time protection evaluation complete.

Retry the upload after evaluation completes.

Expected result:

The regular Endpoint DLP policy blocks the upload
because the file contains a valid Nexora employee ID.

If classification completes quickly, the regular
DLP block may appear without a visible JIT notification.

## Task 6: Test a Non-Sensitive File

Create another file:

```powershell
@"
NEXORA GLOBAL - COMPANY ANNOUNCEMENT

The annual employee engagement event will
take place next Friday.

All employees are invited to participate.
"@ | Set-Content "C:\Nexora-JIT-Lab\Announcement.txt"
```

Immediately attempt to upload the file to Google Drive.

Expected behavior:

- JIT may temporarily restrict the upload.
- Classification completes.
- No sensitive information is detected.
- The upload is permitted on completion or retry.

This demonstrates that JIT can temporarily restrict
both sensitive and non-sensitive unclassified files.

## Task 7: Test Stale Classification

Edit the existing Endpoint DLP policy.

Make a meaningful change to the rule, such as
adding a sensitivity label condition using OR logic.

Save the policy and allow it to synchronize.

Attempt to upload a previously classified document.

The previous classification may now be stale
because the DLP policy has changed.

JIT protection can restrict the activity until
the document has been evaluated against the
updated policy.

## Task 8: Configure Clipboard Protection

Navigate to:

Settings > Data Loss Prevention >
Just-in-time protection

Under Additional settings, enable:

Control copying to clipboard

Save the configuration.

Allow the updated settings to synchronize.

Create a new sensitive TXT file and attempt
to copy its contents to the clipboard using
a supported application.

Observe the JIT behavior, if triggered.

## Task 9: Configure JIT File Path Exclusions

Create the following folder:

C:\Nexora-JIT-Excluded

Navigate to:

Settings > Data Loss Prevention >
Just-in-time protection > Additional settings

Under File path exclusions for Windows, add:

C:\Nexora-JIT-Excluded\

Save the configuration.

Create a sensitive employee record inside this folder.

Attempt to upload the document to Google Drive.

Expected behavior:

- JIT protection does not evaluate the excluded path.
- Regular Endpoint DLP classification still applies.
- The regular DLP policy blocks the upload once
  the file is classified.

A JIT exclusion does not disable Endpoint DLP.

## Task 10: Explore Strict Fallback Protection

Return to the JIT protection settings.

Change:

Fallback action in case of failure

To:

Block users from completing actions

Save the configuration.

Explain that if classification fails, the user
cannot complete the restricted activity.

This is a fail-closed configuration.

Do not deliberately disrupt the classification
service to simulate failure.

## Task 11: Investigate JIT Events

Navigate to:

Microsoft Purview > Data Loss Prevention >
Activity explorer

Filter by the test user and Windows device.

Inspect relevant endpoint activity events.

Look for:

| Event Property | Expected Value |
|---|---|
| JIT triggered | True |
| Enforcement mode | Audit or Block |
| Device | Windows test device |
| User | Designated test user |
| File name | Lab testing document |

A JIT event is different from a regular DLP rule match.

JIT protection itself does not generate a
DLPRuleMatch event or a DLP alert.

## Task 12: Clean Up

- Restore the original JIT fallback action.
- Remove the lab-specific file path exclusion.
- Restore the original clipboard settings.
- Restore the previous DLP rule configuration.
- Disable JIT if enabled exclusively for this lab.
- Delete the synthetic testing documents.

Allow time for the restored settings to synchronize.

## References

https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about-jit

https://learn.microsoft.com/en-us/purview/endpoint-dlp-get-started-jit
