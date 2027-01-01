# CCNA 200-301 v2.0 Study Notes

My topic-by-topic study of the Cisco CCNA 200-301 **v2.0** exam topic list, in list order (1.1, 1.2, 1.3 ...).

Each topic folder has `notes.md`, and labs also have `configs/` and `screenshots/`. The notes are written so I can revise the whole lesson from zero:
the problem, the idea, diagrams, commands, show-output examples, common mistakes, my lab, a self-test, and my mistake log.

## How these notes are made

I study with an AI study coach (Claude, made by Anthropic). The coach explains each topic, tests me, checks my labs, and writes the first draft of the notes.
I do the labs myself in Cisco Packet Tracer, I answer the test questions in my own words, and the mistake logs show my real mistakes.
I read and edit every note before I publish it.

> These notes are **not** exam dumps, and they do not contain real exam questions.
> All practice questions are written by my study coach, and all show outputs are examples.
> The official topic wording is in Cisco's v2.0 exam topic list.

## How I study each topic

1. Test first (own words, no easy options), or learn first for a brand-new topic
2. Learn only what I got wrong, in small chunks
3. Lab from memory in Cisco Packet Tracer
4. Must-memorize list
5. Level check: can I explain it, configure it, troubleshoot it?
6. Write `notes.md`, check it for mistakes, then publish
7. Retest later (spaced review)

## Roadmap

Titles are my short names for the official topics. A ⭐ row is the capstone lab: one big lab for the whole domain.

### 1.0 Network Infrastructure and Connectivity (25%)

| Topic | Title | Status |
|---|---|---|
| 1.1 | [Interface and cable issues](1.0-network-infrastructure-and-connectivity/1.1-interface-and-cable-issues/notes.md) | Done |
| 1.2 | [Hypervisors, virtual machines and containers](1.0-network-infrastructure-and-connectivity/1.2-hypervisors-vms-and-containers/notes.md) | Done |
| 1.3 | [IPv4 addressing and subnetting](1.0-network-infrastructure-and-connectivity/1.3-ipv4-troubleshooting) | Done |
| 1.4 | [IPv6 troubleshooting](1.0-network-infrastructure-and-connectivity/1.4-ipv6-troubleshooting) | Done |
| 1.5 | [Wireless principles](1.0-network-infrastructure-and-connectivity/1.5-wireless-fundamentals) | Done |
| 1.6 | [Client connectivity troubleshooting](1.0-network-infrastructure-and-connectivity/1.6-client-connectivity-troubleshooting) | Done |
| 1.7 | [DHCPv4: server, relay and client](1.0-network-infrastructure-and-connectivity/1.7-dhcpv4) | Done |
| ⭐ | **[Capstone lab: Branch Office Network](1.0-network-infrastructure-and-connectivity/capstone-branch-office-lab/notes.md)** | Done |

### 2.0 Switching and Network Access (25%)

| Topic | Title | Status |
|---|---|---|
| 2.1 | [Switch-to-switch and switch-to-router connectivity](2.0-switching-and-network-access/2.1-network-infrastructure-connectivity/notes.md) | Done |
| 2.2 | [Layer 2 switch port attributes for edge hosts](2.0-switching-and-network-access/2.2-edge-host-switch-ports/notes.md) | Done |
| 2.3 | [CDP and LLDP](2.0-switching-and-network-access/2.3-cdp-lldp-network-documentation/notes.md) | Done |
| 2.4 | [Troubleshoot L2/L3 connectivity](2.0-switching-and-network-access/2.4-troubleshoot-l2-l3-connectivity/notes.md) | Done |
| 2.5 | [Rapid PVST+](2.0-switching-and-network-access/2.5-rapid-pvst/notes.md) | Done (guided lab) |
| ⭐ | **Capstone lab** | Not started |

### 3.0 IP Routing (20%)

| Topic | Title | Status |
|---|---|---|
| 3.1 | Routing table and next hop | Not started |
| 3.2 | IPv4 and IPv6 static routing | Not started |
| 3.3 | Single-area OSPFv2 and OSPFv3 | Not started |
| 3.4 | HSRP and VRRP (FHRP) | Not started |
| ⭐ | **Capstone lab** | Not started |

### 4.0 Network Services and Security (20%)

| Topic | Title | Status |
|---|---|---|
| 4.1 | Local usernames and AAA client | Not started |
| 4.2 | Secure file transfer for config and software | Not started |
| 4.3 | NAT / PAT | Not started |
| 4.4 | DNS record issues | Not started |
| 4.5 | IPsec VPNs | Not started |
| 4.6 | IPv4 ACLs | Not started |
| 4.7 | Layer 2 security features | Not started |
| ⭐ | **Capstone lab** | Not started |

### 5.0 AI, and Network Operations and Management (10%)

| Topic | Title | Status |
|---|---|---|
| 5.1 | Agentic AI in network operations | Not started |
| 5.2 | Prompts for generative AI | Not started |
| 5.3 | Network management approaches | Not started |
| 5.4 | SNMP | Not started |
| 5.5 | Configuration management (Ansible) | Not started |
| 5.6 | Syslog | Not started |
| ⭐ | **Capstone lab** | Not started |

## My earlier labs

My earlier lab notes (subnetting and VLAN labs) are in my other repo, [ccna-lab-notes](https://github.com/ahmadhassan-it/ccna-lab-notes). This repo is a fresh restart that follows the v2.0 exam topic list in order.
