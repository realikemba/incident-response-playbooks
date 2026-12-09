# Post-Incident Review Template

[← Back to overview](../README.md)

Copy this template for each incident and fill in every field within **five working days** of closing it.

> **This review is blameless.** Focus on what failed in the process, not on who made a mistake.

---

## 1. Incident Summary

| Field | Entry |
|---|---|
| Incident ID | IR-YYYY-### |
| Incident title | |
| Incident type | Phishing / Ransomware / Insider threat / Other: |
| Severity (final) | Critical (SEV-1) / High (SEV-2) / Medium (SEV-3) / Low (SEV-4) |
| Date detected / closed | |
| Incident lead | |
| Review facilitator / date | |
| Attendees | |

**What happened** (3–5 sentences):

**Business impact** (data, downtime, money, customers):

## 2. Timeline
List events in order, with exact times (WAT).

| Date & time | Event | Source (log, alert, person) |
|---|---|---|
| | First malicious activity *[start of detection]* | |
| | Alert raised / reported *[detected]* | |
| | Incident declared, team assembled *[responded]* | |
| | Containment started | |
| | Threat contained *[contained]* | |
| | Eradication complete | |
| | Recovery started | |
| | Systems restored and verified *[recovered]* | |
| | Incident closed | |

## 3. Root Cause
**Root cause** (the underlying weakness, not just the trigger):

**How the attacker got in** (initial access):

**Why it was not prevented or caught sooner:**

**5 Whys** (keep asking "why?" until you reach a cause you can fix):
1.
2.
3.
4.
5.

## 4. What Went Well

## 5. What Went Wrong

## 6. Lessons Learned

## 7. Action Items
Each action needs one named owner and a due date.

| # | Action | Owner | Due date | Status |
|---|---|---|---|---|
| 1 | | | | Not started / In progress / Done |
| 2 | | | | |
| 3 | | | | |

## 8. Metrics
Targets are in the [framework](../framework.md#success-metrics).

| Metric | Actual | Target | Met? (Y/N) | Reason if missed |
|---|---|---|---|---|
| Mean Time to Detect (MTTD) | | | | |
| Mean Time to Respond (MTTR) | | | | |
| Mean Time to Contain (MTTC) | | | | |
| Time to Recover (estimate) | | | | |
| Systems Affected | | | | |

**Systems affected** (list):

## 9. Sign-off

| Role | Name | Date |
|---|---|---|
| Incident lead | | |
| Security / IT manager | | |
| Approved by (CISO) | | |
