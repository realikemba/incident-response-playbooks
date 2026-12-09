# Playbook 1: Phishing

[← Back to overview](../README.md) · Uses the roles, severity levels and metrics in the [framework](../framework.md)

---

## What It Is
Phishing is a deceptive message that tricks a user into revealing information, opening a malicious file, visiting a harmful site or authorising an unsafe action. It can lead to stolen credentials, malware or unauthorised access.

> A report is **not proof of compromise** until it has been validated.

## Indicators
- Sender name or domain mismatch
- Urgent or threatening language
- A link whose text doesn't match its real destination
- An unexpected attachment or macro prompt
- A request for passwords, OTPs or payment details
- Unusual sign-ins, impossible-travel alerts or new mailbox rules
- A user reporting that they clicked a link or entered credentials

## Response

### 1. Detection
- Record the report: who reported it, what they did, email headers and URLs
- Validate the sender, links and attachments with **approved tools**, never on an ordinary workstation
- Establish **scope**: all recipients, and the affected accounts and devices
- Establish **impact**: authentication logs, MFA events, mailbox rules

### 2. Containment
Containment depends on how far the user interacted:

| Situation | Actions |
|---|---|
| **Not opened** | Quarantine the message, block the sender and URL |
| **Clicked, no data entered** | Check the endpoint, block the destination, isolate the device if execution is suspected |
| **Credentials entered** | Reset the password through the trusted process, revoke sessions, review MFA |
| **Device infected** | Isolate it from the network and preserve evidence (**do not power off**) |

### 3. Eradication
- Remove the phishing emails and any malicious files or persistence
- Check MFA settings, app consent grants, mailbox rules and delegated access for tampering
- Fix the weakness that allowed it (e.g. missing email filtering, excess permissions)

### 4. Recovery
- Confirm the account and device are clean (reimage the device if it can't be trusted)
- Restore access with verified credentials and MFA
- Monitor for repeat activity
- Inform the user and their manager
- Close only after **IC approval**

## Design Notes
- Containment is split by how far the user interacted, so the response matches the real risk.
- The focus is on **accounts, sessions and MFA**, because stolen credentials are the main risk.
- If malware spreads or files start being encrypted, the **[Ransomware playbook](ransomware.md)** is also activated.

**Next:** fill in the [Post-Incident Review](../templates/post-incident-review.md) within five working days.
