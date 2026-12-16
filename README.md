# IAM Access Review Tool

A Streamlit-based cybersecurity portfolio project that reviews user access and identifies common Identity and Access Management (IAM) risks such as stale accounts, excessive privileges, missing approvals, and unnecessary access.

## Live Demo

https://iam-access-review-tool.streamlit.app/

---

## What It Does

The tool reviews a user account using common IAM access-review factors:

- User / employee name
- Department
- System or application
- Account status
- Current role / access level
- Manager or access-owner approval
- Days since last login
- Access to sensitive systems or data
- Whether the access is still required

It then produces:

- An overall **LOW, MEDIUM, HIGH, or CRITICAL** risk rating
- IAM findings
- Recommended remediation actions
- A short access-review summary

---

## Project outcome and implementation

I built a manual-input, rule-based access recertification prototype that records identity context, evaluates common access risks, and recommends remediation. It demonstrates risk prioritization and least-privilege review, not automated provisioning or live directory integration.

**Evidence:** [Application source](app.py) · [Dependencies](requirements.txt) · [Live demo](https://iam-access-review-tool.streamlit.app/)

| Stage | What I implemented and why |
| --- | --- |
| 1. Collect review context | Streamlit captures the person, department, application, status, role, owner approval, inactivity, sensitivity and business need. These factors support accountable access review. |
| 2. Identify findings | Each rule evaluates a distinct condition and emits a finding and recommendation rather than an unexplained score. |
| 3. Weight risk | Disabled elevated account +4 (disabled standard +2); global admin +4, admin +3, power user +1; unapproved +4, unknown approval +2; inactivity 90+ days +3, 60–89 +2, 30–59 +1; sensitive access +2; no business need +4, unknown need +2. |
| 4. Classify | Total 0–2 LOW, 3–5 MEDIUM, 6–9 HIGH, 10+ CRITICAL. These are demo thresholds, not an enterprise policy. |
| 5. Recommend | The application displays findings, deduplicated remediation recommendations, and a review summary. It does not change access. |

### Reproducible validation and evidence

| Scenario | Expected score | Expected result |
| --- | ---: | --- |
| Disabled administrator, no approval, 120 days inactive, sensitive access, no business need | 4+3+4+3+2+4 = 20 | CRITICAL |
| Active approved standard user, five days inactive, no sensitive access, current need | 0 | LOW |
| Active standard user, unknown approval, 60 days inactive, unknown business need | 2+2+2 = 6 | HIGH |

These cases are derived from the current [application code](app.py) and the sample inputs below; they are not screenshots or evidence of a live directory audit. No application runtime test was performed during this documentation review.

### Troubleshooting and production relevance

The initial design needed more than an account role to determine whether access was appropriate. Adding system, approval, business need and sensitivity fields made the review more contextual. Distinguishing unknown approval from explicit non-approval avoids equating missing evidence with a confirmed denial, although both increase the demo score. In enterprise IAM, a reviewer would validate HR status, authoritative entitlements, service-account exceptions and owner approvals, document the disposition, and use an approved ticket/change process to revoke access. Periodic reassessment and audit trails are proposed extensions, not implemented capabilities.

## What I Built

I built a lightweight IAM access-review application that simulates part of a real access certification and recertification workflow.

The application checks for several common IAM risks, including:

- Disabled accounts that still retain access
- Administrator or highly privileged accounts
- Missing manager or access-owner approval
- Stale or inactive accounts
- Access to sensitive systems or data
- Access that is no longer required for the user's job

The goal was to create a small project that demonstrates how security teams review identity access and apply least-privilege principles.

---

## Why It Was Technically Challenging

The main challenge was creating risk logic that considers multiple IAM conditions at the same time instead of treating every issue equally.

For example, an active standard user who logged in recently should not receive the same risk rating as a disabled administrator account that has not been used in 120 days and no longer has a business need.

I created weighted rules so higher-risk IAM conditions contribute more heavily to the final risk score.

---

## What I Learned / Fixed

While building the project, I improved the access-review logic by adding fields that make the review more realistic:

- **System / Application**
- **Manager / Access Owner Approval**
- **Business Need**
- **Sensitive Access**

These additions make the project closer to a real IAM access review because access should be evaluated based on both the permissions assigned and whether those permissions are still approved and required.

I also learned how IAM teams use concepts such as:

- Least privilege
- Privileged access review
- Access certification
- Access recertification
- Deprovisioning
- Stale-account review
- Manager / application-owner approval

---

## How the Risk Decision Works

The application uses deterministic rule-based scoring.

Higher-risk conditions add more points to the review.

Example:

```text
Disabled account                    + risk
Administrator access               + risk
No manager approval                + risk
120 days since last login          + risk
Sensitive access                   + risk
No current business need           + risk
```

The total score is converted into one of four ratings:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

A disabled account with privileged access, no approval, a long period of inactivity, and no valid business need will be rated much higher than an active standard user with approved access.

---

## Example Test Access Review

Use this example to test the application:

```text
User / Employee Name: John Smith
Department: Finance
System / Application: Microsoft 365
Account Status: Disabled
Current Role / Access Level: Administrator
Manager / Access Owner Approval: Not Approved
Days Since Last Login: 120
Access to Sensitive Systems/Data?: Yes
Is the access still required for the user's job?: No
```

Expected result:

```text
Risk Level: CRITICAL

Findings:
- Disabled account still retains elevated access.
- Account has privileged Administrator access.
- Current access does not have manager or access-owner approval.
- Account appears stale: no login for 120 days.
- Account has access to sensitive systems or data.
- Access is no longer required for the user's job.

Recommended Actions:
- Remove any remaining access assigned to the disabled account.
- Confirm Administrator access is necessary.
- Remove or suspend unapproved access.
- Review the stale account.
- Validate access to sensitive systems.
- Remove access that is no longer required.
```

---

## Low-Risk Test

You can also test a normal account:

```text
User / Employee Name: Sarah Lee
Department: Marketing
System / Application: Salesforce
Account Status: Active
Current Role / Access Level: Standard User
Manager / Access Owner Approval: Approved
Days Since Last Login: 5
Access to Sensitive Systems/Data?: No
Is the access still required for the user's job?: Yes
```

Expected result:

```text
Risk Level: LOW
```

---

## Why This Counts as an IAM Portfolio Project

This project demonstrates practical understanding of how security and IAM teams evaluate user access.

It shows familiarity with:

- Identity and Access Management (IAM)
- Least privilege
- Privileged access management concepts
- Access reviews
- Access certification / recertification
- Account deprovisioning
- Stale-account identification
- Security risk prioritization
- Remediation recommendations

The project does not simply display user information. It makes a security decision based on several identity and access risk factors.

---

## Tech Stack

- Python
- Streamlit
- Rule-based IAM risk logic

---

## Run Locally

Install the requirements:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
streamlit run app.py
```

---

## Limitations

This is an educational cybersecurity portfolio project.

The current version:

- Uses simulated/manual user-access data
- Does not connect directly to Active Directory, Microsoft Entra ID, Okta, or other IAM platforms
- Does not automatically remove or modify user access
- Uses deterministic rule-based scoring rather than an enterprise risk engine
- Does not replace a formal IAM, IGA, PAM, or access-governance platform

In a production environment, findings should be validated against authoritative identity, HR, application-owner, and access-governance data.
