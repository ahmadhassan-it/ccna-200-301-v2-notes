# 2.1 Configure network infrastructure connectivity (switch-to-switch and switch-to-router)

**Exam:** CCNA 200-301 v2.0 (live from Feb 3, 2027), Domain 2.0 Switching and Network Access.
**Status:** study notes by Ahmad. Lab proof (screenshots and configs) is listed in section 12. Commands should be verified in Jeremy's IT Lab videos or Cisco docs (see section 14).

Cisco's four sub-topics for 2.1:

| Code | Sub-topic |
|---|---|
| 2.1.a | Layer 2/Layer 3 physical interfaces |
| 2.1.b | Layer 2 802.1Q trunk interfaces |
| 2.1.c | Layer 2/Layer 3 LACP port-channel/EtherChannel |
| 2.1.d | Switch virtual interface (SVI) |

## 0. The map

```mermaid
flowchart TD
  T["2.1 Network infrastructure connectivity"]
  T --> A["2.1.a Layer 2 / Layer 3 physical interfaces"]
  T --> B["2.1.b 802.1Q trunks"]
  T --> C["2.1.c LACP EtherChannel, Layer 2 and Layer 3"]
  T --> D["2.1.d SVI"]
  A --> A1["switchport vs no switchport"]
  B --> B1["tag, native VLAN, allowed VLANs"]
  C --> C1["Port-channel, LACP modes, flags"]
  D --> D1["IP for a VLAN, gateway, ip routing"]
```

Colour convention in the diagrams: blue = PC, green = router, purple = switch.

---

## 1. Interface basics (the base for everything in 2.1)

### 1.1 Interface status words

`show ip interface brief` has two status columns: **Status** (Layer 1, the physical side) and **Protocol** (Layer 2).

| Status / Protocol | Meaning | Check first |
|---|---|---|
| up / up | Working | Nothing |
| administratively down / down | Someone typed `shutdown` | `no shutdown` inside that interface |
| down / down | No physical link | Cable, cable type, other end shut or off |
| up / down | Signal present but Layer 2 not working | On an SVI, wording depends on the switch. Check Cisco docs for your model |
| err-disabled (shown in `show interfaces status`) | Switch turned the port off because of a violation | Find the cause, then `shutdown` and `no shutdown` |

Router interfaces are **shut down by default**. Switch ports are **up by default**.

### 1.2 Cable rule

| Connection | Cable |
|---|---|
| Different device types (switch to PC, switch to router) | Straight-through |
| Same device types (switch to switch, PC to PC, router to router, router to PC) | Crossover |

Many real devices have auto-MDIX, so a wrong cable can still work. In Packet Tracer a wrong type can show a red link light.

### 1.3 Useful interface commands

```
interface gigabitEthernet 0/1                 ! enter one interface
interface range fastEthernet 0/1 - 3          ! enter several at once (hyphen, spaces around it)
description UPLINK-TO-SW1                     ! a label for humans
speed 100                                     ! set speed (Mbps)
duplex full                                   ! set duplex
shutdown                                      ! turn the interface off
no shutdown                                   ! turn the interface on
```

| Command (privileged EXEC) | What it shows |
|---|---|
| `show ip interface brief` | All interfaces, IP, Status, Protocol |
| `show interfaces status` | Switch ports: connected / notconnect / err-disabled, VLAN, duplex, speed |
| `show interfaces gigabitEthernet 0/1` | Full detail and counters |

### 1.4 Mode path (the habit)

Every fix has the same shape. Do not skip the mode line.

```
SW1> enable
SW1# configure terminal
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no shutdown
```

| Prompt | Mode |
|---|---|
| `SW1>` | User EXEC |
| `SW1#` | Privileged EXEC |
| `SW1(config)#` | Global configuration |
| `SW1(config-if)#` | Interface configuration |
| `SW1(config-if-range)#` | Interface range configuration |
| `SW1(config-vlan)#` | VLAN configuration |

`exit` goes back one level. `end` (or Ctrl+Z) goes back to privileged EXEC.

---

## 2. 2.1.a Layer 2 and Layer 3 physical interfaces

### 2.1 The problem

A switch port can do two different jobs. If you do not know which one a port has, you type the wrong commands.

### 2.2 The idea

A **Layer 2 port** moves frames inside one network (by MAC address). A **Layer 3 port** has its own IP address and works like a router port (by IP address).

```mermaid
flowchart TD
  P["Switch port"] --> Q{"Does the port need its own IP address?"}
  Q -- "No" --> L2["Layer 2 port: switchport, access or trunk"]
  Q -- "Yes" --> L3["Layer 3 (routed) port: no switchport, then ip address"]
```

### 2.3 Comparison

| | Layer 2 port | Layer 3 port |
|---|---|---|
| Default on a switch | Yes | No |
| Has an IP address | No | Yes |
| Belongs to a VLAN | Yes | No |
| Forwards by | MAC address | IP address (routing) |
| Command | `switchport` (default) | `no switchport` |

A **router** port is Layer 3 by default. A **switch** port is Layer 2 by default.

### 2.4 Layer 2 access port

```
SW2(config)# interface fastEthernet 0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
```

| Command | What it does |
|---|---|
| `switchport mode access` | Port connects one end device, no tag |
| `switchport access vlan 10` | Puts the port in VLAN 10 |

Create the VLAN first, on every switch that uses it:

```
SW2(config)# vlan 10
SW2(config-vlan)# name SALES
```

- A VLAN is **local to each switch**. Creating it on SW1 does not create it on SW2 (no VTP in this lab).
- Normal range VLANs: 1 to 1005. Extended range: 1006 to 4094.
- VLAN 1 and 1002 to 1005 exist by default and cannot be deleted.
- Check with `show vlan brief` (VLANs and their access ports).

### 2.5 Layer 3 (routed) port on a multilayer switch

```
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no switchport
SW1(config-if)# ip address 10.0.0.1 255.255.255.252
SW1(config-if)# no shutdown
```

| Command | What it does |
|---|---|
| `no switchport` | Turns the port from Layer 2 into Layer 3 |
| `ip address ...` | Only accepted after `no switchport` |
| `no shutdown` | Turns it on |

- A `/30` has 2 usable addresses. It is the normal size for one link between two devices.
- A multilayer switch needs `ip routing` (global config) to route between Layer 3 ports and SVIs.
- A Layer 2 only switch cannot do `no switchport`. In Packet Tracer the 2960 cannot. Use a 3560 (or similar multilayer) for the routed port and SVIs.

**Verify**

```
SW1# show interfaces gigabitEthernet 0/1 switchport
Name: Gi0/1
Switchport: Disabled          <-- Disabled = it is a Layer 3 port

SW1# show ip interface brief
GigabitEthernet0/1   10.0.0.1   YES manual up   up
```

`show interfaces status` shows the word `routed` in the VLAN column for a Layer 3 port.

### 2.6 Switch-to-router connections (ways to connect)

| Method | Switch side | Router side |
|---|---|---|
| Routed link | Layer 3 port (`no switchport`), IP in a /30 | Router port with an IP in the same /30, `no shutdown` |
| Access port to a VLAN | Layer 2 access port in a VLAN | Router port with an IP in that VLAN's subnet |
| Trunk (router on a stick) | Trunk port | Sub-interfaces with 802.1Q. Not named in the v2.0 topic list I have, so check where Cisco tests it |

### 2.7 Common mistake

People think: "I can type `ip address` on any switch port."
Really: on a Layer 2 port IOS rejects it. Type `no switchport` first.

### 2.8 Memory hook

**No switchport = no more switch. The port becomes a router port.**

---

## 3. 2.1.b Layer 2 802.1Q trunk interfaces

### 3.1 The problem

SW1 and SW2 both have VLAN 10 and VLAN 20. Without a trunk you need **one cable per VLAN**. With 15 VLANs that is 15 cables and 15 ports on each switch.

### 3.2 The idea

A **trunk** is one link that carries **many VLANs**. Each frame gets a small **tag** that says which VLAN it belongs to. The standard for the tag is **802.1Q**.

### 3.3 How a frame travels

```mermaid
sequenceDiagram
  participant PC1 as PC1 (VLAN 10)
  participant SW1
  participant SW2
  participant PC3 as PC3 (VLAN 10)
  PC1->>SW1: plain frame (access port)
  SW1->>SW2: frame plus 802.1Q tag (VLAN 10) on the trunk
  SW2->>PC3: tag removed, plain frame (access port)
```

- The tag exists **only on the trunk link**. PCs always send and receive plain frames.
- SW2 reads the tag to choose the right VLAN, then removes it, because the PC only understands plain frames.

### 3.4 The 802.1Q tag

```
| Dest MAC | Source MAC | [ 802.1Q TAG: 4 bytes ] | Type | Data | FCS |
```

| Part of the tag | Size | Meaning |
|---|---|---|
| TPID | 2 bytes | Marks the frame as tagged (0x8100) |
| Priority (PCP) | 3 bits | Class of service (priority) |
| DEI | 1 bit | Drop eligible indicator |
| VLAN ID | 12 bits | VLAN number. Usable: 1 to 4094 |

### 3.5 Native VLAN

- Frames of the **native VLAN** cross the trunk **without a tag**.
- Default native VLAN is **1**.
- **Both ends must use the same native VLAN.** If not, the switches show a native VLAN mismatch message and VLANs can leak into each other.
- Good practice: use an unused VLAN (for example 99) as native VLAN. Create that VLAN on every switch first.

### 3.6 Allowed VLANs

By default a trunk allows all VLANs. You can restrict it.

| Command | Effect |
|---|---|
| `switchport trunk allowed vlan 10,20` | The allowed list becomes **exactly** 10 and 20 (it **replaces** the old list) |
| `switchport trunk allowed vlan add 30` | Adds VLAN 30 to the existing list |
| `switchport trunk allowed vlan remove 30` | Removes VLAN 30 |
| `switchport trunk allowed vlan all` | Back to all VLANs |

Forgetting the word `add` deletes the other VLANs from the trunk. This is a classic mistake.

### 3.7 Configuration (do it on both ends)

```
SW1(config)# interface fastEthernet 0/3
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20
```

| Command | What it does |
|---|---|
| `switchport trunk encapsulation dot1q` | Chooses 802.1Q. Only needed on switches that also support the old ISL. A 2960 rejects it, so skip it there. On a 3560, `switchport mode trunk` can be rejected until you set this. |
| `switchport mode trunk` | Makes the port a trunk, always |
| `switchport trunk native vlan 99` | Native VLAN (untagged) |
| `switchport trunk allowed vlan 10,20` | Only these VLANs may cross |

### 3.8 DTP (related, not named in the v2.0 list)

DTP (Dynamic Trunking Protocol) is a Cisco feature that lets two ports agree to trunk.

| Port mode | Meaning |
|---|---|
| `switchport mode trunk` | Always trunk (still sends DTP messages) |
| `switchport mode access` | Always access |
| `switchport mode dynamic desirable` | Asks the other side to trunk |
| `switchport mode dynamic auto` | Trunks only if the other side asks |
| `switchport nonegotiate` | Turns DTP messages off |

- `auto` with `auto` = **no trunk** (both wait).
- `desirable` with `auto` or `desirable` = trunk.
- Good practice: set `switchport mode trunk` (or `access`) on purpose on both ends.
- The default mode on many Catalyst switches is `dynamic auto`. Check your model in Cisco docs.

### 3.9 Verify

```
SW1# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Fa0/3       on           802.1q         trunking      99

Port        Vlans allowed on trunk
Fa0/3       10,20

Port        Vlans allowed and active in management domain
Fa0/3       10,20

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/3       10,20
```

| Block | What it tells you |
|---|---|
| 1 (Mode, Status, Native vlan) | Is it a trunk and working? Is the native VLAN the same on both ends? |
| 2 (allowed on trunk) | The **setting** you typed |
| 3 (allowed and active) | Allowed **and** the VLAN exists on this switch |
| 4 (forwarding, not pruned) | Allowed, active and forwarding in spanning tree |

The lists get shorter from block 2 to block 4. A VLAN that disappears in block 3 does not exist on this switch.

Also useful: `show interfaces fastEthernet 0/3 switchport` (shows administrative mode, operational mode, native VLAN).

### 3.10 Troubleshooting flow

```mermaid
flowchart TD
  S["VLAN traffic does not cross the trunk"] --> A{"show interfaces trunk: is the port trunking?"}
  A -- "No" --> A1["switchport mode trunk on both ends. Check cable and port status"]
  A -- "Yes" --> B{"VLAN in allowed on trunk?"}
  B -- "No" --> B1["switchport trunk allowed vlan add ID"]
  B -- "Yes" --> C{"VLAN in allowed and active?"}
  C -- "No" --> C1["VLAN missing on this switch: create it with vlan ID"]
  C -- "Yes" --> D{"Same native VLAN on both ends?"}
  D -- "No" --> D1["Set the same native VLAN on both ends"]
  D -- "Yes" --> E["Check the access port VLAN and spanning tree"]
```

### 3.11 Common mistakes

- People think: "Native VLAN can be different on each end." Really: it must match.
- People think: "The tag goes all the way to the PC." Really: only on the trunk.
- People type `allowed vlan 30` and lose VLANs 10 and 20. Use `add`.
- Allowing a VLAN on the trunk does not create it. The VLAN must exist on each switch.

### 3.12 Memory hook

**Trunk = one cable, many VLANs, a 4-byte tag, removed at the other end.**

---

## 4. 2.1.c Layer 2 and Layer 3 LACP port-channel / EtherChannel

### 4.1 The problem

Two cables between two switches create a loop. Spanning Tree Protocol (STP) **blocks one cable**. You pay for 2 cables and use 1.

```mermaid
flowchart LR
  subgraph Before["Without EtherChannel"]
    A1["SW1"] ---|"cable 1: forwarding"| B1["SW2"]
    A1 ---|"cable 2: blocked by STP, backup only"| B1
  end
  subgraph After["With EtherChannel"]
    A2["SW1"] ---|"Port-channel 1: both cables carry traffic"| B2["SW2"]
  end
```

Why STP blocks: an Ethernet frame has no TTL, so a broadcast in a loop would circle forever (broadcast storm).

### 4.2 The idea

**EtherChannel** joins 2 to 8 physical ports into **one logical link** called a **Port-channel**. STP sees one link, so it blocks nothing. If one cable fails, the others keep working.

### 4.3 How a channel forms

| Method | Standard | Modes |
|---|---|---|
| **LACP** | Open standard (IEEE 802.3ad, now 802.1AX) | `active`, `passive` |
| PAgP | Cisco only | `desirable`, `auto` |
| Static | No protocol | `on` |

LACP mode pairs:

| SW1 | SW2 | Channel forms? |
|---|---|---|
| active | active | Yes |
| active | passive | Yes |
| passive | passive | **No** (both only answer, nobody starts) |

`on` does not form a channel with an LACP mode. Both ends should use the same method.

### 4.4 Rules for member ports

All member ports must match:

- Same speed and duplex
- Same Layer 2 or Layer 3 type
- Same VLAN or trunk settings (mode, native VLAN, allowed VLANs)

If not, the channel does not form or a port is **suspended**.

The `channel-group` number is **local**. SW1 can use group 1 and SW2 group 5. Using the same number is still good practice.

### 4.5 Layer 2 EtherChannel configuration

```
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20

SW2(config)# interface range gigabitEthernet 0/1 - 2
SW2(config-if-range)# channel-group 1 mode passive
SW2(config-if-range)# exit
SW2(config)# interface port-channel 1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk native vlan 99
SW2(config-if)# switchport trunk allowed vlan 10,20
```

| Command | What it does |
|---|---|
| `interface range ... - ...` | Selects the cables together |
| `channel-group 1 mode active` | Joins group 1 and uses LACP. It also **creates** `Port-channel 1`. |
| `interface port-channel 1` | The logical link. Put the trunk or access settings **here**. |

### 4.6 Layer 3 EtherChannel configuration (multilayer switch)

```
SW1(config)# interface port-channel 1
SW1(config-if)# no switchport
SW1(config-if)# ip address 10.0.0.1 255.255.255.252
SW1(config-if)# exit
SW1(config)# interface range gigabitEthernet 0/1 - 2
SW1(config-if-range)# no switchport
SW1(config-if-range)# channel-group 1 mode active
```

- `no switchport` goes in **two places**: the Port-channel and the member ports. A Layer 2 cable cannot join a Layer 3 channel.
- The IP address goes on the **Port-channel**, not on the cables.
- Verify this order in Cisco docs or in your lab.

### 4.7 Verify

```
SW1# show etherchannel summary
Flags:  D - down   P - bundled in port-channel
        I - stand-alone   s - suspended
        S - Layer2   U - in use   R - Layer3

Group  Port-channel  Protocol    Ports
1      Po1(SU)       LACP        Fa0/1(P)  Fa0/2(P)
```

| Flag | Meaning | Think of it as |
|---|---|---|
| `(P)` | Bundled in the channel | Present in class |
| `(D)` | Down | Absent (physical problem) |
| `(I)` | Stand-alone: up but not joined | Came to school but sits alone |
| `(s)` | Suspended: settings do not match | Sent home for the wrong uniform |
| `S` | Port-channel is Layer 2 | |
| `R` | Port-channel is Layer 3 | |
| `U` | In use | |

- Working Layer 2 channel: `Po1(SU)` with `(P)` members.
- Working Layer 3 channel: `Po1(RU)` with `(P)` members.

Other commands: `show etherchannel port-channel`, `show interfaces port-channel 1`, `show interfaces trunk` (the Port-channel should appear as the trunk, not the single cables).

### 4.8 Load balancing

- A switch picks a cable for each conversation using a **hash** of addresses (for example source and destination MAC or IP).
- **One conversation always uses one cable.** One big file over 4 x 1 Gbps still goes at 1 Gbps.
- Many conversations spread across the cables (likely, not always evenly).
- Units: small b = bit, big B = byte. Cables are in Gbps (gigabits per second). 1 byte = 8 bits.

### 4.9 Troubleshooting flow

```mermaid
flowchart TD
  S["Channel not working"] --> A["show etherchannel summary"]
  A --> B{"Member flag"}
  B -- "D" --> B1["Port down: cable, shutdown, other end"]
  B -- "I" --> B2["Up but not bundled: other end not using LACP, or passive and passive"]
  B -- "s" --> B3["Suspended: member settings do not match each other or the Port-channel"]
  B -- "P" --> B4["Bundled. Check trunk or VLAN settings on the Port-channel"]
```

### 4.10 Common mistakes

- People think: "2 cables of 1 Gbps give one download at 2 Gbps." Really: one conversation uses one cable.
- People think: "channel-group must be the same number on both switches." Really: it is local.
- People think: "passive and passive is fine." Really: nobody starts the talk, so no channel.
- Putting an IP on the member cables instead of the Port-channel (Layer 3).

### 4.11 Memory hook

**EtherChannel: many cables, one logical link, so STP does not block any.**

---

## 5. 2.1.d Switch virtual interface (SVI)

### 5.1 The problem

A Layer 2 port cannot have an IP address, and a VLAN is not a port. But a switch needs IP addresses for two jobs:

1. **Management:** so you can SSH or ping the switch.
2. **Routing between VLANs** on a multilayer switch.

### 5.2 The idea

An **SVI** is a **virtual Layer 3 interface for one VLAN**. It lives inside the switch. Its IP address is the **default gateway** for the hosts in that VLAN.

```mermaid
flowchart TD
  PC1["PC1: VLAN 10, gateway 192.168.10.1"] --> S1["SVI Vlan10: 192.168.10.1"]
  PC2["PC2: VLAN 20, gateway 192.168.20.1"] --> S2["SVI Vlan20: 192.168.20.1"]
  S1 --- R["Multilayer switch with ip routing: routes between the SVIs"]
  S2 --- R
  classDef pc fill:#d6e9ff,stroke:#1565c0,color:#000
  classDef sw fill:#e6dcf5,stroke:#6a1b9a,color:#000
  class PC1,PC2 pc
  class S1,S2,R sw
```

### 5.3 SVI, routed port and Layer 2 port

| | Layer 2 port | Routed port | SVI |
|---|---|---|---|
| Physical | Yes | Yes | **No** (virtual) |
| Has IP | No | Yes | Yes |
| Belongs to a VLAN | Yes | No | Is the Layer 3 side of one VLAN |
| Typical use | Hosts, trunks | Link to a router or another switch | Gateway for a VLAN, management IP |

### 5.4 Configuration (multilayer switch)

```
SW1(config)# ip routing
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# interface vlan 20
SW1(config-if)# ip address 192.168.20.1 255.255.255.0
SW1(config-if)# no shutdown
```

| Command | What it does |
|---|---|
| `ip routing` | Turns the switch into a router too (global config). Without it the SVIs do **not** route between VLANs. |
| `interface vlan 10` | Creates the SVI for VLAN 10. It does **not** create the VLAN. |
| `ip address ...` | The IP that hosts use as default gateway |
| `no shutdown` | Turns it on |

### 5.5 Management SVI on a Layer 2 switch

```
SW2(config)# interface vlan 99
SW2(config-if)# ip address 192.168.99.2 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip default-gateway 192.168.99.1
```

A Layer 2 switch does not route. `ip default-gateway` tells the switch itself where to send traffic for other networks.

### 5.6 When is an SVI up/up?

All three must be true:

1. The **VLAN exists** on this switch (`show vlan brief`).
2. At least one **port in that VLAN is up** (an access port, or a trunk that carries the VLAN).
3. The SVI is **not shut down**.

The exact words when check 1 or 2 fails (`down/down` or `up/down`) depend on the platform. Check your model.

### 5.7 Verify

```
SW1# show ip interface brief
Vlan10    192.168.10.1   YES manual  up   up
Vlan20    192.168.20.1   YES manual  up   up

SW1# show vlan brief
SW1# show ip route          ! each up SVI appears as a connected network
```

### 5.8 Troubleshooting flow

```mermaid
flowchart TD
  S["SVI is not up/up"] --> A{"show ip interface brief: administratively down?"}
  A -- "Yes" --> A1["interface vlan ID, then no shutdown"]
  A -- "No" --> B{"show vlan brief: does the VLAN exist?"}
  B -- "No" --> B1["Create it: vlan ID"]
  B -- "Yes" --> C{"Is any port in the VLAN up, or a trunk carrying it?"}
  C -- "No" --> C1["Connect or enable a port in the VLAN, or allow the VLAN on the trunk"]
  C -- "Yes" --> D["SVI is fine. If hosts still cannot cross VLANs, check ip routing and the host gateways"]
```

Rule for the fix: the name in the **first column** of the faulty line is the interface you enter. `Vlan20` becomes `interface vlan 20`, not the physical port of the PC.

### 5.9 Common mistakes

- People think: "`interface vlan 10` creates VLAN 10." Really: it creates only the SVI. The VLAN must exist.
- Forgetting `ip routing` on a multilayer switch. SVIs are up/up but VLANs cannot reach each other.
- Putting `no shutdown` on the host port when the SVI is the interface that is administratively down.
- Wrong host gateway. It must be the SVI IP of the host's own VLAN.

### 5.10 Memory hook

**SVI = the VLAN's own gate with a house number, inside the switch.**

---

## 6. How the four parts work together

A packet from PC1 (VLAN 10, on SW2) to PC4 (VLAN 20, on SW3):

```mermaid
sequenceDiagram
  participant PC1 as PC1 (VLAN 10)
  participant SW2
  participant SW1 as SW1 (multilayer)
  participant SW3
  participant PC4 as PC4 (VLAN 20)
  PC1->>SW2: frame to its gateway (access port, 2.1.a)
  SW2->>SW1: tagged VLAN 10 over Port-channel 1 (2.1.b and 2.1.c)
  Note over SW1: SVI Vlan10 receives it, routes to SVI Vlan20 (2.1.d)
  SW1->>SW3: tagged VLAN 20 over the trunk (2.1.b)
  SW3->>PC4: plain frame (access port, 2.1.a)
```

---

## 7. Lab: topology and plan

Packet Tracer lab with 8 devices.

```mermaid
flowchart TD
  R1["R1 (router)"] ---|"Gi0/1 routed, 10.0.0.0/30"| SW1["SW1 (3560 multilayer)"]
  SW1 ---|"Port-channel 1 (LACP): Fa0/1-2 to Gi0/1-2"| SW2["SW2 (2960)"]
  SW1 ---|"trunk: Fa0/3 to Gi0/1"| SW3["SW3 (2960)"]
  SW2 ---|"Fa0/1"| PC1["PC1 VLAN 10"]
  SW2 ---|"Fa0/2"| PC2["PC2 VLAN 20"]
  SW3 ---|"Fa0/1"| PC3["PC3 VLAN 10"]
  SW3 ---|"Fa0/2"| PC4["PC4 VLAN 20"]
  classDef router fill:#d4f5d4,stroke:#2e7d32,color:#000
  classDef sw fill:#e6dcf5,stroke:#6a1b9a,color:#000
  classDef pc fill:#d6e9ff,stroke:#1565c0,color:#000
  class R1 router
  class SW1,SW2,SW3 sw
  class PC1,PC2,PC3,PC4 pc
```

### 7.1 Cabling

| From | To | Cable |
|---|---|---|
| R1 G0/0 | SW1 Gi0/1 | Straight-through |
| SW1 Fa0/1 | SW2 Gi0/1 | Crossover |
| SW1 Fa0/2 | SW2 Gi0/2 | Crossover |
| SW1 Fa0/3 | SW3 Gi0/1 | Crossover |
| SW2 Fa0/1, Fa0/2 | PC1, PC2 | Straight-through |
| SW3 Fa0/1, Fa0/2 | PC3, PC4 | Straight-through |

SW1 uses FastEthernet ports to reach Gigabit ports on SW2 and SW3, so these links run at 100 Mbps. That is fine for a lab.

### 7.2 Addressing

| Device | Interface | Address |
|---|---|---|
| R1 | G0/0 | 10.0.0.2/30 |
| SW1 | Gi0/1 (routed) | 10.0.0.1/30 |
| SW1 | SVI Vlan10 | 192.168.10.1/24 |
| SW1 | SVI Vlan20 | 192.168.20.1/24 |
| PC1 | NIC | 192.168.10.11/24, gateway 192.168.10.1 |
| PC2 | NIC | 192.168.20.11/24, gateway 192.168.20.1 |
| PC3 | NIC | 192.168.10.12/24, gateway 192.168.10.1 |
| PC4 | NIC | 192.168.20.12/24, gateway 192.168.20.1 |

### 7.3 Goals

- [ ] 1. VLAN 10 (SALES) and VLAN 20 (HR) exist on SW1, SW2 and SW3
- [ ] 2. PC1 and PC3 in VLAN 10, PC2 and PC4 in VLAN 20 (access ports)
- [ ] 3. SW1 to SW2: 2 cables, one LACP channel (SW1 active, SW2 passive), one trunk, same native VLAN on both ends, only VLANs 10 and 20 allowed
- [ ] 4. SW1 to SW3: one trunk with the same settings
- [ ] 5. SW1 is the gateway for both VLANs (SVIs with `ip routing`). PC1 can ping PC4.
- [ ] 6. SW1 Gi0/1 is a routed port. SW1 can ping R1 (10.0.0.2).

Native VLAN used in my lab: **fill in (1 or 99)**.

### 7.4 Packet Tracer notes

- Use a 3560 multilayer for SW1. A 2960 cannot do `no switchport` or SVI routing.
- Link lights go amber first, then green after about a minute (spanning tree checks the port).
- The R1 link stays red until `no shutdown` on R1.
- The first ping can fail while the PC learns the MAC address (ARP). Run it again.

---

## 8. Reference configs (my plan, compare with your own)

Replace these with the real files from `configs/` when uploading.

**R1**
```
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
end
```

**SW1 (3560)**
```
enable
configure terminal
hostname SW1
ip routing
vlan 10
 name SALES
vlan 20
 name HR
vlan 99
 name NATIVE
interface gigabitEthernet 0/1
 no switchport
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface range fastEthernet 0/1 - 2
 channel-group 1 mode active
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
interface fastEthernet 0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
end
```

**SW2 (2960)**
```
enable
configure terminal
hostname SW2
vlan 10
 name SALES
vlan 20
 name HR
vlan 99
 name NATIVE
interface range gigabitEthernet 0/1 - 2
 channel-group 1 mode passive
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
end
```

**SW3 (2960)**
```
enable
configure terminal
hostname SW3
vlan 10
 name SALES
vlan 20
 name HR
vlan 99
 name NATIVE
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
end
```

---

## 9. Show commands cheat sheet (all in privileged EXEC)

| Command | Use it to see |
|---|---|
| `show ip interface brief` | Interface IP, Status, Protocol. SVI and routed port state. |
| `show interfaces status` | Switch ports: connected, notconnect, err-disabled, VLAN (or `routed`), speed, duplex |
| `show interfaces gi0/1 switchport` | Layer 2 or Layer 3 (`Switchport: Enabled/Disabled`), mode, native VLAN |
| `show vlan brief` | VLANs that exist and their access ports |
| `show interfaces trunk` | Trunk ports, native VLAN, allowed, active, forwarding VLANs |
| `show etherchannel summary` | Channel flags (P, D, I, s, S, R, U) and members |
| `show etherchannel port-channel` | Detail of the Port-channel |
| `show interfaces port-channel 1` | Status and counters of the logical interface |
| `show ip route` | Connected routes (SVIs, routed ports) |
| `ping` | End-to-end test |

---

## 10. Troubleshooting table

| Symptom | Likely cause | Command | Fix |
|---|---|---|---|
| Cannot type `ip address` on a switch port | Layer 2 port | `show interfaces X switchport` | `no switchport` |
| VLAN does not cross the trunk | Not in the allowed list | `show interfaces trunk` | `switchport trunk allowed vlan add ID` |
| VLAN is allowed but missing in the "allowed and active" block | VLAN does not exist on this switch | `show vlan brief` | `vlan ID` |
| Native VLAN mismatch message | Different native VLAN on the two ends | `show interfaces trunk` | Same native VLAN on both ends |
| Port is not a trunk | `auto` with `auto`, or access mode | `show interfaces trunk` | `switchport mode trunk` on both ends |
| Channel members show `(I)` | Other end not running LACP, or passive and passive | `show etherchannel summary` | Make one end `active`, configure the other end |
| Channel members show `(s)` | Member settings do not match | `show etherchannel summary`, compare `show running-config` | Make all member settings the same |
| Channel members show `(D)` | Physical problem or shutdown | `show interfaces status` | Fix cable or `no shutdown` |
| SVI administratively down | `shutdown` on the SVI | `show ip interface brief` | `interface vlan ID`, `no shutdown` |
| SVI down, not shut | VLAN missing or no active port in the VLAN | `show vlan brief`, `show interfaces status` | Create the VLAN, bring up a port or allow the VLAN on a trunk |
| SVIs up but VLANs cannot reach each other | `ip routing` missing, or wrong host gateway | `show ip route`, host IP settings | `ip routing`, correct gateway |
| Link light red on a router link | Router port is shut down | `show ip interface brief` on R1 | `no shutdown` |

---

## 11. Must memorize

- A switch port is **Layer 2 by default**. `no switchport` makes it Layer 3. Proof: `Switchport: Disabled`.
- 802.1Q tag = **4 bytes**. VLAN ID = **12 bits**. Usable VLANs **1 to 4094**. Normal range **1 to 1005**.
- Native VLAN default = **1**, sent **untagged**, must match on both ends.
- `switchport trunk allowed vlan 10,20` **replaces** the list. Use `add` to add one.
- `show interfaces trunk` has **4 blocks**. Block 3 needs the VLAN to exist on that switch.
- SVI: `interface vlan ID`. It does not create the VLAN. Needs `ip routing` to route. Up/up needs: VLAN exists + one active port + not shut down.
- EtherChannel: **2 to 8** ports. LACP: active+active, active+passive work. **passive+passive does not.**
- `channel-group 1 mode active`. The number is local. Members must match.
- Flags: `P` bundled, `D` down, `I` stand-alone, `s` suspended, `S` Layer 2, `R` Layer 3, `U` in use.
- Layer 3 channel: `no switchport` on the Port-channel **and** the members. The IP goes on the Port-channel.
- One conversation = one cable.
- Fix = **mode, then interface line, then command**. The interface is the name in the first column of the faulty line.

---

## 12. Lab proof (screenshots and configs)

Take these and save them with these names.

| File | Device and command | Must show |
|---|---|---|
| `screenshots/01-topology.png` | Packet Tracer workspace | All hostnames and port labels |
| `screenshots/02-sw1-etherchannel-summary.png` | SW1: `show etherchannel summary` | `Po1(SU)`, `Fa0/1(P)`, `Fa0/2(P)`, LACP |
| `screenshots/03-sw2-etherchannel-summary.png` | SW2: `show etherchannel summary` | `Po1(SU)`, `Gi0/1(P)`, `Gi0/2(P)`, LACP |
| `screenshots/04-sw1-interfaces-trunk.png` | SW1: `show interfaces trunk` | Po1 and Fa0/3 trunking, allowed 10,20, native VLAN |
| `screenshots/05-sw3-interfaces-trunk.png` | SW3: `show interfaces trunk` | Gi0/1 trunking, same native VLAN as SW1 |
| `screenshots/06-sw1-ip-interface-brief.png` | SW1: `show ip interface brief` | Vlan10, Vlan20, Gi0/1 up/up with IPs |
| `screenshots/07-sw2-vlan-brief.png` | SW2: `show vlan brief` | Fa0/1 in VLAN 10, Fa0/2 in VLAN 20 |
| `screenshots/08-sw3-vlan-brief.png` | SW3: `show vlan brief` | Fa0/1 in VLAN 10, Fa0/2 in VLAN 20 |
| `screenshots/09-sw1-ping-r1.png` | SW1: `ping 10.0.0.2` | 100 percent success |
| `screenshots/10-pc1-pings.png` | PC1 command prompt: ping 192.168.10.12, 192.168.20.11, 192.168.20.12 | Replies from all three |

Text files: `configs/r1.txt`, `configs/sw1.txt`, `configs/sw2.txt`, `configs/sw3.txt` (from `show running-config`).

Folder for GitHub: `2.1-network-infrastructure-connectivity/` with `notes.md`, `screenshots/`, `configs/`, and the `.pkt` file.

---

## 13. Exam angle and job angle

### 13.1 How Cisco may ask this (my own list, not real exam questions)

- **Config:** choose the right command sequence for a trunk, an EtherChannel (Layer 2 or Layer 3) or an SVI. Watch the mode, the interface line, and `add` versus replacing the list.
- **Show output:** read `show interfaces trunk` (which block loses the VLAN), `show etherchannel summary` (flags), `show ip interface brief` (status words).
- **Troubleshooting:** VLAN missing, VLAN not allowed, native VLAN mismatch, passive and passive, members do not match, SVI shut down or no active port, `ip routing` missing.
- **Wording to watch:** "administratively down" versus "down", "Layer 2" versus "Layer 3" channel, "replaces" versus "adds", which end must be `active`.

### 13.2 Job angle

- Uplinks between access and core switches are trunks. A wrong allowed list or native VLAN mismatch causes an outage for one VLAN.
- EtherChannel gives bandwidth and a backup between switches without STP blocking a cable.
- SVIs are the gateways for VLANs on core switches and the management IPs on access switches.

---

## 14. Things to verify in Jeremy's videos or Cisco docs

I am not fully sure about these. Check before relying on them.

- [ ] Exact status words of an SVI when the VLAN has no active port (`up/down` or `down/down`) on your model
- [ ] Default DTP mode on your switch model
- [ ] Whether your switch needs `switchport trunk encapsulation dot1q` (only switches that also support ISL)
- [ ] LACP limits: how many ports can be in one channel and how many are active (I believe up to 16 with 8 active, check docs)
- [ ] `port-channel load-balance` options and `show etherchannel load-balance` on your model
- [ ] `show lacp neighbor` and `show lacp internal` output
- [ ] The exact order for a Layer 3 EtherChannel on your platform
- [ ] Whether Packet Tracer's 3560 supports LACP exactly like real IOS
- [ ] Where router on a stick is tested in the v2.0 topic list

---

## 15. Mistakes I made while learning 2.1

1. Wrote fixes without the mode path (several times). Always: mode, interface line, command.
2. Typed `no shutdown` on the PC port instead of the SVI that was administratively down.
3. Used `show vlan brief` as proof when `show ip interface brief` was the test that showed the fault.
4. Gave the result but not the reason ("because...").
5. Mixed Gb and GB. Cables use gigabits per second.
6. Said `no switchport` goes only on the Port-channel. It also goes on the member ports (Layer 3 channel).
7. Forgot to create the native VLAN on every switch before using it.
8. Wrote `show vlan interface brief`. That is not a real command. It mixes `show vlan brief` and `show ip interface brief`.

---

## 16. Self-check (my own questions, answer before opening)

<details><summary>1. A switch port is Layer 2. You type <code>ip address</code> and IOS rejects it. Why, and what is the fix?</summary>

Layer 2 ports cannot hold an IP. In interface config mode type `no switchport` first. Proof: `show interfaces X switchport` shows `Switchport: Disabled`.
</details>

<details><summary>2. Where does the 802.1Q tag exist, and why is it removed?</summary>

Only on the trunk link. The receiving switch uses it to pick the VLAN, then removes it, because end devices only understand plain frames.
</details>

<details><summary>3. <code>show interfaces trunk</code> shows VLAN 10 in block 2 but not in block 3. Cause and fix?</summary>

VLAN 10 is allowed but does not exist on this switch. Create it: `configure terminal`, `vlan 10`.
</details>

<details><summary>4. You type <code>switchport trunk allowed vlan 30</code> on a trunk that carried 10 and 20. What happens?</summary>

The list is replaced, so only VLAN 30 is allowed. Use `allowed vlan add 30`.
</details>

<details><summary>5. What must be true for an SVI to be up/up?</summary>

The VLAN exists, one port in that VLAN is up (or a trunk carries it), and the SVI is not shut down.
</details>

<details><summary>6. SVIs are up/up but PC1 cannot reach PC2 in another VLAN. What do you check?</summary>

`ip routing` on the multilayer switch, and the default gateways on the PCs.
</details>

<details><summary>7. Both ends of a channel are <code>passive</code>. What flag do you expect on the members, and why?</summary>

`(I)` stand-alone. Both only answer, so nobody starts LACP and no channel forms.
</details>

<details><summary>8. One big file goes over a 4 x 1 Gbps EtherChannel. What is the best speed and why?</summary>

1 Gbps. One conversation hashes to one cable.
</details>

<details><summary>9. Where does <code>no switchport</code> go for a Layer 3 EtherChannel?</summary>

On the Port-channel and on the member ports. The IP address goes on the Port-channel.
</details>

<details><summary>10. Which interface do you enter to fix an SVI that shows "administratively down"?</summary>

The one named in the first column of that line, for example `Vlan20`, so `interface vlan 20`, then `no shutdown`.
</details>

---

## 17. Related topics (not part of 2.1)

- 2.2 Layer 2 port attributes for edge hosts (VLAN, PoE, port channel, LACP, voice VLAN)
- 2.3 CDP and LLDP (neighbour discovery, also shows native VLAN mismatch messages)
- 2.4 Troubleshooting with show commands, ping, traceroute
- 2.5 Rapid PVST+ (why STP blocks ports, root bridge, port states, PortFast, BPDU guard)

---

## 18. Lab screenshots (proof)

### 01 Topology

![01 topology](screenshots/01-topology.png)

### 02 SW1: show etherchannel summary

![02 sw1 etherchannel summary](screenshots/02-sw1-etherchannel-summary.png)

### 03 SW2: show etherchannel summary

![03 sw2 etherchannel summary](screenshots/03-sw2-etherchannel-summary.png)

### 04 SW1: show interfaces trunk

![04 sw1 interfaces trunk](screenshots/04-sw1-interfaces-trunk.png)

### 05 SW3: show interfaces trunk

![05 sw3 interfaces trunk](screenshots/05-sw3-interfaces-trunk.png)

### 06 SW1: show ip interface brief

![06 sw1 ip interface brief](screenshots/06-sw1-ip-interface-brief.png)

### 07 SW2: show vlan brief

![07 sw2 vlan brief](screenshots/07-sw2-vlan-brief.png)

### 08 SW3: show vlan brief

![08 sw3 vlan brief](screenshots/08-sw3-vlan-brief.png)

### 09 SW1: ping R1

![09 sw1 ping r1](screenshots/09-sw1-ping-r1.png)

### 10 PC1: three pings

![10 pc1 pings](screenshots/10-pc1-pings.png)
