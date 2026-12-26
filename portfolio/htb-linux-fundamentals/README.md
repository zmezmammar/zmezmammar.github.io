# Linux Fundamentals | Systems & Security Lab

**Ammar — IT Infrastructure & Cybersecurity Specialist**  
Hands-on training record | Hack The Box Academy, Linux Fundamentals | December 2026

![Lab overview diagram](lab-overview.png)

## Objective
Practice safe Linux administration, troubleshooting and defensive validation in an authorized, temporary training environment. The emphasis is on observable outcomes, least privilege, controlled changes, and cleanup.

## Practical work

| Area | Demonstrated result |
|---|---|
| System administration | Linux identity and permissions, package inspection, service diagnostics, process signals, scheduling |
| Backup and storage | Local/SSH rsync, file integrity checks, hard and symbolic links, mounted test filesystem |
| Containers | Offline BusyBox Docker build, LXC unprivileged UID mapping, enforced AppArmor, CPU and memory limits, persistent read-only mount |
| Networking | Subnet calculations, route and DNS checks, ICMP and traceroute, Wireshark/TShark analysis, localhost service inventory |
| Mandatory access control | Allowed and denied file reads; denied network socket creation; kernel audit corroboration |
| Remote desktop | SSH public-key authentication, X11 forwarding, loopback-only VNC and SSH local port forwarding |
| Firewall | Isolated network namespace; port, source IP and ICMP rule tests; custom chain, counters and rule export |
| Security assessment | Read-only service, SSH, sudo, package, filesystem and log review; historical Lynis report interpreted with caveats |
| Incident evidence | SSH and AppArmor event exports, SHA-256 integrity checks, cleanup verification |

## Selected evidence

![Wireshark ICMP capture](wireshark-icmp-redacted.png)

*Actual Wireshark screenshot, cropped and redacted. Six captured frames represent three ICMP echo requests/replies. Lab address masked; raw capture and platform credentials are not published.*

### Container troubleshooting
Resolved a stalled per-user systemd/D-Bus scope, then selected an existing enforced AppArmor profile instead of disabling AppArmor. Granted the mapped container root traversal-only ACLs to required directories and restored the original ACLs after the lab. Validated UID remapping, resource quotas (512 MiB RAM, 50 ms CPU quota per 100 ms period), persistent file across restart and identical hashes for a read-only shared file.

### Firewall and logging
A temporary network namespace isolated firewall changes from the training host. HTTP access succeeded with ACCEPT, timed out with DROP, and recovered when allowed. ICMP was blocked independently of HTTP. A user-defined chain received traffic and packet counters increased. Rules were exported and checksum-verified; the server and namespace were removed.

AppArmor tests created explicit file and network denials and inspected corresponding kernel events. SSH log analysis distinguished failed authentication from successful key-based sessions; an infrastructure login was not attributed without confirmation.

## Scope and limitations
- The last platform dashboard shown was 96.67%; the final outstanding exercise subsequently showed a correct-answer indicator. A refreshed 100% dashboard or certificate was not supplied.
- External HTTPS from Pwnbox timed out; some package installation, container cloning, SSH inside BusyBox LXC, and Solaris-specific practical work could not be verified.
- Lynis score was from a pre-existing report, not a fresh scan. Broad hardening configuration was inspected, not applied to the provider-managed host.
- No challenge answers, flags, credentials, session URLs, live attack-source IPs, raw logs or unauthorized targets are included.

## Tools
Bash · Python · systemd · journalctl · APT · rsync · Docker · LXC · AppArmor · iptables/nftables · iproute2 · Wireshark · TShark · Nmap · OpenSSH · TigerVNC · SHA-256

*Independent learning portfolio: not an official HTB certification or a claim of a production security assessment.*
