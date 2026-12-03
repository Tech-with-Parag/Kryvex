## KRYVEX | Network Reconnaissance
> **Decode. Discover. Defend.**

## Overview
This project documents the initial network reconnaissance phase of KRYVEX, a hands-on cybersecurity learning and portfolio project. The work is conducted in a self-managed Kali Linux virtual lab.
The objective is to understand the lab network, identify responding hosts, practice basic Nmap host discovery, preserve scan evidence, and document observations clearly.

## Scope and Lab Environment
- Platform: Kali Linux virtual machine
- Network mode: VirtualBox NAT
- Network interface: `eth0`
- Kali IP address: `10.0.2.15/24`
- Default gateway: `10.0.2.2`
- Local subnet: `10.0.2.0/24`
- Nmap version: 7.98
All scanning described here is limited to the user's own virtual lab environment.

## Objectives
- Record the local network configuration.
- Identify the default gateway and local subnet.
- Practice Nmap host discovery.
- Perform a basic localhost TCP connect scan.
- Save command output as evidence.
- Maintain accurate notes about scan dates and limitations.

## Tools
- Kali Linux
- Nmap 7.98
- Linux networking utilities (`ip`, `ss`)
- Terminal and Markdown

## Methodology and Evidence
1. Environment baseline
The environment baseline was recorded on 1 November 2026 at 11:01:39 AM EST (UTC−5).
Evidence file: `evidence/environment-baseline.txt`
Item	Observation
Interface	`eth0`
Kali IPv4 address	`10.0.2.15/24`
Default gateway	`10.0.2.2`
Local subnet	`10.0.2.0/24`
Nmap version	`7.98`
2. Gateway host discovery
A host-discovery scan was performed against the virtual network gateway.
- Target: `10.0.2.2`
- Tool: Nmap 7.98
- Scan date: 1 November 2026
- Exact execution time: Not recorded
- Command: `nmap -sn 10.0.2.2`
Recorded result:
```text
Nmap scan report for 10.0.2.2
Host is up (0.00079s latency).
MAC Address: 52:54:00:12:35:00 (QEMU virtual NIC)
Nmap done: 1 IP address (1 host up) scanned in 0.66 seconds
```
Interpretation: The gateway responded to host discovery. Nmap identified the reported MAC address as a QEMU virtual NIC. One host responded.
Timestamp note: The scan date is based on the project owner's recollection. The exact execution time was not preserved. The timestamps from the environment baseline and localhost scan belong to those separate activities and must not be treated as the gateway scan time.
3. Localhost TCP connect scan
The localhost scan was recorded on 1 November 2026 at 11:15:54 AM EST (UTC−5).
Evidence file: `evidence/localhost-scan.txt`
Command recorded by Nmap:
```bash
nmap --privileged -sT -oN evidence/localhost-scan.txt 127.0.0.1
```
Result summary:
- Target: `127.0.0.1` (localhost)
- Host state: Up
- Scan type: TCP connect (`-sT`)
- Ports checked: Nmap's default 1,000 TCP ports
- Result: All 1,000 scanned TCP ports were closed (`conn-refused`)
- Scan duration: 0.13 seconds
Interpretation: No open TCP ports were found among the 1,000 default ports scanned on localhost. This result applies only to that scan and target.
4. Subnet host discovery
A host-discovery scan was performed across the lab subnet on 3 December 2026 at 14:23 EST (UTC−5).
- Target range: `10.0.2.0/24`
- Tool: Nmap 7.98
 Command: `nmap -sn 10.0.2.0/24 -oN ~/KRYVEX/01-network-recon/evidence/subnet-discovery.txt`
- Total addresses scanned: 256
- Responding hosts: 3
- Scan duration: 3.56 seconds
- Evidence file: `evidence/subnet-discovery.txt`
Results:
IP address	Discovery result	Observation
`10.0.2.2`	Host up	Previously identified as the virtual network gateway
`10.0.2.3`	Host up	Responded to discovery; exact role not confirmed
`10.0.2.15`	Host up	Kali Linux VM
Nmap reported the same MAC address (`52:54:00:12:35:00`, identified as a QEMU virtual NIC) for `10.0.2.2` and `10.0.2.3`. This observation is recorded without assuming that the two IP addresses represent separate physical devices.
Interpretation: Three IP addresses responded to Nmap host discovery. This scan did not enumerate ports or services. A host that does not respond to discovery probes is not necessarily offline; filtering and virtual network configuration can affect visibility. The exact role of `10.0.2.3` remains unverified.

#3 Evidence Directory
The following evidence files have been confirmed in the project:
```text
01-network-recon/
├── evidence/
│   ├── environment-baseline.txt
│   ├── localhost-scan.txt
│   └── subnet-discovery.txt
├── notes/
└── reports/
```

## Key Learning Notes
- `nmap -sn` performs host discovery without a port scan.
- `nmap -sT` performs a TCP connect scan.
- `-oN` saves Nmap output in normal text format.
- `/24` represents a subnet containing 256 IPv4 addresses in this network.
- A host that does not respond to a discovery probe is not necessarily offline; filtering and network configuration can affect responses.
- Scan timestamps must be taken from the relevant scan output, not inferred from unrelated file timestamps.
- Discovery results identify responding IP addresses; they do not, by themselves, establish the exact purpose of every device.

## Current Progress
- [x] Record network interfaces and IP configuration.
- [x] Identify the default gateway and local subnet.
- [x] Perform gateway host discovery.
- [x] Perform a localhost TCP connect scan.
- [x] Preserve environment baseline and localhost scan evidence.
- [x] Perform subnet-wide host discovery.
- [x] Save and verify subnet discovery evidence.
- [x] Document responding hosts and scan limitations.
- [ ] Investigate the role of `10.0.2.3` within the authorized lab.
- [ ] Continue with controlled port and service enumeration.

## Ethics and Authorization
All activities in this project are intended for systems and networks owned by the project owner or explicitly authorized for testing. No third-party systems are in scope.

## Status
In progress — initial host discovery completed; service enumeration is the next phase.
