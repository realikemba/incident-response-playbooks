# Incident Response Framework

The roles, severity levels, communication rules and metrics below apply to **all three playbooks**, so every incident is handled, escalated and measured the same way.

[← Back to overview](README.md)

---

## Roles and Responsibilities

| Role | Main responsibility from Detection to Recovery |
|---|---|
| **Incident Commander (IC)** | Leads the response, confirms severity, approves containment and recovery, decides when operations resume |
| **SOC Lead (Technical Lead)** | Runs the technical investigation: identifies affected systems, isolates them, removes the threat, restores and patches. Supported by **SOC Analysts** (alert monitoring, first-level triage) |
| **Communications Lead** | Manages all internal and external messages, and releases only approved information |
| **Legal / Compliance** | Advises on law, data protection and evidence, and handles regulatory notification. Includes the Data Protection Officer (DPO) |
| **HR** | Handles employee-related matters. A core responder for insider incidents only |
| **Scribe** | Records the timeline, decisions, actions and evidence |
| **CISO (executive owner)** | Notified of Critical incidents. Authorises major decisions such as contacting law enforcement |

## Severity Levels and Escalation

| Severity | Definition | Example | Notified | MTTR |
|---|---|---|---|---|
| **Critical (SEV-1)** | Major disruption with no workaround, or confirmed large-scale data theft | Active ransomware or data exfiltration on production servers | IC, SOC Lead, CISO, Legal, Comms | 15 min |
| **High (SEV-2)** | Significant degradation of a critical service, or compromise of privileged credentials | Phishing compromises an account with access to sensitive systems | IC, SOC Lead, Legal (if data exposed) | 30 min |
| **Medium (SEV-3)** | Moderate impact, limited users, no lateral movement or data exposure | Repeated failed logins from an unfamiliar IP, no confirmed breach | SOC Lead, sysadmin | 2–4 hrs |
| **Low (SEV-4)** | Minor issue with an acceptable workaround | Outdated software flagged on a low-risk tool | SOC Analyst | 1 business day |

## Communication Rules

**Internal**
- **Critical / High:** page the on-call engineer immediately, with auto-escalation if it isn't acknowledged. Critical incidents also get a war room and a management situation report.
- **Medium / Low:** logged as tickets and triaged during business hours.

**External** (Communications Lead or executive spokesperson only)

| Audience | When |
|---|---|
| Customers | Once a confirmed exposure affects them |
| Regulators | Within **72 hours** for personal, financial or regulated data (filed by Legal / DPO) |
| Police | Active extortion, fraud or criminal intrusion (Legal and CISO liaise, e.g. EFCC) |
| Media | Only as a last resort, through an official press release |

**Ground rules:** use trusted channels, share on a need-to-know basis, don't speculate, and record who was told what and when.

## Success Metrics

For each incident, the team records the actual times in the timeline and completes the [Post-Incident Review](templates/post-incident-review.md) within **five working days**. MTTD, MTTR and MTTC are averaged across incidents. Time to Recover is tracked per incident.

| Metric | Measures (start → stop) | Target by severity |
|---|---|---|
| **Mean Time to Detect (MTTD)** | Attacker active → alert or report raised | ≤1 hr (Critical), ≤4 hrs (High), ≤24 hrs (Medium), ≤72 hrs (Low) |
| **Mean Time to Respond (MTTR)** | Alert raised → responder acknowledges and starts | Matches the escalation times above |
| **Mean Time to Contain (MTTC)** | Detection → threat isolated | ≤4 hrs (Critical), ≤8 hrs (High), ≤24 hrs (Medium), ≤72 hrs (Low) |
| **Time to Recover** | Containment → systems restored and verified | No fixed target. The IC sets an estimate, and critical services come first |
| **Systems Affected** | Count of devices, servers, accounts and services affected | A planning threshold, not an acceptable limit. One key system (e.g. a domain controller) can make an incident Critical |

## Playbooks Using This Framework
- [Phishing](playbooks/phishing.md)
- [Ransomware](playbooks/ransomware.md)
- [Insider Threat](playbooks/insider-threat.md)

If one incident develops into another (e.g. phishing into ransomware), the relevant playbook is also activated.
