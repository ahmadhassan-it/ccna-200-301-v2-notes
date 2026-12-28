# 2.4 Troubleshoot basic Layer 2 / Layer 3 connectivity

CCNA 200-301 v2.0. Goal: find where traffic stops, why, and prove the fix.

## 1. Method
1. Define: who cannot reach what?
2. Test and read the output (who replied, what it said).
3. Fix ONE thing.
4. Repeat the failed test.

Check bottom-up: cable/port, then VLAN/MAC, then IP/route.

- Switch forwards by MAC. Router forwards by destination IP.
- MAC addresses change at every router hop. IP addresses stay the same (without NAT).
- A same-network ping does not test the gateway, the router or the far side.
- The default gateway setting is used only for other networks.

## 2. Switch checks
| Command | Use |
|---|---|
| `show interfaces status` | Port state, VLAN, duplex, speed |
| `show interfaces fa0/1` | Error counters |
| `show mac address-table` | Which port a MAC is behind |
| `show vlan brief` | Access ports in each VLAN |
| `show interfaces trunk` | Trunks and allowed VLANs |

Status words:
- `connected`: link up (VLAN can still be wrong)
- `notconnect`: no link, check cable and other device
- `disabled`: `shutdown` was used
- `err-disabled`: switch blocked it. Fix the cause, then `shutdown`, `no shutdown`
- `a-full`, `a-100`: agreed by auto-negotiation

Counters:
- Rising CRC with no collisions: check cable or noise; also check duplex on both ends
- Duplex mismatch: full side shows CRC and runts; half side shows late collisions
- `clear counters fa0/1` starts counting again

MAC table:
- Learns from the SOURCE MAC, forwards by DESTINATION MAC
- Unknown destination: flood inside the VLAN, not back out the incoming port
- Default aging: 300 seconds
- Many MACs on one port often means another switch is behind it

## 3. Router checks
`show ip interface brief`

| Status / Protocol | Meaning |
|---|---|
| up / up | Working |
| administratively down / down | `shutdown` |
| down / down | Cable, or other end is off |
| up / down | Layer 2 problem |

`show ip route`
- C connected, L local, S static, S* default, O OSPF
- The longest (most exact) prefix that FITS wins
- Block range: start to start + size - 1. Example: .64/27 is .64 to .95
- Both directions need a route

`show arp`: IP to MAC. `Incomplete` = asked, no answer (check port, VLAN, device IP).

## 4. Logs
`show logging` (newest at the bottom). `terminal monitor` shows messages in SSH.

`%LINK-3-UPDOWN` = source %LINK, severity 3, event UPDOWN.
Down and up again and again = flapping.

| No | Name | No | Name |
|---|---|---|---|
| 0 | Emergency | 4 | Warning |
| 1 | Alert | 5 | Notification |
| 2 | Critical | 6 | Informational |
| 3 | Error | 7 | Debugging |

## 5. Ping and traceroute
- `!` reply, `.` timeout, `U` unreachable
- `ping 192.168.20.100 source 192.168.10.1` tests from the LAN address, so it tests the return route
- Windows: `tracert`. Cisco: `traceroute`
- TTL goes down by 1 at each router. At 0 the router drops the packet and reports
- `* * *` = no answer in time. It does not prove the device is dead

## 6. Packet capture
| You see | Look at |
|---|---|
| ARP request, no reply | Port, VLAN, is the gateway up? The ping has not left yet |
| Echo request, no reply | Routes both ways, filters |
| TCP SYN, then RST | Is the service running? Server firewall |

## 7. Lab

```mermaid
graph LR
  PC1[PC1 172.20.5.10] --- SW1[SW1 VLAN 15]
  PC2[PC2 172.20.5.11] --- SW1
  SW1 --- R1[R1 172.20.5.1 / 10.9.9.1]
  R1 --- R2[R2 10.9.9.2 / 10.50.0.1]
  R2 --- S[Server 10.50.0.10]
```

Three faults were planted with scripts. I also had build mistakes. I used one hint, near the end.

| Problem | Found with | Fix |
|---|---|---|
| Planted: SW1 Gi0/1 in VLAN 30 | VLAN check | VLAN 15 |
| Planted: R2 G0/0 shut down | R2 interface check | `no shutdown` |
| Planted: R2 route to 172.20.50.0 | `show ip route` | Route to 172.20.5.0/24 via 10.9.9.1 |
| Mine: Fa0/1 in VLAN 1 | VLAN check | VLAN 15 |
| Mine: no return route on R2 | `show ip route` | Added it |
| Mine: no route to server on R1 | "unreachable" from R1, `show ip route` | Route to 10.50.0.0/24 via 10.9.9.2 |

Failed ping (real output):
```
C:\>ping 10.50.0.10
Reply from 172.20.5.1: Destination host unreachable.
```
"Reply from" can still be a failure. Read who replied.

Wrong route on R2 (real output):
```
S       172.20.50.0/24 [1/0] via 10.9.9.1
```

Screenshots:

![Topology](screenshots/01-topology-full.png)
![VLAN fixed](screenshots/04-sw1-vlan-brief-fixed.png)
![R2 port up](screenshots/05-r2-g0-0-up.png)
![PC1 ping fixed](screenshots/07-pc1-ping-fixed.png)
![R2 route fixed](screenshots/08-r2-route-fixed.png)
![R1 route fixed](screenshots/09-r1-route-fixed.png)
![PC2 ping fixed](screenshots/10-pc2-ping-fixed.png)

## 8. My mistakes to watch
- Answering only part of a question
- Forgetting `end` before a `show` command
- Not reading who sent the reply
- Calling `down / down` a shutdown
- Not checking that an address fits inside the prefix

## 9. Words
- **ARP:** finds the MAC for an IP
- **Access port:** switch port in one VLAN
- **Trunk:** link that carries many VLANs
- **CRC:** check that a frame was not damaged
- **Runt / giant:** frame too small / too big
- **Duplex:** send and receive together (full) or in turns (half)
- **Flooding:** sending out all ports in the VLAN except the incoming one
- **Gateway:** router that leads to other networks
- **Static / default route:** typed by hand / used when nothing else fits
- **Syslog:** device log messages
- **ICMP:** message type used by ping
- **TTL:** hop counter in the IP packet
- **TCP SYN / RST:** "can we connect?" / "no, stop"
