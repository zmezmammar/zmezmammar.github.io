# GSP474 — Google Cloud Packet Mirroring with OpenSource IDS

**Completed:** 17 December 2026 | **Assessment:** 100/100 | **Environment:** Authorised Google Skills training lab

## Objective
Deploy an out-of-path network intrusion detection architecture and validate mirrored network traffic without placing the IDS in the original traffic path.

## Implementation
- Created a custom VPC with separate web and IDS subnets in us-east1.
- Configured lab firewall rules, IAP SSH access, Cloud Router and Cloud NAT.
- Provisioned two Ubuntu 22.04 Apache web servers and a private IDS VM without an external IP.
- Configured a TCP health check, backend service and internal load balancer as a mirroring collector.
- Installed Suricata 8.0.9, backed up its configuration, applied the lab configuration and reviewed four training signatures.
- Configured Packet Mirroring for the web subnet, covering ingress and egress.

## Architecture
```mermaid
flowchart LR
 C[Lab client] <-->|ICMP / HTTP| W[Two web VMs]
 W -->|Mirrored traffic| L[Internal load balancer]
 L --> I[Private Suricata IDS]
 I --> E[IDS event logs]
```

## Validation evidence
| Check | Observed result |
|---|---|
| Google Skills assessment | 100/100 |
| Suricata service | Active, engine started |
| ICMP connectivity | 4/4 replies per web VM; 0% loss |
| Mirrored ICMP | Requests and replies observed for both VMs |
| Mirrored HTTP | TCP three-way handshake, GET and HTTP 200 OK observed for both VMs |
| tcpdump summary | 38 packets captured; 38 received by filter; 0 dropped by kernel |

The capture included two additional ICMP packets unrelated to the controlled ping tests. Zero kernel drops refers to this capture only.

## Limitations and lessons
The four individual Suricata alert-generation tests were not verified before the lab ended. The assessment score does not establish successful alert generation. The supplied configuration produced compatibility warnings on Suricata 8.0.9 but the engine started. Broad firewall permissions and simplified signatures were training-only settings, not a production security baseline.

## Skills demonstrated
Google Cloud networking, VPC, Compute Engine, Cloud NAT, internal load balancing, network IDS deployment, packet capture, TCP/IP and HTTP analysis, and evidence-based validation.

## CV bullet
Deployed a Google Cloud network monitoring architecture using VPC Packet Mirroring and Suricata IDS; validated bidirectional ICMP and HTTP traffic across two web servers, capturing 38 packets with zero kernel drops and achieving 100/100 in the GSP474 assessment.

Temporary credentials, project identifiers, public IP addresses and raw screenshots are excluded from this public case study.
