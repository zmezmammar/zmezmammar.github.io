# TryHackMe — Security Analyst Intro

**Completed by Ammar Zmezm on 9 December 2026**

A guided SOC simulation covering alert triage, IP reputation enrichment, incident escalation, and initial containment.

| Measure | Lab result |
| --- | ---: |
| Room tasks completed | 3/3 |
| Points earned | 24 |
| Alerts triaged during the simulated shift | 12 |
| Simulated threats identified during the shift | 1 |
| False alarms ruled out during the shift | 1 |

## What I did

- **Suspicious authentication:** Reviewed simulated IP reputation indicators and recorded the evidence for escalation. Treated the Tor exit node as context and left attacker attribution unconfirmed.
- **False-positive investigation:** Correlated repeated login failures with a documented automation-account password rotation. Identified scripts using the previous password and recorded the false-positive disposition in the shift handover.
- **Critical SSH investigation:** Correlated failed SSH attempts with a subsequent successful login from the same source. Reviewed simulated IP reputation, escalated the case to a senior analyst, and added the source IP to the simulator's firewall block list with an investigation comment.

The firewall block was an initial containment action. Session termination and host recovery were outside the exercise scope.

[Training room](https://tryhackme.com/room/jrsecanalystintrouxo)
