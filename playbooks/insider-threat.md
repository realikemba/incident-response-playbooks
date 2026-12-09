# Playbook 3: Insider Threat

[← Back to overview](../README.md) · Uses the roles, severity levels and metrics in the [framework](../framework.md)

---

## What It Is
An insider is anyone with current or former authorised access to an organisation's information, such as employees, contractors and vendors. They become a threat when they use that access, maliciously or unintentionally, in a way that harms the organisation.

This playbook puts **confidentiality, fairness and legal compliance** first. **HR and Legal are core responders.**

> Warning signs are **not proof**. They must be checked against facts and context.

## Indicators
- Large uploads or emails to personal accounts, or DLP alerts
- Unapproved USB devices or tools used to hide activity
- Access to data outside the person's job role, or at unusual times or from unusual devices
- Working odd hours without reason, policy breaches, resentment or talk of "getting even"
- Professional stressors (missed promotion, resignation, termination), as **context only**
- A colleague reporting concerning behaviour

## Response

### 1. Detection
- Open a **confidential, restricted** case
- Screen the facts and classify the case: *unwarranted*, *assess* or *emergency*
- Preserve DLP, SIEM, endpoint, USB, badge and HR evidence **discreetly**, without alerting the person
- Establish a baseline of normal behaviour and the scope of the case
- Assess intent and risk
- Escalate to the **IC, HR and Legal**

### 2. Containment
Time every action with HR and Legal:

| Situation | Actions |
|---|---|
| **Negligent** | Recall the data, coach the employee |
| **Malicious, still employed** | Increase monitoring, or restrict or suspend access without alerting them |
| **Leaving the organisation** | Remove access at the agreed time, hold a witnessed meeting, recover assets |
| **Data has left the organisation** | Block the destination, involve Legal |
| **Violence or sabotage** | Activate the emergency plan and contact law enforcement |

### 3. Eradication
- Disable all accounts, sessions, tokens and remote access
- Rotate shared and admin credentials
- Recover devices and data
- Check for backdoors: mailbox rules, scheduled tasks, new accounts
- Fix the weakness (excess permissions, weak offboarding, missing DLP rule)

### 4. Recovery
- Restore altered data from trusted backups
- Apply **least privilege**
- Keep monitoring after the person leaves, and alert key staff to any attempt to return
- Support affected staff
- Hold a lessons-learned review
- Close only when the risk is explained and documented, with **IC approval**

## Design Notes
- Built around **confidentiality, fairness and the law**, because an investigation involves a real person's job and privacy.
- **HR and Legal are core responders** here, unlike in the other playbooks.
- Evidence is gathered **discreetly**, so a malicious insider isn't tipped off before containment.

**Next:** fill in the [Post-Incident Review](../templates/post-incident-review.md) within five working days.
