
# Lab: Create Custom Trainable Classifiers

## Business Scenario

Nexora Global wants to identify confidential commercial proposals containing client requirements, pricing strategies, project deliverables and commercial terms.

Since these documents do not follow a fixed pattern, the Information Security team will implement a custom trainable classifier.

## Prerequisites

- Microsoft 365 E5 or appropriate Purview licensing.
- Compliance Administrator or Security Administrator role.
- Access to a SharePoint site.
- Python 3 for generating synthetic training documents.

## Task 1: Prepare Training Data

| Dataset | Minimum Samples | Maximum Samples |
|---|---:|---:|
| Positive samples | 50 | 500 |
| Negative samples | 150 | 1500 |

### Positive Samples

Documents that the classifier should identify:

- Commercial proposals
- Consulting service proposals
- Project quotations
- Client engagement proposals
- Commercial bids

### Negative Samples

Documents that the classifier should ignore:

- Employee onboarding documents
- IT support records
- Meeting minutes
- Company announcements
- Training materials
- Travel policies

## Task 2: Generate Sample Documents

Save the following script as `generate_training_data.py`.

```python
import random
from pathlib import Path

random.seed(42)

base = Path("NexoraTrainingData")

positive = base / "Positive"
negative = base / "Negative"

positive.mkdir(parents=True, exist_ok=True)
negative.mkdir(parents=True, exist_ok=True)

clients = [
    "Vertex Industries",
    "BluePeak Technologies",
    "Orion Financial Services",
    "Apex Manufacturing",
    "Nova Healthcare",
    "Summit Retail",
    "Horizon Logistics",
    "Evergreen Energy"
]

services = [
    "Cloud Migration",
    "Cybersecurity Assessment",
    "Data Analytics Implementation",
    "AI Transformation",
    "ERP Modernization",
    "Digital Workplace Deployment",
    "Data Governance Consulting",
    "Infrastructure Modernization"
]

deliverables = [
    "Architecture assessment and implementation roadmap",
    "Solution design and production deployment",
    "Security assessment and remediation plan",
    "Platform configuration and knowledge transfer",
    "Technical documentation and operational support"
]

positive_templates = [
    """Commercial engagement for {client}

Nexora Global recommends a {service} engagement.
The estimated contract value is USD {price:,}.
Delivery is expected within {weeks} weeks.
The scope includes {deliverable}.
Payment will be linked to agreed project milestones.
The offer remains valid for 30 days.""",

    """Statement of proposed services

Prepared for {client} by Nexora Global.

Our consulting team will deliver {service}.
The proposed professional fees total USD {price:,}.
Key outcomes include {deliverable}.
The engagement duration is {weeks} weeks.
Commercial terms are subject to client approval.""",

    """Response to client requirements

Following discussions with {client}, we recommend
a tailored {service} solution.

Estimated investment: USD {price:,}.
Implementation schedule: {weeks} weeks.
Expected outputs: {deliverable}.
Any additional scope requires commercial approval.""",

    """Project quotation

Customer: {client}
Engagement: {service}

The quoted service fee is USD {price:,}.
Nexora Global will provide {deliverable}.
The delivery period is approximately {weeks} weeks.
Final acceptance is subject to the agreed statement
of work and payment conditions.""",

    """Consulting bid submission

Nexora Global submits its proposed approach to
{client} for {service}.

Our team anticipates completing the engagement
within {weeks} weeks at a cost of USD {price:,}.
The scope covers {deliverable}.
Resource allocation and contractual milestones
will be finalized during commercial negotiations."""
]

for i in range(1, 51):

    content = random.choice(positive_templates).format(
        client=random.choice(clients),
        service=random.choice(services),
        price=random.randint(25, 250) * 1000,
        weeks=random.randint(4, 24),
        deliverable=random.choice(deliverables)
    )

    (positive / f"Proposal_{i:03}.txt").write_text(
        content, encoding="utf-8"
    )

negative_templates = [
    """Employee Onboarding

Department: {department}

New employees must complete identity verification,
security awareness training and account registration.
Managers should schedule an introductory meeting
and review internal workplace procedures.""",

    """IT Support Record

Department: {department}

The support team investigated a workstation issue.
The affected application was restarted and updated.
Users should report recurring incidents through
the internal service desk.""",

    """Internal Meeting Minutes

Department: {department}

The team reviewed operational priorities, resource
availability and outstanding administrative tasks.
Action items will be reviewed at the next meeting.""",

    """Company Announcement

Department: {department}

Employees are invited to attend the upcoming
organizational town hall. Leadership will discuss
workplace initiatives and departmental achievements.""",

    """Employee Training Guide

Department: {department}

Participants must complete the assigned learning
modules and submit the knowledge assessment.
Training completion will be recorded by HR.""",

    """Travel Policy

Department: {department}

Employees must obtain managerial approval before
booking business travel. Expense receipts must be
submitted through the reimbursement system.""",

    """Project Status Update

Department: {department}

The implementation team completed system testing.
Outstanding defects are being reviewed.
The next milestone is operational readiness.
Technical documentation is being updated.""",

    """Internal Expense Report

Department: {department}

The department recorded USD {amount:,} in operational
expenses. Receipts have been submitted to Finance
for reconciliation and reimbursement approval.""",

    """Client Support Summary

Customer: {client}

The support team resolved reported application
issues. Service availability has been restored.
The incident is closed and monitoring will continue.""",

    """Internal Budget Review

Department: {department}

The annual departmental budget is USD {amount:,}.
Management reviewed expenditure, staffing and
resource allocation for the upcoming quarter."""
]

departments = [
    "Human Resources",
    "Finance",
    "Engineering",
    "Legal",
    "Sales",
    "Operations",
    "Security",
    "Marketing"
]

for i in range(1, 151):

    content = random.choice(negative_templates).format(
        department=random.choice(departments),
        client=random.choice(clients),
        amount=random.randint(10, 300) * 1000
    )

    content += f"\nInternal reference: NXG-DOC-{i:04}"

    (negative / f"Document_{i:03}.txt").write_text(
        content, encoding="utf-8"
    )

print("Training data generated successfully.")
print("Positive samples:", len(list(positive.glob("*.txt"))))
print("Negative samples:", len(list(negative.glob("*.txt"))))
```

Execute:

```bash
python generate_training_data.py
```

Expected directory structure:

```text
NexoraTrainingData/
├── Positive/
│   ├── Proposal_001.txt
│   ├── ...
│   └── Proposal_050.txt
└── Negative/
    ├── Document_001.txt
    ├── ...
    └── Document_150.txt
```

> These are synthetic demonstration samples. Expand their content, vocabulary and structural diversity if training accuracy is insufficient.

## Task 3: Prepare SharePoint

Create a SharePoint communication site.

| Setting | Value |
|---|---|
| Site Name | Nexora Global Sales |
| Document Library | Documents |
| Folder 1 | Positive |
| Folder 2 | Negative |

Upload the generated documents into their respective folders.

Allow at least one hour for newly created SharePoint locations to be indexed.

## Task 4: Explore Pre-Built Trainable Classifiers

Navigate to:

**Purview > Data Loss Prevention > Data Classification > Classifiers > Trainable classifiers**

Explore available pretrained classifiers:

- Business Plan
- Financial Statement
- Intellectual Property
- Quotation
- Non-Disclosure Agreement
- Software Product Development Files

Observe their Ready to use status.

## Task 5: Create a Custom Trainable Classifier

Select **Create trainable classifier**.

| Setting | Value |
|---|---|
| Name | Nexora Commercial Proposals |
| Description | Identifies client proposals containing proposed services, pricing, deliverables and commercial terms. |
| Positive Samples | SharePoint > Documents > Positive |
| Negative Samples | SharePoint > Documents > Negative |

Review and create the classifier.

## Task 6: Train and Review the Classifier

Monitor the classifier status.

```text
Seed Data Collection
        |
        v
Model Training
        |
        v
Prediction and Testing
        |
        v
Review Results
        |
        v
Publish Classifier
```

Review the prediction results and provide feedback where available.

| Actual Document | Prediction | Classification |
|---|---|---|
| Commercial Proposal | Match | True Positive |
| Commercial Proposal | No Match | False Negative |
| Employee Handbook | Match | False Positive |
| Employee Handbook | No Match | True Negative |

Training and automated testing can take up to 24 hours in the newer preview experience. Older workflows may take longer.

## Task 7: Publish the Classifier

Once training and testing are complete:

- Review the classification accuracy.
- Validate the prediction results.
- Select **Publish for use**.

The classifier can now be selected in supported Microsoft Purview policies.

## Task 8: Prepare Independent Validation Documents

Use documents that were not included in the training dataset.

### Test 1: Commercial Proposal

```text
Prepared for Atlas Renewable Energy

Nexora Global recommends implementing a centralized
enterprise data governance platform.

The engagement includes architecture design,
platform implementation, security configuration
and administrator training.

The proposed professional fee is USD 185,000,
with delivery scheduled over 16 weeks.

Payment will be divided across three contractual
milestones, subject to customer acceptance.
```

Expected: Match.

### Test 2: Employee Announcement

```text
Nexora Global employees are invited to attend
the annual leadership town hall.

The session will cover employee engagement,
workplace initiatives and departmental updates.

Attendance is encouraged for all employees.
```

Expected: No match.

### Test 3: Internal Budget

```text
The Engineering department has been allocated
an annual operating budget of USD 185,000.

The budget covers software subscriptions,
employee training and infrastructure maintenance.

Departmental expenses will be reviewed quarterly.
```

Expected: No match.

### Test 4: Client Project Status Report

```text
The Atlas Renewable Energy implementation has
completed its initial deployment phase.

The engineering team resolved outstanding defects
and completed platform security validation.

The next milestone involves user acceptance testing
and operational handover.
```

Expected: No match.

Validate using the available classifier testing
experience or a supported policy in simulation mode.

## Important Notes

- Custom trainable classifiers support English content.
- Use text-based, unencrypted training documents.
- Image-only PDFs and images are unsupported as seed data.
- Use separate SharePoint folders for positive and negative samples.
- Do not use OneDrive or Teams folders as seed locations.
- Use diverse documents rather than near-identical copies.
- Published custom classifiers cannot be retrained.
- Communication Compliance supports only Microsoft-provided trainable classifiers.
- Retain the classifier for subsequent DLP and sensitivity labelling labs.

## References

- [Get Started with Trainable Classifiers](https://learn.microsoft.com/en-us/purview/trainable-classifiers-get-started-with)
- [Learn About Trainable Classifiers](https://learn.microsoft.com/en-us/purview/trainable-classifiers-learn-about)
- [Pretrained Classifier Definitions](https://learn.microsoft.com/en-us/purview/trainable-classifiers-definitions)
