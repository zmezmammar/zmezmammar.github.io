# SOC Analyst Practical Portfolio

**Ammar Zmezm | TryHackMe – Security Analyst Intro | Completed 9 December 2026**

A guided defensive-security lab demonstrating entry-level SOC workflows: alert prioritisation, IP reputation enrichment, evidence-based escalation, false-positive validation and initial network containment.

## Results

| Measure | Lab result |
|---|---:|
| Room tasks completed | 3/3 |
| Points earned | 24 |
| Simulated shift alerts triaged | 12 |
| Simulated shift threats identified | 1 |
| Simulated shift false alarms ruled out | 1 |
| Practical SSH investigation | Escalated; source IP added to firewall block list |

## Case studies

- **Suspicious authentication:** assessed reputation indicators and recorded evidence for escalation; distinguished an exit-node location from attacker attribution.
- **Benign authentication failures:** correlated repeated failures with a documented automation-account password rotation and classified the alert as a false positive in the exercise.
- **SSH intrusion:** correlated unsuccessful attempts with a subsequent successful SSH login from the same suspicious source, reviewed simulated IP reputation, escalated to a senior analyst and added a firewall block with an explanatory comment.

## Workflow

`Alert triage → Reputation enrichment → Evidence assessment → Escalation → Initial containment → Handover`

[Technical incident report](incident-report.md) · [CV entry](cv-entry.md)

## Scope and integrity

This is a guided, introductory TryHackMe simulation, not a production incident or independent live threat-intelligence investigation. Reputation results are supplied by the lab, not independently validated. Network blocking is initial containment, not proof of eradication. Completion flags are intentionally omitted. External tools named in the lab were not independently executed. Screenshot evidence is retained in the separate portfolio archive.

[Training room](https://tryhackme.com/room/jrsecanalystintrouxo)
