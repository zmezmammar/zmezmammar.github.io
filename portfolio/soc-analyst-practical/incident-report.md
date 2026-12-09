# Incident investigation report — simulated SOC exercises

**Analyst:** Ammar Zmezm  
**Date:** 9 December 2026  
**Environment:** TryHackMe, Security Analyst Intro  
**Status:** Training room completed; SSH source blocked in the simulator.

## Executive summary

The exercises demonstrate how a SOC analyst prioritises high-impact alerts, enriches indicators, validates benign activity and escalates credible threats. The final practical involved two critical SSH alerts, a simulated malicious reputation result, escalation and initial firewall containment.

## Case A — suspicious authentication

The shift journal presented an unusual login. Its simulated reputation result showed a threat score of 92/100, a malicious label and a known Tor exit node. The indicators were recorded for escalation. The exit node's geographic location does not identify the actual source or attacker. Tor use alone is not proof of malicious intent.

## Case B — benign login failures

Eight failed logins within three minutes on APP-SERVER-04 were correlated with known IT ticket IT-4471. An automation-account password had been rotated, but scripts continued using the previous password. The exercise confirmed a false alarm. The shift handover recorded both cases and their dispositions.

## Case C — critical SSH authentication

| Lab time | Observation |
|---|---|
| 15:54 | Unauthorised login attempts to TCP port 22 from a suspicious source |
| 15:58 | Successful SSH login from the same source |
| 17:12 | Firewall block list records the source and an investigation comment |

The displayed SOC dashboard contained five open alerts, including two critical alerts. IP Hunter reported the source as malicious and associated it with four cyber attacks; its categories included port scanning, C2 and PlugX. These were simulated reputation associations, not evidence that PlugX ran on the affected host. A successful suspicious login warranted urgent escalation to the senior security analyst. The simulator confirmed the source IP was added to the firewall block list.

**Assessment:** suspected unauthorised access in the lab. The source block reduces further access from that IP; it does not establish that an existing session has ended or that the host is clean.

## Recommended follow-up (not performed in the lab)

- Preserve SSH authentication logs, session details and relevant endpoint telemetry.
- Verify the account, authentication method, source and authorisation with the system owner.
- Review active sessions, recent account changes, persistence indicators and outbound connections.
- Coordinate further containment and credential actions under the incident response procedure.
- Document evidence, ownership, timestamps and recovery criteria before closure.

## Evidence and limitations

The supplied screenshots and completion screen support the exercise outcomes. No live host logs, independent reputation queries, endpoint forensic acquisition or production firewall changes were performed. The lab's example IP addresses are not republished as current threat indicators. Screenshot evidence is retained separately.
