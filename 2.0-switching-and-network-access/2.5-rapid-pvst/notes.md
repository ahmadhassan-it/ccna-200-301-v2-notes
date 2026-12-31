# 2.5 Rapid PVST+

> Guided Packet Tracer lab: I configured and tested it step by step with help.

## 1. Why STP exists
Extra links give backup, but make a loop. A frame has no TTL, so it can circle forever.
Result: broadcast storm, MAC table flapping, duplicate frames.
STP blocks one path and opens it if the working path fails.

**Rapid PVST+** = fast spanning tree (RSTP), one tree **per VLAN**, Cisco version.

## 2. Root bridge election
Lowest **Bridge ID** wins: priority first, then MAC.

- Default priority: 32768 + VLAN ID (VLAN 10 = 32778)
- Priority changes in steps of 4096
- MAC is hexadecimal: compare left to right, first difference wins (0-9 is lower than a-f)
- `root primary` usually sets 24576 (lower if needed). `root secondary` sets 28672

## 3. Port roles

| Role | Meaning | State |
|---|---|---|
| Root | My best path to the root | Forwarding |
| Designated | In charge of one link | Forwarding |
| Alternate | Spare path to the root | Discarding |
| Backup | Spare for my own designated port (hub) | Discarding |

All ports on the root bridge are normally designated.

## 4. Path cost (short method)

| Speed | Cost |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

Add the cost of every link to the root. Lowest total wins.
Tie: neighbour Bridge ID, then neighbour port priority (default 128), then neighbour port number.

## 5. Port states

| State | User traffic | Learns MACs |
|---|---|---|
| Discarding | No | No |
| Learning | No | Yes |
| Forwarding | Yes | Yes |

RSTP is fast because an alternate port can take over at once, and switches use
a proposal/agreement handshake. A port waiting on timers takes about 30 seconds.

## 6. Protection features

| Feature | Trigger | Result |
|---|---|---|
| PortFast | End-device port | Forwards at once |
| BPDU guard | Any BPDU | err-disabled. Remove cause, then `shutdown` / `no shutdown` |
| Root guard | A better BPDU | Blocked, recovers by itself |
| Loop guard | Expected BPDUs stop | Blocked, recovers when BPDUs return |

Loop guard was studied but **not** tested in this lab.

## 7. Lab

```mermaid
graph TD
  SW1 ---|"Gi0/1 to Gi0/1"| SW2
  SW1 ---|"Gi0/2 to Gi0/1"| SW3
  SW2 ---|"Gi0/2 to Gi0/2"| SW3
  SW2 ---|Fa0/5| PC1["PC1 192.168.10.1/24"]
  SW3 ---|Fa0/5| PC2["PC2 192.168.10.2/24"]
```

| VLAN | Root | Backup | Blocked port on SW3 |
|---|---|---|---|
| 10 | SW1 | SW2 | Gi0/2 |
| 20 | SW2 | SW1 | Gi0/1 |

## 8. Commands to check

| Command | Shows |
|---|---|
| `show spanning-tree vlan 10` | Root ID (the root), Bridge ID (this switch), port roles |
| `show interfaces trunk` | Trunks and their VLANs |
| `show cdp neighbors` | Which device is on each port |
| `show running-config` | Settings in use |

## 9. Fault I found
- **Symptom:** SW3 reached the VLAN 20 root (SW2) through SW1, cost 8 instead of 4.
- **Finding:** SW2 was the root, but its Gi0/2 showed `Altn BLK`. Trunk and config were correct.
- **Fix:** `shutdown` then `no shutdown` on SW2 Gi0/2.
- **Cause:** probably a Packet Tracer glitch. Not proven.

## 10. Root guard test
I set SW3 to priority 4096 for VLAN 10. SW1 stayed root and its Gi0/2 showed `BLK`.
After removing the priority, Gi0/2 returned to `FWD` without any change on SW1.

## 11. My mistakes (check before the exam)
- 9f is lower than aa
- Two 100 Mbps links = 19 + 19 = 38
- The blocked spare path is **alternate**, not backup
- Root ID is the root. Bridge ID is the switch I am on

## Screenshots
![Topology](screenshots/01-topology.png)
![SW1 root VLAN 10](screenshots/02-sw1-root-vlan10.png)
![SW2 root VLAN 20](screenshots/03-sw2-root-vlan20.png)
![SW3 blocked ports](screenshots/04-sw3-blocked-ports.png)
![Root guard recovered](screenshots/06-rootguard-recovered.png)
![Ping](screenshots/07-ping-success.png)
