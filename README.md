# Incident Response Playbooks: ABC Financial Services

**TechCrush Cybersecurity Track – Cohort 9 · Capstone Project 2 · Group project**

A complete incident response (IR) capability for a fictional financial services company. It has a **shared framework** (roles, severity levels, communication rules and metrics), **three playbooks** (phishing, ransomware and insider threat), and a **blameless post-incident review template**. Everything is aligned with **NIST SP 800-61**.

> **Why a shared framework?** Every playbook uses the same roles, severity levels and metrics, so responders act consistently. If an incident changes type (for example, phishing turning into ransomware), they can switch playbooks without confusion.

---

## 👤 My Role
- **Assistant group leader** for the whole project
- Led the **incident management and documentation** sub-team, which wrote the shared framework: roles and responsibilities, communication and escalation rules, success metrics (MTTD, MTTR, MTTC) and the post-incident review template
- Handled **overall integration**: combined the framework and the three playbooks into one consistent report

## 📂 Repository Contents

| File | What it covers |
|---|---|
| [`framework.md`](framework.md) | Roles, severity levels (SEV-1 to SEV-4), escalation, communication rules, success metrics |
| [`playbooks/phishing.md`](playbooks/phishing.md) | Phishing: indicators and response, with containment matched to how far the user interacted |
| [`playbooks/ransomware.md`](playbooks/ransomware.md) | Ransomware: isolate, protect backups, rebuild, decryptor check before any payment |
| [`playbooks/insider-threat.md`](playbooks/insider-threat.md) | Insider threat: confidential, fair and legally compliant response, led with HR and Legal |
| [`templates/post-incident-review.md`](templates/post-incident-review.md) | Blameless review: timeline, root cause (5 Whys), action items, metrics, sign-off |

## 🔄 Response Lifecycle
Every playbook follows the same four phases. Evidence is preserved before any changes are made.

```mermaid
flowchart LR
    A[Detection] --> B[Containment] --> C[Eradication] --> D[Recovery] --> E[Post-Incident Review]
    E -. lessons learned .-> A
```

## 🚨 Severity Levels at a Glance

| Severity | Example | Response time (MTTR) |
|---|---|---|
| **Critical (SEV-1)** | Active ransomware or data exfiltration on production servers | 15 min |
| **High (SEV-2)** | Phishing compromises an account with access to sensitive systems | 30 min |
| **Medium (SEV-3)** | Repeated failed logins from an unfamiliar IP, no confirmed breach | 2–4 hrs |
| **Low (SEV-4)** | Outdated software flagged on a low-risk tool | 1 business day |

Full definitions, who gets notified and detection/containment targets are in [`framework.md`](framework.md).

## 🧠 Design Choices
- **One unified framework:** the same terms and roles across all playbooks, so responders can move between them as an incident evolves.
- **Standards-based:** follows the NIST SP 800-61 phases and draws on NIST CSF 2.0 and CISA guidance, which supports auditing and training.
- **Situation-based containment:** actions are matched to the actual risk, e.g. a phishing email that was never opened is handled differently from one where credentials were entered.
- **Evidence first:** responders preserve evidence before making changes.
- **Measured and improved:** standard metrics and blameless reviews after every incident.

## ✅ Expected Benefits
- Faster response, with no guesswork in the first critical minutes
- Clear roles and accountability, with no gaps or duplicated work
- Less damage and downtime through early containment
- Consistent, approved communication with staff, customers, regulators and the media
- Support for legal and regulatory compliance (evidence handling, 72-hour notification)
- Continuous improvement through metrics and post-incident reviews
- Ready-made material for tabletop exercises

## 🎯 Skills Demonstrated
Incident response planning · NIST SP 800-61 · Severity classification and escalation · SOC metrics (MTTD, MTTR, MTTC) · Phishing, ransomware and insider-threat response · Crisis communication · Regulatory notification · Post-incident review and root cause analysis

## 📚 References
NIST SP 800-61 Rev. 3 (2025) · NIST Cybersecurity Framework 2.0 (2024) · CISA Phishing Guidance · CISA/FBI/NSA/MS-ISAC #StopRansomware Guide (2023) · CISA Insider Threat Mitigation Guide

---
*ABC Financial Services is a fictional organisation created for this training project.*
