# Playbook 2: Ransomware

[← Back to overview](../README.md) · Uses the roles, severity levels and metrics in the [framework](../framework.md)

---

## What It Is
Ransomware encrypts files or systems and demands payment. Some strains also steal data and threaten to leak it ("double extortion"). The response follows the NIST phases and **protects backups early**.

## Indicators
- Files that can't be opened, or have unfamiliar extensions
- A ransom note
- Mass file modification or renaming in a short period
- Systems or file shares becoming unavailable
- Endpoint encryption alerts
- Unusual network activity across multiple systems
- Failed or altered backups
- Reports from employees

## Response

### 1. Detection
- Gather alerts, ransom notes and evidence of file changes
- Identify the infected hosts, accounts and applications
- Review logs to find when the activity began
- Determine whether data was also **stolen**, not just encrypted
- Notify the **Incident Commander**

### 2. Containment
- **Isolate infected hosts** from the network
- Restrict compromised accounts
- **Protect unaffected systems and backups**
- Block malicious connections
- Suspend affected services if needed
- Preserve evidence

> Reconnect **nothing** until it has been verified as safe.

### 3. Eradication
- Remove the malware and any unauthorised components
- Rebuild or reimage systems that can't be trusted
- Close the vulnerability that let the attacker in
- Reset compromised passwords
- Patch and harden endpoints
- Verify the threat is gone

### 4. Recovery
- Restore from **clean, verified backups**, in order of business priority
- Check for a **free decryptor** ([No More Ransom](https://www.nomoreransom.org)) before any payment is considered
- Test the restored systems
- Reconnect them under monitoring
- Inform staff and management
- Close only after **IC approval**

## Design Notes
- Isolation and **backup protection come first**, because backups are the main route to recovery without paying.
- Systems are rebuilt from clean backups rather than "cleaned", since an infected system can't be fully trusted.
- A free decryptor is always checked before any payment is discussed.
- Active ransomware on production systems is a **Critical (SEV-1)** incident: CISO, Legal and Communications are involved, and regulators may need to be notified within 72 hours if data was taken.

**Next:** fill in the [Post-Incident Review](../templates/post-incident-review.md) within five working days.
