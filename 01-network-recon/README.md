# KRYVEX \| Network Reconnaissance

## Overview

This project documents my hands-on learning of network reconnaissance
using Kali Linux and Nmap in an isolated virtual lab.

The goal is to identify reachable hosts, discover open ports, and
understand the services running on authorized lab systems.

## Objectives

-   Understand network reconnaissance fundamentals.
-   Identify active hosts on a network.
-   Discover open ports using Nmap.
-   Identify running services and their versions.
-   Document findings with evidence.
-   Learn to prepare a basic reconnaissance report.

## Lab Environment

  Component             Details
  --------------------- -------------------
  Operating System      Kali Linux
  Virtualization        Oracle VirtualBox
  Network Mode          NAT
  Network Interface     eth0
  Scanner IP            10.0.2.15
  Default Gateway       10.0.2.2
  Subnet                10.0.2.0/24
  Reconnaissance Tool   Nmap 7.98

## Tools Used

-   Kali Linux
-   Nmap
-   Linux Terminal
-   Oracle VirtualBox
-   GitHub for documentation

## Methodology

The reconnaissance process will follow these stages:

1.  Check network interface configuration.
2.  Identify the default gateway and subnet.
3.  Perform host discovery.
4.  Scan for open ports.
5.  Identify running services and versions.
6.  Document findings and observations.

## Scan Metadata

- Activity: Gateway Host Discovery
- Scan Date: 1 November 2026
- Scan Time: Not recorded
- Target: 10.0.2.2
- Tool: Nmap 7.98
- Documentation Date: 03 December 2026

Note: The scan was performed on 1 November 2026. The exact execution time was not preserved. This documentation was published later as part of the KRYVEX portfolio.

## Initial Host Discovery

### Target

Default Gateway: `10.0.2.2`

### Command Executed

``` bash
nmap -sn 10.0.2.2
```

### Observed Results

-   Target IP: `10.0.2.2`
-   Host Status: Up
-   Latency: `0.00079 seconds`
-   MAC Address: `52:54:00:12:35:00`
-   MAC Identification: QEMU virtual NIC
-   Hosts Scanned: 1
-   Hosts Up: 1

### Observation

The Nmap host discovery scan successfully identified the default gateway
as reachable.

The `-sn` option performs host discovery without conducting a port scan.

No open ports or vulnerabilities were assessed during this step.

## Project Progress

-   [x] Identify Kali Linux network configuration.
-   [x] Identify default gateway.
-   [x] Perform initial gateway host discovery.
-   [ ] Perform subnet host discovery.
-   [ ] Discover open ports.
-   [ ] Identify running services and versions.
-   [ ] Prepare final reconnaissance report.

## Evidence

Command outputs and screenshots will be added here as the project
progresses.

## Ethical Considerations

All reconnaissance activities are performed within my own authorized
virtual lab environment.

Scanning systems without permission is not part of this project.

## Current Status 

**In Progress**

This project is part of my cybersecurity learning journey under KRYVEX,
focused on developing practical skills in network reconnaissance and
penetration testing.
