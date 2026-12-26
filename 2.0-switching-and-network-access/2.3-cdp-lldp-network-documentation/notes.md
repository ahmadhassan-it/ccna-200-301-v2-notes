# 2.3 Validate network documentation using CDP and LLDP

## The problem
The paper (network documentation) says one thing, but the cables may be different. CDP and LLDP ask the devices who is really connected.

## Words
| Word | Meaning |
|---|---|
| Network documentation | Written record of which device and port connect where |
| Neighbor | A directly connected device |
| CDP | Cisco Discovery Protocol. Made by Cisco |
| LLDP | Link Layer Discovery Protocol. Open standard (IEEE 802.1AB), many brands |
| Layer 2 | The switch and cable level. CDP and LLDP need no IP address to work |
| SVI | Switch virtual interface (interface vlan 1). Holds the management IP |
| IOS | The operating system on Cisco devices |
| Holdtime | Seconds left before a neighbor entry is deleted |

## How it works
A hello travels one cable only. The neighbor does not pass it on.

| | CDP | LLDP |
|---|---|---|
| Hello every | 60 s | 30 s |
| Hold time | 180 s | 120 s |
| Usual Cisco default | On | Off |
| Whole device | `cdp run` | `lldp run` |
| One port | `cdp enable` | `lldp transmit`, `lldp receive` |

Put `no` in front to turn a command off.

Seconds since the last hello = hold time - time shown. Example (CDP): 180 - 125 = 55 s.

## Show commands
| Command | Shows |
|---|---|
| `show cdp neighbors` | Name, ports, model, job |
| `show cdp neighbors detail` | Also IP address and IOS version |
| `show lldp neighbors` | LLDP neighbors |
| `show ip interface brief` | Which ports are up or down |

- Local Intrfce = **my** port. Port ID = **their** port.
- Capability: R = router, S = switch, I = IGMP (group traffic).

## How to check documentation
1. Take one line from the paper.
2. Find that port in the neighbor output.
3. Compare device name, their port (every number: G0/0 is not G0/0/0), IP and model.
4. Missing from the output? Do not delete it yet. Check: port up, CDP/LLDP on at both ends, device supports it.
5. In the output but not on the paper? Add it.

`down/down` = check the cable or far end. `administratively down` = someone typed `shutdown`.

## Lab
```mermaid
graph TD
  R1["R1<br/>192.168.10.1"] ---|"G0/0 - G0/1"| SW1["SW1<br/>192.168.10.2"]
  SW1 ---|"Fa0/1 - Fa0/1"| SW2["SW2<br/>192.168.10.3"]
  SW1 ---|"Fa0/10 - G0/0"| R2["R2 (provider)"]
```

Goal: CDP and LLDP between my own devices, and no hello from SW1 to the provider. Configs are in [configs](configs).

### Documentation table
| Device | My port | Neighbor | Their port |
|---|---|---|---|
| SW1 | G0/1 | R1 | G0/0 |
| SW1 | Fa0/1 | SW2 | Fa0/1 |
| SW1 | Fa0/10 | R2 (seen by LLDP) | G0/0 |
| SW2 | Fa0/1 | SW1 | Fa0/1 |

SW1 still sees R2 in LLDP because it only stopped **sending**. It does not see R2 in CDP because `no cdp enable` stops both directions.

## Screenshots
![Topology](screenshots/01-topology.png)
![SW1 CDP](screenshots/02-sw1-cdp.png)
![SW1 CDP detail](screenshots/03-sw1-cdp-detail.png)
![SW1 LLDP](screenshots/04-sw1-lldp.png)
![R2 does not see SW1](screenshots/05-r2-no-sw1.png)
![SW1 running config](screenshots/06-sw1-running-config.png)

## Problem I met
My Packet Tracer switch rejected `show running-config interface fa0/10`. I used `show running-config` and scrolled to the port.

## My mistakes to remember
- Holdtime is time **left**, not time passed.
- `lldp enable` is not a command. Use `lldp run`, then `transmit` / `receive` on the port.
- `no lldp run` turns LLDP off on the whole device.
- CDP can be turned off on one port: `no cdp enable`.
- An IP address in the output means `detail` was used.
- Answer every part of a question.
