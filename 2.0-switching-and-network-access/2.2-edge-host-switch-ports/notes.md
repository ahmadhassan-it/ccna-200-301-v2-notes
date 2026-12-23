# 2.2 Edge-host switch ports

**Status:** In progress. The lab is done and checked. The 10-question test and the level rating are still to add.

**Exam topic (my summary of v2.0 topic 2.2):** Configure Layer 2 switch port attributes for edge-host connectivity: VLAN, PoE, port channel, LACP. Devices: PC / printer / IoT, wireless APs, IP phones, virtualized hosts, network appliances.

---

## 1. The problem

A switch has many ports, but the devices on them are different. A PC needs one VLAN. A server with 3 VMs needs 3 VLANs. If every port is set the same way, some devices will not work.

**Idea in one sentence:** An edge port is a switch port where an end device connects. You choose its type by how many VLANs the device needs.

## 2. Access port or trunk

| | Access port | Trunk port |
|---|---|---|
| VLANs | One data VLAN | Many VLANs |
| On the cable | No tag | 802.1Q tag on frames |
| Used for | PC, printer, IoT, phone (+ voice VLAN) | Switch to switch, VM host, some APs |

- The 802.1Q tag is 4 bytes. Usable VLAN IDs are 1 to 4094.
- A trunk carries many VLANs but does **not** connect them. VLAN 10 and VLAN 20 talk only through Layer 3 (router or Layer 3 switch).
- Trunking works on Layer 2 switches. Inter-VLAN routing needs Layer 3.

## 3. Access port for PC, printer, IoT

```
SW1(config)# interface fastethernet 0/5
SW1(config-if)# description PC-Ali
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

- `switchport mode access` forces access mode (no trunk talk).
- `switchport access vlan 10` puts the port in VLAN 10. If you forget it, the port stays in VLAN 1.
- Many ports at once: `interface range fastethernet 0/5 - 10`
- Speed and duplex are `auto` by default. Do not set one side by hand and leave the other on auto (duplex mismatch on 10/100 ports: slow link, many errors).

Check:

```
SW1# show vlan brief
SW1# show interfaces status
SW1# show interfaces fastethernet 0/5 switchport
SW1# show interfaces description
```

- `show vlan brief` does not list trunk ports or port-channel members.
- In `show interfaces status`, `a-full` and `a-100` mean auto-negotiated.
- In `show interfaces switchport`: `Administrative Mode` is what you set, `Operational Mode` is what the port does now.

## 4. PoE (Power over Ethernet)

- The switch (PSE, power sourcing equipment) sends power on the same cable as data to a powered device (PD): IP phone, AP, camera.
- Steps on the port: detect, classify, power on. A normal PC is not detected, so it never gets power.

| Standard | Name | Max power per port |
|---|---|---|
| 802.3af | PoE | 15.4 W |
| 802.3at | PoE+ | 30 W |
| 802.3bt | PoE++ | 60 W (Type 3) or 90 W (Type 4) |

```
SW1(config-if)# power inline auto
SW1(config-if)# power inline never
SW1(config-if)# power inline static
SW1# show power inline
```

- `auto`: give power only if a PoE device is detected (default on PoE switches). `never`: no power. `static`: reserve power.
- `show power inline` shows the total budget and each port. `Oper off` with a PC is normal. `power-deny` means no budget left.
- **Packet Tracer limit:** the 2960 does not accept `power inline`. Error: `% Invalid input detected at '^' marker.` The `^` points to the first word the switch did not understand (here `power`, so the command does not exist on that switch).

## 5. IP phone and voice VLAN

- The phone has a small built-in switch. The PC plugs into the phone, the phone plugs into the switch.
- The switch tells the phone the voice VLAN by **CDP** (Cisco) or **LLDP-MED** (standard). CDP is on by default. LLDP is off by default (`lldp run` turns it on).
- Phone traffic is tagged with the voice VLAN. PC traffic is untagged and goes to the data VLAN.

```
SW1(config)# interface fastethernet 0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 100
```

- The port stays an **access** port. `switchport voice vlan <number>` is a fixed command. The number is your choice, the VLAN name does not matter.
- It adds the voice VLAN. It does not remove the data VLAN. If you forget `access vlan`, the PC lands in VLAN 1.
- Check: `show interfaces fastethernet 0/3 switchport` shows `Access Mode VLAN: 10` and `Voice VLAN: 100`. `Voice VLAN: none` means it is not set.
- Phone has no voice VLAN? Check the command, that VLAN 100 exists, and that CDP (or LLDP-MED) is running.

## 6. Wireless access points

| Case | Port type | Why |
|---|---|---|
| Autonomous AP, one VLAN | Access | One VLAN |
| Autonomous AP, many VLANs | Trunk | Many VLANs |
| Lightweight AP, local mode | Access, management VLAN | Client traffic goes inside the CAPWAP tunnel to the WLC |
| Lightweight AP, FlexConnect (local switching) | Trunk, native VLAN = AP management VLAN | The AP puts client traffic into VLANs itself |

- WLC = Wireless LAN Controller. CAPWAP = the tunnel between AP and WLC (UDP 5246 control, UDP 5247 data).
- For a local mode AP the port matches the AP's own VLAN, **not** the Wi-Fi clients' VLANs.

```
SW1(config)# interface fastethernet 0/12
SW1(config-if)# description AP VLAN
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 50
```

- In Packet Tracer the Access Point-PT is a standalone AP. Wireless clients land in the VLAN of the AP port (VLAN 50 here).

## 7. Virtualized host and network appliances

- A hypervisor (software that runs VMs) has a virtual switch inside. It tags each VM's frames. The physical port is a trunk.
- Appliances (firewall, WLC, load balancer): trunk if the device uses many VLANs on one cable, access if it uses one.

```
SW1(config)# interface fastethernet 0/10
SW1(config-if)# description VM HOST
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# switchport trunk allowed vlan add 40
```

- `switchport trunk allowed vlan 10,20,30` **replaces** the whole list.
- `switchport trunk allowed vlan add 40` **adds** to the list. Without `add`, the other VLANs are removed and their VMs lose the network.
- Order of words: `allowed vlan add 40` (not `allowed add vlan 40`). No spaces after commas.
- Check: `show interfaces trunk`.

## 8. Port-channel and LACP

- A port-channel (EtherChannel) bundles several cables into one logical link: more bandwidth and backup. STP sees one link.
- Traffic is split by conversation (hash). One single conversation uses one link only.

| Method | Standard? | Modes |
|---|---|---|
| LACP | Open standard | active, passive |
| PAgP | Cisco only | desirable, auto |
| Static | - | on |

- active + active and active + passive form a channel. **passive + passive does not.** LACP and PAgP do not work together.
- Up to 8 active ports in a bundle (Catalyst switches).
- Member ports must have the same settings (speed, duplex, access/trunk mode, native VLAN, allowed VLANs), or a port can be suspended.

```
SW1(config)# interface range gigabitethernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,50,100
```

Check: `show etherchannel summary`

| Flag | Meaning |
|---|---|
| S | Layer 2 |
| U | In use |
| D | Down |
| P | Bundled in the port-channel |
| I | Stand-alone |
| s | Suspended |

`Po1(SU)` with `(P)` ports is healthy. `Po1(SD)` with `(s)` or `(I)` is a problem. If you remove all member ports from a bundle, the Port-channel interface can disappear with its settings.

## 9. Side lesson: inter-VLAN routing

Router on a stick (one trunk to the router, one subinterface per VLAN):

```
R1(config)# interface gigabitethernet 0/0
R1(config-if)# no shutdown
R1(config-if)# interface gigabitethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
```

Layer 3 switch (SVI = virtual interface of a VLAN):

```
SW1(config)# ip routing
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.1 255.255.255.0
SW1(config-if)# no shutdown
```

- The SVI stays down until the VLAN exists and at least one port in it is up.
- The gateway of the PCs is the router subinterface IP or the SVI IP.

---

## 10. Lab 2.2

**Goal:** Configure edge ports for a PC, a phone with a PC behind it, an AP, a VM host, and an LACP link between two switches.

| Port | Device | Setting |
|---|---|---|
| SW1 Fa0/1 | PC1 | Access, VLAN 10 |
| SW1 Fa0/2 | PC2 | Access, VLAN 20 |
| SW1 Fa0/3 | IP phone + PC3 | Access VLAN 10, voice VLAN 100 |
| SW1 Fa0/12 | AP | Access, VLAN 50 |
| SW1 Fa0/10 | VM host (Server stand-in) | Trunk, allowed 10,20,30,40 |
| SW1 Gi0/1-2 and SW2 Gi0/1-2 | Link between switches | LACP Port-channel 1, trunk 10,20,50,100. SW1 active, SW2 passive |
| SW2 Fa0/1 | PC4 | Access, VLAN 10 |

Configs: see `configs/`. IP addresses: `configs/pc-ip-addresses.txt`.

**Notes about the lab:**

- The Packet Tracer 2960-24TT has only Fa0/1-24 and Gi0/1-2, so the VM host is on **Fa0/10**.
- The Server does not tag frames. Only the switch side (the trunk) is tested.
- The IP phone needs power in Packet Tracer (power adapter in the Physical tab), because the 2960 gives no PoE.
- `power inline auto` was not accepted (see the screenshot).

**Results:**

- PC1 pings PC3 (same VLAN, behind the phone) and PC4 (through the port-channel): works.
- PC1 pings PC2: fails, because VLAN 10 and VLAN 20 are different networks and there is no Layer 3 device.
- Wireless laptop, smartphone and printer are in VLAN 50 and cannot reach VLAN 10 (no Layer 3).
- `show etherchannel summary` on both switches: `Po1(SU)`, LACP, `Gig0/1(P)` and `Gig0/2(P)`.

## 11. Screenshots

![Topology](screenshots/00-topology-overview.png)

![SW1 show vlan brief](screenshots/01-sw1-vlan-brief.png)

![SW1 Fa0/3 switchport](screenshots/02-sw1-fa0-3-switchport.png)

![SW1 etherchannel summary](screenshots/03-sw1-etherchannel-summary.png)

![SW1 Fa0/10 running config](screenshots/04-sw1-fa0-10-running-config.png)

![PC1 pings](screenshots/05-pc1-pings.png)

![SW1 power inline error](screenshots/06-sw1-power-inline-error.png)

Screenshot 05 shows the pings to PC3 and PC4. The ping to PC2 fails (expected).

## 12. Mistakes I made (Mistake Log)

**While learning:**

1. I thought a trunk connects different VLANs. Truth: it carries many VLANs but does not connect them. Layer 3 does.
2. I joined `mode access` and `access vlan` in one line. Truth: two separate commands.
3. I thought a PC goes through detect, classify and power. Truth: detect fails for a PC, so the process stops.
4. I matched the AP port to the Wi-Fi clients' VLANs. Truth: a local mode AP port matches only the AP's management VLAN.
5. I wrote `allowed add vlan 40`. Truth: `allowed vlan add 40`.
6. I gave the flags of `show etherchannel summary` but not the command name.
7. I wrote `access` in the allowed-VLAN command. Truth: `switchport trunk allowed vlan ...` (access = one VLAN, trunk = a list).

**Found when reviewing my lab:**

- VLAN 40 was not added to the VM host trunk at first.
- Fa0/12 (access port) had leftover trunk lines (`trunk native vlan`, `trunk allowed vlan`).
- SW2 used `active` instead of `passive`, and its Port-channel did not allow VLAN 100.
- Some ports had no `description`.
- I typed the subnet mask in the printer's Default Gateway field.

## 13. Must memorize

- Access = one data VLAN, no tag. Trunk = many VLANs, 802.1Q tag (4 bytes).
- `switchport mode access`, `switchport access vlan <id>`, `switchport mode trunk`
- Forget `access vlan` = port stays in VLAN 1.
- `a-full` / `a-100` in `show interfaces status` = auto-negotiated.
- PoE: PSE gives power, PD receives. Detect, classify, power on.
- 802.3af 15.4 W, 802.3at 30 W, 802.3bt 60 W or 90 W.
- `power inline auto | never | static`, check with `show power inline`.
- `switchport voice vlan <id>`. Port stays access. Phone tagged, PC untagged.
- CDP = Cisco, LLDP-MED = standard. LLDP is off by default (`lldp run`).
- AP: autonomous one VLAN = access, many VLANs = trunk. Lightweight local mode = access. FlexConnect = trunk (native VLAN = AP management VLAN).
- CAPWAP = UDP 5246 and 5247.
- VM host with many VLANs = trunk.
- `allowed vlan 10,20,30` replaces. `allowed vlan add 40` adds.
- LACP = standard (active, passive). PAgP = Cisco (desirable, auto). `on` = static.
- active+active and active+passive work. passive+passive does not.
- `channel-group <n> mode active`, `interface port-channel <n>`, `show etherchannel summary`
- `SU` and `P` = healthy. `D`, `I`, `s` = problem.
- Up to 8 active ports in a bundle.

## 14. Word list

| Word | Simple meaning |
|---|---|
| Edge | The border of the network, where devices plug in |
| Port | One socket on the switch |
| VLAN | A separate virtual network inside a switch |
| Frame | One packet at Layer 2 |
| Tag / 802.1Q | A 4-byte label on a frame that says which VLAN it belongs to |
| Access port | Port for one VLAN, no tag |
| Trunk port | Port for many VLANs, with tags |
| Native VLAN | The VLAN whose frames go on a trunk without a tag |
| PoE | Power over Ethernet |
| PSE | The device that gives power (the switch) |
| PD | The device that receives power (phone, AP) |
| Voice VLAN | A VLAN for IP phone traffic on the same port as the PC |
| CDP | Cisco Discovery Protocol, tells neighbours who I am |
| LLDP-MED | Standard version of CDP for phones |
| AP | Access point, connects Wi-Fi devices to the wired network |
| WLC | Wireless LAN Controller, the boss of lightweight APs |
| CAPWAP | The tunnel between an AP and the WLC |
| Autonomous AP | An AP that works alone |
| Lightweight AP | An AP controlled by a WLC |
| FlexConnect | AP mode where the AP puts client traffic into VLANs itself |
| Hypervisor | Software that runs virtual machines |
| Virtual switch | A switch inside the hypervisor that connects the VMs |
| Port-channel / EtherChannel | Several cables bundled as one link |
| LACP | Open standard protocol to build a port-channel |
| PAgP | Cisco-only protocol to build a port-channel |
| SVI | Virtual interface of a VLAN on a Layer 3 switch |

## 15. My level (to add after the test)

Can explain / can configure / can troubleshoot: to be rated after the 10-question test.
