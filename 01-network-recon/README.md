## KRYVEX | Network Reconnaissance
> **Decode. Discover. Defend.**

## Overview
This project documents the initial network reconnaissance phase of KRYVEX, a hands-on cybersecurity learning and portfolio project. The work is conducted in an isolated, self-managed Kali Linux virtual lab.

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
The saved evidence file is:
`evidence/environment-baseline.txt`
Key observations:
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
Interpretation: The gateway responded to host discovery. The reported MAC address was identified by Nmap as a QEMU virtual NIC. The scan discovered one responding host.
Timestamp note: The scan date is based on the project owner's recollection. The exact execution time was not preserved. The timestamps from the environment baseline and localhost scan below belong to those separate activities and must not be treated as the gateway scan time.

3. Localhost TCP connect scan
The localhost scan was recorded on 1 November 2026 at 11:15:54 AM EST (UTC−5).
The saved evidence file is:
`evidence/localhost-scan.txt`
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

4. Subnet discovery
The next planned activity is host discovery across the lab subnet:
```bash
nmap -sn 10.0.2.0/24 -oN ~/KRYVEX/01-network-recon/evidence/subnet-discovery.txt
```
This command has not yet been recorded as completed in this README. After running it, review the output and update this section with the actual results. Do not assume every address in the subnet will respond; VirtualBox NAT may limit which devices are visible.

## Evidence Directory
Current evidence files confirmed in the project:
```text
01-network-recon/
├── evidence/
│   ├── environment-baseline.txt
│   └── localhost-scan.txt
├── notes/
└── reports/
```
The gateway discovery result was previously shared in the project conversation, but a separate gateway scan evidence file has not been confirmed in the local evidence directory.

## Key Learning Notes
`nmap -sn` performs host discovery without a port scan.
`nmap -sT` performs a TCP connect scan.
`-oN` saves Nmap output in normal text format.
A host that does not respond to a discovery probe is not necessarily offline; filtering and network configuration can affect responses.
Scan timestamps must be taken from the relevant scan output, not inferred from unrelated file timestamps.

## Current Progress
- [x] Record network interfaces and IP configuration.
- [x] Identify the default gateway and local subnet.
- [x] Perform gateway host discovery.
- [x] Perform a localhost TCP connect scan.
- [x] Preserve environment baseline and localhost scan evidence.
- [ ] Perform and save subnet-wide host discovery.
- [ ] Review discovered hosts and document observations.
- [ ] Continue with authorized service and port enumeration.

## Ethics and Authorization
All activities in this project are intended for systems and networks owned by the project owner or explicitly authorized for testing. No third-party systems are in scope.

## Status
In progress — initial network reconnaissance.
