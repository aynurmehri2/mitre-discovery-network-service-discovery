# mitre-discovery-network-service-discovery

MITRE ATT&amp;CK Discovery tactic — Network Service Discovery (T1046) | Wireshark PCAP analysis of an internal Nmap SYN scan

# PCAP Investigation Report — `discovery-scan.pcap`

SOC investigation notes for an internal Nmap SYN scan mapped to **MITRE ATT&CK TA0007 (Discovery) — Network Service Discovery (T1046)**.

## MITRE ATT&CK Mapping
- **Tactic:** Discovery (`TA0007`)
- **Technique:** Network Service Discovery (`T1046`)
- **Observed Activity:** Source `192.168.1.212` ran an Nmap SYN scan against `192.168.1.101`–`192.168.1.104` to identify open ports and running services (including SMB and RDP).

## Lab Answers
1. **Source IP (Discovery / Scanner):** `192.168.1.212`
2. **First SYN Event (UTC):** `2024-02-02 09:40:36 UTC`
3. **First SYN/ACK Packet Number:** `26`
4. **Targeted IP Count:** `4` (`192.168.1.101`–`192.168.1.104`)
5. **Distinct Ports Scanned:** `20`
6. **Hosts with RDP (`3389`) Open:** `192.168.1.102` & `192.168.1.104`

## Open Ports Summary
| Host | Open Ports | Services / Notes |
| --- | --- | --- |
| `192.168.1.101` | `135`, `139`, `445` | RPC, NetBIOS, SMB |
| `192.168.1.102` | `135`, `139`, `445`, `3389` | RPC, NetBIOS, SMB, **RDP** |
| `192.168.1.103` | `135`, `139`, `445` | RPC, NetBIOS, SMB |
| `192.168.1.104` | `135`, `139`, `445`, `3389` | RPC, NetBIOS, SMB, **RDP** |

## Recap of Findings
- Source `192.168.1.212` performed an Nmap-generated SYN scan targeting `192.168.1.101`–`192.168.1.104` across **20 distinct ports**.
- All four hosts had `135`, `139`, and `445` open; `192.168.1.102` and `192.168.1.104` also had port `3389` (RDP) open.

## Wireshark Workflow
1. **Time & Capture Properties:** Checked capture details and UTC time display formatting.
2. **Protocol & Conversation Triage:** Reviewed **Protocol Hierarchy** and **Conversations** (IPv4 and TCP tabs, sorted by bytes), focusing on internal traffic from `192.168.1.212`.
3. **Lab Verification:** Cross-checked the scan indicators against the lab answer key (first `SYN/ACK` at packet `26` and open-port results).

## Notes
- The 20-port total, exact `SYN/ACK` packet number (`26`), and open-port breakdown come from the lab answer key.
