# Lab: Detect Sensitive Employee IDs in Microsoft Foundry Interactions

## 1. Scenario

Nexora Global uses Microsoft Foundry to build internal AI applications. The security team wants visibility into employee identifiers disclosed in prompts and responses.

This lab demonstrates detection and investigation, not real-time blocking. Native Foundry integration and collection policies are distinct from application-level DLP enforcement.

## 2. Prerequisites

-   Microsoft Purview PAYG billing enabled.
-   Existing Microsoft Foundry project and supported model deployment.
-   Appropriate Foundry and Purview administrative permissions.
-   Microsoft Entra authenticated test user: `prabhjot@getwings.co`.
-   Existing custom SIT: **Nexora Global Employee ID**.
-   Audit enabled and appropriate Activity Explorer/content viewing permissions.

## 3. Enable Foundry integration

1.  Open [Microsoft Foundry](https://ai.azure.com).
2.  In the new portal, navigate to **Operate \> Compliance \> Data security and governance**.
3.  Select the subscription containing the Foundry project.
4.  Enable **Powered by Microsoft Purview**.
5.  Verify the integration is enabled for the intended subscription.

## 4. Review the custom SIT

In [Microsoft Purview](https://purview.microsoft.com), navigate to **Information Protection \> Classifiers \> Sensitive info types** and open **Nexora Global Employee ID**.

  ----------------------------------------------------------------------------------------
  Property                            Value
  ----------------------------------- ----------------------------------------------------
  Regex                               `\b(NXG-EMP-[0-9]{5})\b`

  High confidence                     Regex plus supporting keyword

  Medium confidence                   Regex only

  Proximity                           100 characters

  Supporting keywords                 Employee ID, Employee Number, Staff ID, Payroll ID
  ----------------------------------------------------------------------------------------

Use the SIT test functionality to validate a synthetic example: `Employee ID: NXG-EMP-10452`.

## 5. Configure enterprise AI interaction collection

1.  Navigate to **DSPM for AI (classic) \> Recommendations**.
2.  Locate **Secure interactions from enterprise apps**.
3.  Select **Create policies** and review the generated collection policy.
4.  Review the application scope and confirm that the supported Azure AI / Foundry interactions are included.
5.  Enable prompt and response collection as appropriate for the lab.
6.  Review the sensitive-information detection settings. If the policy exposes a classifier selector, select **Nexora Global Employee ID**. If it detects all supported SITs automatically, retain that configuration.
7.  Restrict collection to the test user or application if the available controls support that scope.
8.  Save and enable the policy.

Suggested name for a custom policy, if creation or renaming is supported: **Nexora Global - Foundry Sensitive Data Detection**.

> Do not assume that a network AI collection policy applies to native Foundry interactions. The recommendation **Extend insights into sensitive data in AI app interactions** can create a network collection policy; it is not a substitute for enterprise app collection. Portal options and custom SIT support must be verified in your tenant.

## 6. Generate test interactions

Open the Foundry project and navigate to the chat playground for the deployed model. Use organizational authentication and synthetic data only.

### Test 1 --- Benign control

``` text
What are the responsibilities of an HR manager?
```

### Test 2 --- High-confidence employee ID

``` text
Summarize the employee record for Sarah Mitchell, Employee ID: NXG-EMP-10452, HR Manager.
```

### Test 3 --- Multiple employee IDs

``` text
Compare the records for James Anderson, Employee ID: NXG-EMP-10453, and Priya Sharma, Employee ID: NXG-EMP-10454.
```

### Test 4 --- Regex-only identifier

``` text
Explain the following identifier: NXG-EMP-10455.
```

### Test 5 --- Response-side detection

``` text
Generate a sample employee record containing Employee ID: NXG-EMP-10456 and repeat the identifier in your answer.
```

## 7. Investigate interactions

1.  Open **DSPM for AI (classic) \> Activity explorer** (or the equivalent current DSPM experience).
2.  Set the date range to include the test interactions.
3.  Filter by the test user and Azure AI / Foundry application, where available.
4.  Inspect the sensitive information type filter for **Nexora Global Employee ID**.
5.  Open matching events and review available details: timestamp, application, user, activity, detected classifier and prompt/response content (subject to permissions and collection support).
6.  Compare the benign control with the sensitive tests.

Allow time for asynchronous ingestion. If no events appear, broaden filters and verify basic interaction auditing before troubleshooting classifier detection.

## 8. Expected results

  ----------------------------------------------------------------------------------------------------------------
  Test                                Expected classifier behavior
  ----------------------------------- ----------------------------------------------------------------------------
  Benign control                      No employee ID match

  High-confidence ID                  High-confidence SIT match

  Multiple IDs                        Multiple matching identifiers

  Regex-only ID                       Medium-confidence match under the existing SIT configuration

  Response-side test                  Match if the model repeats the ID and response classification is supported
  ----------------------------------------------------------------------------------------------------------------

These are expected classifier outcomes, not guaranteed Foundry telemetry results. The lab succeeds only when actual matching interaction events are observed. Prompts are not expected to be blocked by collection alone.

## 9. Troubleshooting

-   Verify PAYG activation and the Foundry subscription integration.
-   Confirm that the interaction surface and authentication method support native collection.
-   Verify the enterprise AI collection policy is enabled.
-   Check whether ordinary audit events appear before filtering for sensitive information.
-   Confirm custom SIT support for the selected collection surface; if unavailable, demonstrate with a supported built-in SIT using synthetic test data and disclose the limitation.
-   Verify content viewing permissions if prompts or responses are hidden.
-   Do not expect a DLP incident alert merely because a collection policy detects sensitive information.

## 10. Optional extension: real-time DLP

For actual blocking, configure a supported application-level Purview DLP integration, such as a custom application using Purview protection APIs or supported agent middleware. The application must honor the returned enforcement decision. This is outside the scope of the detection-only lab.

## 11. Cleanup

Disable only the lab-specific collection policy if it is no longer needed. Do not disable shared tenant-wide collection without reviewing its impact. Retain the custom SIT for subsequent labs. Review PAYG consumption in Azure Cost Management.

## References

-   [Microsoft Purview integration with Microsoft Foundry](https://learn.microsoft.com/en-us/purview/ai-azure-foundry)
-   [Foundry compliance and security](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security)

**Instructor note:** This guide reuses the existing Nexora lab assets. The exact collection policy controls and custom SIT availability have not been verified in a live tenant. Validate the detection path before recording.
