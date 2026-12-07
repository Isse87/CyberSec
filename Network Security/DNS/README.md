# DNS — Domain Name System Security

## Overview

This module focuses on understanding DNS architecture, name resolution, DNS records, protocol security, attack mechanisms and defensive investigation through practical exercises in Kali Linux and Windows.

## Learning Objectives

- Understand the DNS hierarchy and delegation.
- Understand recursive and authoritative DNS servers.
- Analyze DNS queries and responses.
- Understand DNS record types and their security implications.
- Investigate suspicious DNS behavior.
- Understand DNSSEC and encrypted DNS.
- Develop DNS troubleshooting and investigation skills.

## DNS Architecture

| Component                | Responsibility |
|--------------------------|-------------------------------------------|
| DNS Client               | Requests DNS information                  |
| DNS Forwarder            | Forwards DNS requests to another resolver |
| Recursive Resolver       | Finds and caches DNS information          |
| Root DNS Server          | Provides TLD delegation                   |
| TLD DNS Server           | Provides domain delegation                |
| Authoritative DNS Server | Publishes official DNS records            |

## Laboratory Roadmap

| Lab| Topic                                  |status             |
|--- |---                                     |-------------------|
| 01 | Fundamentals and Hierarchy             | Theory Completed  |
| 02 | DNS Record Types                       | Pending           |
| 03 | Resolver and Transport Troubleshooting | Pending           |
| 04 | DNSSEC and Encrypted DNS               | Pending           |
| 05 | Traffic Analysis and Defensive Labs    | Pending           |
| 06 | Windows DNS Commands                   | Pending           |

## Lab 01 — Fundamentals and Hierarchy

### Commands Covered

| Command                  |     Purpose                      |
|--------------------------| ---------------------------------|
| `dig example.com`        | Standard DNS resolution          |
| `dig +trace example.com` | DNS hierarchy and delegation     |
| `dig example.com +short` | Concise DNS responses            |
| `nslookup example.com`   | DNS lookup                       |
| `host example.com`       | DNS record lookup                |
| `cat /etc/resolv.conf`   | DNS configuration inspection     |
| `getent hosts example.com` | Operating system name resolution 
| `dig -x 8.8.8.8`         | Reverse DNS resolution           |
| `traceroute example.com` | Network path investigation       |

### Security Topics

| Attack Scenario             | Security Concern                          |
|-----------------------------|-------------------------------------------|
| DNS Spoofing                |Forged DNS responses                       |
| DNS Cache Poisoning         | Manipulation of cached DNS records        |
| DNS Delegation Hijacking    | Unauthorized changes to domain delegation |
| DNS Configuration Hijacking | Unauthorized resolver configuration       |
| Rogue DHCP                  | Malicious network configuration           |
| Hosts-File Manipulation     | Unauthorized local hostname mappings      |
| Routing Anomalies           | Unexpected network paths                  |

### Investigation Techniques

- Compare DNS responses from different resolvers.
- Identify configured DNS endpoints.
- Identify root, TLD and authoritative DNS servers.
- Interpret DNS headers, flags and response codes.
- Distinguish authoritative and non-authoritative responses.
- Investigate network paths using traceroute.
- Distinguish verified evidence from potential attack indicators.

### Laboratory Outcome

Lab 01 covers the fundamental architecture of DNS and its relationship with network communication.

Practical results include standard DNS lookups, resolver comparisons, DNS hierarchy tracing, name server lookups and traceroute analysis.

All nine command topics have been studied. Some assigned practical outputs remain unverified.

## Study Materials

- [DNS Command Handbook](DNS_Command_Handbook_Plain.docx)
- [DNS Lab 01 — Detailed Study Guide](DNS_Lab_1_Study_Guide_Plain.docx)

## Laboratory Environment

- Kali Linux
- Windows
- VirtualBox
- Mobile hotspot
- Public DNS resolvers

## Ethical Scope

All practical exercises are conducted for educational and defensive security purposes using owned systems, authorized environments or ordinary public DNS queries.

## Next Laboratory

Lab 02 — DNS Record Types and Their Security Implications.
