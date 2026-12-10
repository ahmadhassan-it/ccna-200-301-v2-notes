# Domain 1.0 Capstone Lab: Branch Office Network

This is one lab that uses **all of topics 1.1 to 1.7**. It is also my **revision note** for the whole domain.
If I forget everything, I can read this one file instead of the 7 topic notes. For more detail on one topic, I use the links in section 4.

**Tool:** Cisco Packet Tracer. **Files in this folder:** `notes.md` (this file), `1.0-domain1-capstone.pkt`, `configs/` (4 device configs), `screenshots/`.

> I do not use real exam questions. All questions here are written by my study coach. Show outputs are from my own lab.

## Contents

1. [The lab at a glance](#1-the-lab-at-a-glance)
2. [The design (made before I touched Packet Tracer)](#2-the-design)
3. [How I built it, in order](#3-how-i-built-it-in-order)
4. [Revision: topics 1.1 to 1.7 with proof from this lab](#4-revision-topics-11-to-17-with-proof-from-this-lab)
5. [Proof that the network works](#5-proof-that-the-network-works)
6. [The 6 breaks: find the fault](#6-the-6-breaks-find-the-fault)
7. [Written answers (1.2 and 1.5)](#7-written-answers-12-and-15)
8. [My mistake log](#8-my-mistake-log)
9. [Packet Tracer limits I saw](#9-packet-tracer-limits-i-saw)
10. [Must memorize (all of 1.0)](#10-must-memorize-all-of-10)
11. [Quick self-check](#11-quick-self-check)
12. [What this lab does not prove](#12-what-this-lab-does-not-prove)

---

# 1. The lab at a glance

**The story:** a small branch office. R1 is the branch router. R2 is the head-office router. It gives out IP addresses (DHCP) and the server gives names (DNS). Wired PCs are on LAN A. Wi-Fi laptops are on LAN B.

![Final topology with all link lights](screenshots/01-topology-final.png)

```mermaid
flowchart LR
    PC1["PC1"]:::pc --- SW1["SW1"]:::sw
    PC2["PC2"]:::pc --- SW1
    SW1 -- "Link 1: Gi0/1 to G0/0 (100 full, manual)" --- R1["R1<br/>DHCP relay"]:::rt
    R1 -- "Link 3 WAN: G0/2 to G0/0" --- R2["R2<br/>DHCP server"]:::rt
    R1 -- "Link 2: G0/1 to Gi0/1" --- SW2["SW2"]:::sw
    SW2 -- "Link 5: Fa0/1 to Port 0" --- AP1["AP1"]:::ap
    AP1 -. "Wi-Fi Branch-WiFi" .- L1["Laptop1"]:::pc
    AP1 -. "Wi-Fi Branch-WiFi" .- L2["Laptop2"]:::pc
    R2 -- "Link 4: G0/1 to Fa0" --- S0["Server0<br/>DNS"]:::pc
    classDef pc fill:#dbeafe,stroke:#2563eb,color:#000
    classDef rt fill:#dcfce7,stroke:#16a34a,color:#000
    classDef sw fill:#ede9fe,stroke:#7c3aed,color:#000
    classDef ap fill:#ccfbf1,stroke:#0d9488,color:#000
```

Colours: blue = PC / laptop / server, green = router, purple = switch, teal = access point. Dashed line = Wi-Fi.

**Devices:** R1 and R2 (2911), SW1 and SW2 (2960), AP1 (Access Point-PT), PC1, PC2, Laptop1, Laptop2, Server0.

**Which topic does the lab prove?**

| Topic | What in the lab proves it |
|---|---|
| 1.1 Interface and cable issues | Cable choice on 7 links. Link 1 set manually to 100 Mbps full on both ends. |
| 1.2 Hypervisors, VMs, containers | Not possible in Packet Tracer. Written answers only (section 7). |
| 1.3 IPv4 | VLSM plan from one /24. Gateways. Static addresses. |
| 1.4 IPv6 | Static, link-local and EUI-64 addresses. `ipv6 unicast-routing`. |
| 1.5 Wireless | AP1 with SSID, channel, WPA2-PSK, AES. Two laptops on Wi-Fi. |
| 1.6 Client connectivity | The ladder. Pings by IP and by name. Breaks 2 to 6. |
| 1.7 DHCPv4 | R2 is the server, R1 is the relay. Two pools. |

---

# 2. The design

I made this plan **before** I opened Packet Tracer. Plan first, then build.

## 2.1 Links and cables

| Link | From | To | Cable | Why |
|---|---|---|---|---|
| 1 | R1 G0/0 | SW1 Gi0/1 | Straight-through | Router and switch are different kinds of port |
| 2 | R1 G0/1 | SW2 Gi0/1 | Straight-through | Router and switch |
| 3 | R1 G0/2 | R2 G0/0 | **Crossover** | Router and router are the same kind |
| 4 | R2 G0/1 | Server0 Fa0 | **Crossover** | Router and server are the same kind |
| 5 | SW2 Fa0/1 | AP1 Port 0 | Straight-through | Switch and AP |
| – | SW1 Fa0/1, Fa0/2 | PC1, PC2 | Straight-through | Switch and PC |
| – | Wi-Fi | Laptop1, Laptop2 to AP1 | No cable | Radio |

**Rule (I made a mistake on this, see section 8):** devices are in 2 groups.
- Group 1 (send on pins 1,2): PC, server, router, access point.
- Group 2 (send on pins 3,6): switch, hub.
- **Same group = crossover. Different group = straight-through.**
- Router and server have different names, but they are in the same group. So link 4 needs crossover.

**Link 1 rule:** speed and duplex set by hand on both ends: **100 Mbps, full duplex**. All other links stay on auto.

## 2.2 IPv4 plan (VLSM from `172.16.40.0/24`)

Rule: give the **biggest network first**, start at .0, leave **no gaps**, use the **smallest mask that fits**.

| Network | Hosts needed | Mask | Network address | First usable | Last usable | Broadcast |
|---|---|---|---|---|---|---|
| LAN A (SW1) | 50 | /26 = 255.255.255.192 | 172.16.40.0 | .1 | .62 | .63 |
| LAN B (SW2, Wi-Fi) | 25 | /27 = 255.255.255.224 | 172.16.40.64 | .65 | .94 | .95 |
| Server LAN | 10 | /28 = 255.255.255.240 | 172.16.40.96 | .97 | .110 | .111 |
| WAN (link 3) | 2 | /30 = 255.255.255.252 | 172.16.40.112 | .113 | .114 | .115 |

Free space left: `172.16.40.116` to `172.16.40.255`.

**Why biggest first:** a block must start at a multiple of its own size. If I put the small block first, the big block cannot start where the small one ended, and I waste addresses.

**How I found each mask:** usable hosts = 2^(host bits) − 2.
50 hosts: /26 gives 2^6 − 2 = 62. /27 gives only 30, too small. So /26.

## 2.3 Addresses on every interface

| Device and interface | IPv4 | Mask |
|---|---|---|
| R1 G0/0 (LAN A gateway) | 172.16.40.1 | 255.255.255.192 |
| R1 G0/1 (LAN B gateway) | 172.16.40.65 | 255.255.255.224 |
| R1 G0/2 (WAN) | 172.16.40.113 | 255.255.255.252 |
| R2 G0/0 (WAN) | 172.16.40.114 | 255.255.255.252 |
| R2 G0/1 (Server LAN gateway) | 172.16.40.97 | 255.255.255.240 |
| Server0 (static) | 172.16.40.98 | 255.255.255.240, gateway .97, DNS .98 |
| PC1, PC2, Laptop1, Laptop2 | from DHCP | |

**DNS address in the DHCP pools = Server0 = `172.16.40.98`.** (My first answer was `.110`, which is wrong. See section 8.)

## 2.4 IPv6 plan (`2001:db8:40::/48`)

| Network | Prefix | Subnet ID (group 4) |
|---|---|---|
| LAN A | `2001:db8:40:1::/64` | 1 |
| WAN (link 3) | `2001:db8:40:2::/64` | 2 |

| Device | Address |
|---|---|
| R1 G0/0 | `2001:DB8:40:1::1/64` and link-local `FE80::1` |
| R1 G0/2 | `2001:DB8:40:2::1/64` |
| R2 G0/0 | `2001:DB8:40:2::/64 eui-64` (built from the MAC) |
| PC1, PC2 | static `2001:DB8:40:1::10` and `::11`, `/64`, gateway `FE80::1` |

IPv6 is used only on LAN A and the WAN link. LAN B and the Server LAN use IPv4 only.

## 2.5 DHCP and DNS plan

- **R2 is the DHCP server.** Pools `LAN-A` and `LAN-B`.
- **R1 is the relay.** It has no pool. It has `ip helper-address` on G0/0 and G0/1.
- LAN A excluded: `.1` to `.10` (gateway + the next 9). So the first lease is `.11`.
- LAN B excluded: `.65` (gateway only).
- Server0: DNS service on, one A record: `www.vesta.lab` to `172.16.40.98`.

## 2.6 Wi-Fi plan

| Setting | Value |
|---|---|
| SSID | Branch-WiFi |
| Band and channel | 2.4 GHz, channel 11 |
| Security | WPA2-PSK, AES |
| Passphrase | branch2027 |

![AP1 wireless settings](screenshots/02-ap1-wireless-settings.png)

---

# 3. How I built it, in order

1. Place devices, set hostnames, cable all 7 links. Check link lights.
2. Make the IPv4 table on paper (section 2.2).
3. Set IPv4 on the 5 router interfaces and on Server0. Ping R1 to R2, and R2 to Server0.
4. Add static routes. R1 knows the Server LAN. R2 knows LAN A and LAN B.
5. Build DHCP on R2 (2 pools) and the relay on R1. Set PC1 to DHCP.
6. Add IPv6 on R1 and R2. Calculate the EUI-64 address by hand first. Set static IPv6 on PC1 and PC2.
7. Set up AP1. Join both laptops to Wi-Fi.
8. Set link 1 to 100 Mbps full duplex on both ends.
9. Turn on DNS on Server0. Add `www.vesta.lab`.
10. Run the final tests. Save all 4 configs (`copy running-config startup-config`).
11. Do the breaks in a **copy** of the file. Keep the clean file clean.

---

# 4. Revision: topics 1.1 to 1.7 with proof from this lab

For the long version of each topic, see: [1.1](../1.1-interface-and-cable-issues/notes.md) · [1.2](../1.2-hypervisors-vms-and-containers/notes.md) · [1.3](../1.3-ipv4-troubleshooting) · [1.4](../1.4-ipv6-troubleshooting) · [1.5](../1.5-wireless-fundamentals) · [1.6](../1.6-client-connectivity-troubleshooting) · [1.7](../1.7-dhcpv4).

## 4.1 Topic 1.1: Interface and cable issues

**The problem it solves:** a port can be "up" and still be slow or full of errors. I need to read the signs and know where to look.

**Duplex and speed**
- Full duplex: both sides send at the same time, no collisions. Half duplex: they take turns, collisions are possible.
- **Duplex mismatch:** the port stays **up/up**, but the link is slow and has errors.
- **Speed mismatch:** the link usually goes **down**.
- Best practice: both ends **auto**, or both ends **manual and equal**. Never one manual and one auto.
- Cisco gigabit (1000 Mbps) is full duplex only.

**Reading `show interfaces status`**

| Port | Status | Vlan | Duplex | Speed | Type |
|---|---|---|---|---|---|
| Gi0/1 | connected | 1 | full | 100 | 10/100/1000BaseTX |

- `a-full` and `a-100` (with `a-`) = the value came from **auto-negotiation**.
- No `a-` = the value was **typed by hand**.
- Plain `auto` = no link yet, only the setting.

**Error counters**
- **Half side** of a mismatch: collisions and **late collisions** (and FCS/alignment errors).
- **Full side** of a mismatch: **runts** and **CRC** errors, and 0 collisions.
- Frame size is 64 to 1518 bytes. Runt = too small. Giant = too big.
- Counters are **cumulative**. Save the old numbers, run `clear counters`, wait 5 to 10 minutes, look again. If the numbers rise, the fault is live.
- Hook: "Half side shouts collisions. Full side cries runts."

**Status words**

| Status | Meaning | Fix |
|---|---|---|
| `up/up` (connected) | Layers 1 and 2 work | Still check duplex and errors |
| `administratively down` / `disabled` | Someone typed `shutdown` | `no shutdown` |
| `notconnect` | No signal | Cable, plugs, other end, SFP type, length |
| `err-disabled` | The switch shut the port by itself | Find the reason (`show logging`), then `shutdown` and `no shutdown` |

**Copper**
- Maximum **100 m** per segment (the signal gets weaker: attenuation).
- 10/100 Mbps uses **2 pairs**. 1000BASE-T uses **4 pairs**.
- MDI (PC, router, AP): send on pins **1,2**, receive on **3,6**. MDIX (switch, hub): send on **3,6**, receive on **1,2**.
- Same kind of port = crossover. Different kind = straight-through. Gigabit crossover also swaps pins 4,5 and 7,8.
- **Auto-MDIX** fixes the cable type by itself. It needs speed and duplex on **auto**. Command: `mdix auto`.

**Fiber (not in this lab, but in the topic)**
- Single-mode: thin core, laser, goes far. Multimode: wider core, shorter distance.
- 1000BASE-SX: 850 nm, multimode only, about 550 m. 1000BASE-LX/LH: 1310 nm, up to 10 km single-mode. 1000BASE-EX: 40 km. 1000BASE-ZX: about 70 km.
- Both ends must use the **same SFP type**.
- dBm: **closer to zero = stronger**. Too weak and too strong are both bad. (The exact dBm ranges are in my 1.1 note, from the Cisco SFP data sheet. Check Cisco docs for other SFP types.)

**In this lab: link 1 set by hand**

```
R1(config)# interface g0/0
R1(config-if)# speed 100
R1(config-if)# duplex full

SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
```

- `interface g0/0` enters the port. Interface commands work only in `(config-if)#`.
- `speed 100` fixes the speed. `duplex full` fixes the duplex.

**Proof (SW1):**
```
SW1# show interfaces status
Gig0/1                       connected    1          full    100   10/100/1000BaseTX
```
There is no `a-` in front of `full` and `100`, so they were typed by hand. 

**Proof (R1):**
```
R1# show running-config | section GigabitEthernet0/0
interface GigabitEthernet0/0
 ip address 172.16.40.1 255.255.255.192
 ip helper-address 172.16.40.114
 duplex full
 speed 100
```
In Packet Tracer, `show interfaces g0/0` on R1 still said `link type is auto`, even though the config says manual. So when it matters, **check the config**, not only the show line.

**Common mistake:** "Same device type = crossover." The real rule is groups (section 2.1).

**Exam angle:** a question shows a link that is up but slow, with CRC or collision counters. Check speed and duplex on **both** ends.

**Job angle:** "the network is slow" tickets. I check the port counters first.

## 4.2 Topic 1.2: Hypervisors, virtual machines and containers

*(Cannot be built in Packet Tracer. Written answers are in section 7.)*

**The problem it solves:** one physical server doing one job wastes the hardware. A hypervisor lets one server run many separate servers.

- **Hypervisor** = software that creates and runs virtual machines (VMs).
- **Type 1:** runs directly on the **hardware**. Used in data centres. Example: VMware ESXi.
- **Type 2:** runs on a **host OS** (Windows, Linux). Used on laptops, for labs. Example: VirtualBox. If the host OS goes down, the VMs go down.

```
Type 1                 Type 2
VM1  VM2               VM1  VM2
Hypervisor             Hypervisor (an app)
Hardware               Host OS
                       Hardware
```

| | VM | Container |
|---|---|---|
| Has inside | App + its own full guest OS (own kernel) | App + its libraries only |
| Shares | The hardware (through the hypervisor) | The host OS **kernel** and the hardware |
| Size and start | Bigger, slower start | Smaller, faster start |
| Separation | Stronger | Weaker |

- A VM is software, so it can be copied or moved.
- **VM network path:** vNIC, vSwitch, uplink, physical NIC, physical switch. A vSwitch with no uplink = no outside network.
- Hook: VM = a house with its own kitchen. Container = a room in a shared flat.
- **Careful:** containers **start** faster and use less memory. Do not say they always **run** faster.

**Exam angle:** "which one shares the kernel?" Container. "Which one runs on the bare hardware?" Type 1.

## 4.3 Topic 1.3: IPv4 addressing and subnetting

**The problem it solves:** a host with a wrong address, mask or gateway cannot talk to others. I must find which part is wrong.

**Special addresses**
- Private: `10.0.0.0/8`, `172.16.0.0` to `172.31.255.255` (`/12`), `192.168.0.0/16`.
- Loopback `127.x.x.x`. APIPA `169.254.x.x`. Multicast `224` to `239`.
- Every part of an IPv4 address is 0 to 255.
- This lab uses `172.16.40.0/24`, which is **private** (it is inside 172.16 to 172.31).

**Subnet math (the block trick)**
- Host bits = 32 − slash number. Usable hosts = 2^(host bits) − 2.
- Block size = 256 − the interesting mask number.
- Mask numbers: 128, 192, 224, 240, 248, 252.

| Slash | Mask (4th number) | Block size | Usable hosts |
|---|---|---|---|
| /25 | 128 | 128 | 126 |
| /26 | 192 | 64 | 62 |
| /27 | 224 | 32 | 30 |
| /28 | 240 | 16 | 14 |
| /29 | 248 | 8 | 6 |
| /30 | 252 | 4 | 2 |

- Blocks start at a multiple of the block size. Count from 0.
- First address = network. Last address = broadcast. Neither is for a PC.
- Mask bigger than /24: the block moves to the **third** number.

**Worked example from this lab:** LAN B is /27, block size 32. Blocks: 0, 32, 64, 96... LAN B starts at .64. Network .64, first .65, last .94, broadcast .95.

**Same subnet or not**
- Same subnet = send directly. Different subnet = send to the **gateway**.
- The **gateway must be in the PC's own subnet**, and must be a real router address (not network or broadcast).

**APIPA:** `169.254.x.x` means the PC asked for DHCP and got no answer.

**TTL as a map (my lab)**

| Ping | TTL | What it tells me |
|---|---|---|
| PC1 to PC2 | 128 | Same LAN, no router. Windows PC start at 128. |
| Laptop1 to R1 (172.16.40.65) | 255 | The reply came from a router. Cisco routers start at 255. |
| PC1 to Laptop1 | 127 | 1 router between them (128 − 1). |
| Laptop2 to Server0 | 126 | 2 routers between them (128 − 2). |

(TTL start values: check Cisco docs. They depend on the device.)

**Common mistake:** "Subnet means the first address is the gateway." The gateway is whatever address I set on the router. I chose the first usable address by rule, but it is not forced.

**Exam angle:** "which address is valid for this host?" Find the block, then remove the network and broadcast addresses. Also: "why can this PC not reach its gateway?" Compare the PC's network (IP + mask) with the gateway.

**Job angle:** I plan the addresses on paper first. Wrong masks are the number one cause of "I can ping some devices but not others".

## 4.4 Topic 1.4: IPv6 addressing

**The problem it solves:** IPv4 addresses are nearly finished. IPv6 gives a huge number of addresses. I must read, shorten and check them.

**Format**
- 128 bits = 8 groups × 4 hex digits.
- Shortening: drop leading zeros in a group, and replace one run of all-zero groups with `::`. **Only one `::` per address.**
- No broadcast in IPv6. No letter O (it is the number 0).
- `/64` = a LAN. `/48` = a site. `/128` = one address.
- Digits to keep = prefix ÷ 4. LANs in a block = 2^(64 − prefix).

**Address types**

| Starts with | Type |
|---|---|
| `2` or `3` | Global unicast |
| `FC` or `FD` | Unique local (like IPv4 private) |
| `FE80` | Link-local (works on one link only, never routed) |
| `::1` | Loopback |
| `FF` | Multicast |

**Prefix in this lab:** `2001:db8:40:1::/64`. The first 4 groups are the **network**. The last 4 are the **host**. Group 4 is the **subnet ID**. LAN A = 1, WAN = 2.

**Router commands**
```
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address FE80::1 link-local
R1(config-if)# ipv6 address 2001:DB8:40:1::1/64

R2(config)# interface g0/0
R2(config-if)# ipv6 address 2001:DB8:40:2::/64 eui-64
```
- `ipv6 unicast-routing` turns on IPv6 **forwarding**. Without it, a router answers pings to its own address, but does not pass packets between networks.
- `link-local` after the address sets the link-local address by hand.
- `eui-64` builds the host part from the interface MAC.

**Modified EUI-64: my hand calculation for R2 G0/0**

| Step | Result |
|---|---|
| 1. MAC | `0030.A348.9C01` = `00 30 A3 48 9C 01` |
| 2. Cut in the middle | `00 30 A3` and `48 9C 01` |
| 3. Insert `FFFE` | `00 30 A3 FF FE 48 9C 01` |
| 4. Flip the **7th bit** of the first byte | `00` becomes `02` |
| 5. Join with the prefix | `2001:DB8:40:2:230:A3FF:FE48:9C01` |

- The 7th bit is the U/L bit. Flipping it turns `00` into `02`.
- `0230` is written as `230` (leading zero dropped).
- Real address on R2 matched my hand calculation.
- Hook: **cut, FFFE, flip the 7th bit.**

**Proof (interfaces):**
```
R2# show ipv6 interface brief
GigabitEthernet0/0         [up/up]
    FE80::230:A3FF:FE48:9C01
    2001:DB8:40:2:230:A3FF:FE48:9C01

R1# show ipv6 interface brief
GigabitEthernet0/0         [up/up]
    FE80::1
    2001:DB8:40:1::1
GigabitEthernet0/2         [up/up]
    FE80::207:ECFF:FE01:4103
    2001:DB8:40:2::1
```

**Proof (forwarding on):**
```
R1# show running-config | include ipv6 unicast-routing
ipv6 unicast-routing
R2# show running-config | include ipv6 unicast-routing
ipv6 unicast-routing
```

**Tests that passed:** PC1 to R1 (`2001:db8:40:1::1`) 4/4. R1 to R2 (EUI-64 address) 5/5. PC1 to PC2 by IPv6, 4/4.

**A test that failed on purpose:** PC1 to R2's EUI-64 address timed out. The request reached R2, but R2 had **no route back** to `2001:db8:40:1::/64`, so the reply was lost. The fix would be:
```
R2(config)# ipv6 route 2001:db8:40:1::/64 2001:db8:40:2::1
```
`ipv6 route` (not `ip route`) adds an IPv6 static route: destination prefix, then next hop (R1's WAN address). I did **not** add it, because the lab did not ask for it. (Check the syntax in Cisco docs or Jeremy's video.)

**Exam angle:** one-way ping failure often means a missing return route. Also: a wrong digit in the prefix (compare the first 4 groups, not the end).

**Job angle:** I check that a host and its router share the same prefix before I look at anything else.

## 4.5 Topic 1.5: Wireless principles

**The problem it solves:** Wi-Fi has no cable. Radio is shared, can be disturbed, and anyone nearby can hear it.

**Radio basics**
- Frequency (waves per second, Hz), wavelength (length of one wave), amplitude (height = strength).
- **Higher frequency = shorter wavelength = less range through walls.**
- Signal strength is in **dBm**. Closer to 0 is stronger. −40 dBm is **stronger** than −70 dBm.
- +3 dB = power doubles. −3 dB = power halves. +10 dB = 10 times. −10 dB = one tenth.
- **Wi-Fi is half duplex:** one device sends at a time on one channel.

**Bands**

| Band | Range through walls | Crowding | Devices |
|---|---|---|---|
| 2.4 GHz | Best | High | Almost every device |
| 5 GHz | Medium | Medium | Most modern devices |
| 6 GHz | Weakest | Low | Only newer (Wi-Fi 6E / 7) |

**Channels**
- A channel is one lane in a band.
- 2.4 GHz channels are about 22 MHz wide, but their centres are only 5 MHz apart. So they overlap. Only **1, 6 and 11** do not overlap.
- 5 GHz has many more non-overlapping channels.
- Two APs on the **same** channel take turns (slower, not garbled). Two APs on **overlapping different** channels mix their signals, which is usually worse.
- In this lab AP1 uses channel 11.

**Interference and SNR**
- Wi-Fi interference: neighbour APs on the same or overlapping channel.
- Non-Wi-Fi interference: microwave ovens, Bluetooth, cordless phones. They mostly hit 2.4 GHz.
- **Security (WPA2/WPA3) does not fix interference.**
- **SNR (dB) = signal (dBm) − noise (dBm).** Higher is better.
  - Signal −60, noise −90: SNR = 30 dB (good).
  - Signal −60, noise −70: SNR = 10 dB (bad).

**Security**

| Protocol | Encryption |
|---|---|
| WEP | RC4 (broken, never use) |
| WPA | TKIP (old, avoid) |
| WPA2 | AES-CCMP (very common) |
| WPA3 | SAE handshake (newest, best) |

- **Personal:** one shared password (PSK). **Enterprise:** each person has a login, checked by a RADIUS server with 802.1X.
- Hiding the SSID or MAC filtering is **not** real security.

**What a client needs to join:** the same **SSID**, the same **security type**, and the right **passphrase**. If one is wrong, the client does not join and it ends up with a `169.254.x.x` address.

![Laptop1 IP settings on Wi-Fi](screenshots/04-laptop1-ip-settings.png)

**Proof:** Laptop1 got `172.16.40.67`, mask `255.255.255.224`, gateway `.65`, DNS `.98`. Laptop2 got `.68`. Laptop1 pinged `.65` 4/4. Laptop2 pinged Server0 4/4 with TTL 126.

**Common mistake:** "5 GHz is always better." It is faster, but loses strength faster through walls.

**Exam angle:** "which channel is best?" Pick from 1, 6, 11 the one that is least used. "Which change fixes cordless phone interference?" Move to 5 GHz or change the channel, not the security type.

## 4.6 Topic 1.6: Client connectivity troubleshooting

**The problem it solves:** "the internet is not working" can mean 10 different faults. If I check in order, I find the fault fast.

**The ladder (L-I-G-P-N): check from the bottom up. The answer is the lowest broken rung.**

```mermaid
flowchart TD
    A["1 Link: is the cable or Wi-Fi connected?"] --> B["2 IP: does the host have a good address?"]
    B --> C["3 Gateway: can I ping my gateway?"]
    C --> D["4 Public IP: can I ping beyond my router?"]
    D --> E["5 Name: does ping by name work?"]
```

| Step | Test | If it fails, think |
|---|---|---|
| 1 Link | Cable light. Wi-Fi: `netsh wlan show interfaces`. Switch: `show interfaces status` | Cable, shut port, Wi-Fi password or security, weak signal |
| 2 IP | `ipconfig` | DHCP failed (169.254.x.x) or wrong static IP |
| 3 Gateway | `ping <gateway>` | Wrong mask, gateway, network or VLAN |
| 4 Public IP | `ping 8.8.8.8` | Router uplink or ISP |
| 5 Name | `ping name`, `nslookup` | DNS server wrong or dead |

- Hook: Link, IP, Gateway, Public, Name. Faults: Cable, DHCP, Mask, ISP, DNS.

**The 4 client settings:** IP, mask, gateway, DNS.

| Wrong setting | What I see |
|---|---|
| IP | `169.254.x.x`, or on the wrong network |
| Mask | Local devices look far away, or far ones look local |
| Gateway | Local works, outside fails |
| DNS | Ping by IP works, ping by name fails |

- **DNS is only for names.** A ping to an IP address never uses DNS.
- Reading a ping failure: "Reply from X: Destination host unreachable" names the device that gave up (X). "Request timed out" names nobody.
- The **first ping** often times out. That is ARP (the sender learns the MAC address). It is normal. A fault shows as timeouts all the time.

**Commands**
- Windows: `ipconfig /all`, `ipconfig /release`, `ipconfig /renew`, `ping`, `tracert`, `arp -a`, `nslookup`, `ipconfig /flushdns`, `netsh wlan show interfaces`.
- Linux: `ip addr`, `ip route`, `ping -c 4`, `traceroute`.
- Switch: `show interfaces status`, `show vlan brief`. Router: `show ip interface brief`.
- Ping order: `127.0.0.1`, own IP, gateway, then beyond.

**Where each break sits on the ladder**

| Break | Lowest broken rung |
|---|---|
| 2 (wrong static IP) | 2 IP (and the gateway is in a different network) |
| 3 (wrong IPv6 prefix) | 2 IP |
| 4 (wrong Wi-Fi passphrase) | 1 Link (the laptop is not joined) |
| 5 (no DHCP relay) | 2 IP (`169.254.x.x`), and the cause is upstream |
| 6 (wrong DNS in the pool) | 5 Name |
| 1 (duplex mismatch) | 1 Link, speed and duplex (cannot be shown in Packet Tracer) |

**Exam angle:** read what the ping or the `ipconfig` shows, then name the lowest rung. Watch for "can ping IP, cannot ping name" (DNS) and "169.254" (DHCP).

**Job angle:** a user call. I ask, in order: "is the cable or Wi-Fi connected? what address do you have? can you reach the gateway?"

## 4.7 Topic 1.7: DHCPv4

**The problem it solves:** typing an address on every PC is slow and causes mistakes. DHCP gives addresses automatically.

**DORA**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as DHCP server
    C->>S: 1. Discover (broadcast)
    S->>C: 2. Offer
    C->>S: 3. Request
    S->>C: 4. Acknowledge
```

- **D**iscover, **O**ffer, **R**equest, **A**cknowledge.
- Ports: server **UDP 67**, client **UDP 68**.
- Discover: source `0.0.0.0`, destination `255.255.255.255`.
- DHCP gives: IP, mask, gateway, DNS. If no server answers, Windows gives itself `169.254.x.x` (APIPA).
- Lease timers: T1 (renew) at 50%, T2 (rebind) at 87.5%.

**Why a relay is needed:** the Discover is a **broadcast**. A router does **not** pass broadcasts to other networks. In this lab the server (R2) is on the other side of R1. So R1 turns the broadcast into a direct message to the server. That is `ip helper-address`.

**The server config on R2**
```
R2(config)# ip dhcp excluded-address 172.16.40.1 172.16.40.10
R2(config)# ip dhcp excluded-address 172.16.40.65
R2(config)# ip dhcp pool LAN-A
R2(dhcp-config)# network 172.16.40.0 255.255.255.192
R2(dhcp-config)# default-router 172.16.40.1
R2(dhcp-config)# dns-server 172.16.40.98
R2(dhcp-config)# ip dhcp pool LAN-B
R2(dhcp-config)# network 172.16.40.64 255.255.255.224
R2(dhcp-config)# default-router 172.16.40.65
R2(dhcp-config)# dns-server 172.16.40.98
```
- `ip dhcp excluded-address FIRST [LAST]` keeps addresses out of the pool. Do it **first**.
- `network NET MASK` sets the pool range. `default-router` = the gateway. `dns-server` = the DNS address.

**The relay config on R1 (on the interface facing the clients)**
```
R1(config)# interface g0/0
R1(config-if)# ip helper-address 172.16.40.114
R1(config)# interface g0/1
R1(config-if)# ip helper-address 172.16.40.114
```
- The relay goes on the interface that faces the **clients**. The address is the **server** (R2's WAN address).
- **How the server picks the pool:** the relay writes its client-facing address in the request (called `giaddr`). R2 checks which pool matches it. A request from R1 G0/0 has `172.16.40.1`, so R2 uses `LAN-A`. A request from G0/1 has `172.16.40.65`, so R2 uses `LAN-B`.

**Proof (PC1 got the first address after the excluded range):**
```
PC1: IPv4 172.16.40.11   Mask 255.255.255.192   Gateway 172.16.40.1   DNS 172.16.40.98
```
![PC1 IP settings](screenshots/03-pc1-ip-settings.png)

```
R2# show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
172.16.40.12     0030.A3B8.9EA3           --                     Automatic
172.16.40.11     00D0.BAA7.959C           --                     Automatic
172.16.40.66     00E0.F9B4.8D99           --                     Automatic
172.16.40.67     0060.702B.C643           --                     Automatic
172.16.40.68     0060.5CBD.04C0           --                     Automatic
```
- `.11` and `.12` are PC1 and PC2. They start at `.11` because `.1` to `.10` are excluded.
- `.67` and `.68` are Laptop1 and Laptop2.

**Other commands:** `show ip dhcp pool`, `show ip dhcp conflict`. A router can be a DHCP **client** with `ip address dhcp` and `no shutdown` (not used in this lab).

**Common mistake:** putting the helper address on the server side, or using the wrong IP. It must be on the **client-facing** interface and point to the **server**.

**Exam angle:** "clients get 169.254 on one VLAN or LAN only" means check the relay on that LAN's gateway interface. Check the helper address too.

**Job angle:** when a new user cannot get an address, I check the lease table, the pool and the relay.

---

# 5. Proof that the network works

## 5.1 Final tests (all passed)

| Test | Result |
|---|---|
| R1 to R2 WAN (`172.16.40.114`) | 5/5 |
| R2 to Server0 (`172.16.40.98`) | 5/5 |
| R1 to Server0 | 5/5 |
| R2 to R1 G0/0 and G0/1 | 5/5 each |
| PC1 to PC2 (IPv4 `172.16.40.12`) | 4/4 |
| PC1 to Laptop1 (`172.16.40.67`) | 4/4, TTL 127 |
| Laptop1 to gateway (`172.16.40.65`) | 4/4, TTL 255 |
| Laptop2 to Server0 | 4/4, TTL 126 |
| PC1 to `www.vesta.lab` (by name) | 4/4, resolved to `172.16.40.98` |
| PC1 to R1 by IPv6 | 4/4 |
| R1 to R2 by IPv6 (EUI-64) | 5/5 |

```
C:\> ping www.vesta.lab

Pinging 172.16.40.98 with 32 bytes of data:
Reply from 172.16.40.98: bytes=32 time<1ms TTL=126
...
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```
This is the most important test. PC1 turned a **name** into an address, so DNS, the DHCP pool's DNS setting, and routing all work.

## 5.2 Routing tables (static routes only)

```
R1# show ip route
S       172.16.40.96/28 [1/0] via 172.16.40.114
C       172.16.40.0/26 is directly connected, GigabitEthernet0/0
C       172.16.40.64/27 is directly connected, GigabitEthernet0/1
C       172.16.40.112/30 is directly connected, GigabitEthernet0/2

R2# show ip route
S       172.16.40.0/26 [1/0] via 172.16.40.113
S       172.16.40.64/27 [1/0] via 172.16.40.113
C       172.16.40.96/28 is directly connected, GigabitEthernet0/1
C       172.16.40.112/30 is directly connected, GigabitEthernet0/0
```
- `C` = connected network. `L` = local address. `S` = static route.
- R1 needs one route (to the Server LAN). R2 needs two (LAN A and LAN B), both via R1's WAN address `.113`.
- Without these, each router knows only its own connected networks.

## 5.3 DNS

![Server0 DNS records](screenshots/05-server0-dns-records.png)

DNS service **On**, one A record: `www.vesta.lab` to `172.16.40.98`. (Note: managing DNS records is topic 4.4. In 1.0 I only need the client side to work.)

Configs of all 4 devices are in the `configs/` folder: `r1.txt`, `r2.txt`, `sw1.txt`, `sw2.txt`.

---

# 6. The 6 breaks: find the fault

Method for every break: use the **ladder** (section 4.6), do not read the config first, find the lowest broken rung. Send 4 answers: which step, which setting and value, the fix with the mode path, the proof.

| # | Topic | Break | Result |
|---|---|---|---|
| 1 | 1.1 | Duplex mismatch | Not possible in Packet Tracer (see 6.1) |
| 2 | 1.3 | Wrong static IPv4 on PC2 | Found and fixed |
| 3 | 1.4 | Typo in the IPv6 subnet ID on PC1 | Found and fixed |
| 4 | 1.5 | Wrong Wi-Fi passphrase | Found and fixed |
| 5 | 1.7 | DHCP relay removed from R1 G0/1 | Found and fixed |
| 6 | 1.6 | Wrong DNS address in the DHCP pool | Found and fixed |

## 6.1 Break 1: duplex mismatch (1.1)

**What I tried:** set `duplex half` on the gigabit link 1 (R1 G0/0 and SW1 Gi0/1), both with `speed 100` already set.

**What Packet Tracer said (on both SW1 and R1):**
```
%Duplex cannot be set to half when speed autonegotiation subset contains 1Gbps.
```
So I tried a Fast Ethernet link, with half duplex on one side. The ping **still worked**.

![Packet Tracer refuses half duplex on the gigabit port](screenshots/break1-1-pt-error.png)

**What I learned:**
- This break does **not** work in Packet Tracer. I believe it does not simulate the damage of a mismatch. It keeps the settings but does not show collisions or CRC errors.
- On **real devices** a mismatch gives: port **up/up**, slow traffic, **collisions and late collisions** on the half side, **runts and CRC** on the full side.
- The way to find it: compare the duplex on **both ends** (`show interfaces status`, or the port settings on the PC), then read the counters. Fix: set both ends to **auto**, or both **manual and equal**.
- A ping is **not** proof for this fault, because the link stays up.

**Exam angle:** a link that is up but slow, with CRC or collision counters. Think duplex.

## 6.2 Break 2: wrong static IPv4 on PC2 (1.3)

**Break:** PC2 set to static `172.16.40.70`, mask `255.255.255.192`, gateway `172.16.40.1`.

**Symptom:** ping to the gateway `172.16.40.1` and to PC1 failed.

![Break 2: the fault (symptom)](screenshots/break2-1-symptom.png)

**Ladder step:** 2 (IP settings).

**Cause:** with mask `/26`, PC2 thinks its network is `172.16.40.64/26`, because `.70` is in the block `.64` to `.127`. The gateway `.1` is in `172.16.40.0/26`. **The gateway is not in PC2's own network**, so PC2 cannot reach it.

**Fix:** PC2 back to DHCP, or a static address inside LAN A. A better static choice is **inside the excluded range** (`.2` to `.10`, for example `.5`). An address like `.20` works today, but it is inside the DHCP pool, so R2 may give `.20` to another device later and I get a duplicate.

**Proof:** ping to the gateway and PC1 works, 0% loss.

![Break 2: fixed (proof)](screenshots/break2-2-fixed.png)

**Lesson:** the gateway must be in the same network as the host. Use the mask to find the host's network.

## 6.3 Break 3: typo in IPv6 subnet ID on PC1 (1.4)

**Break:** PC1's IPv6 address changed to `2001:DB8:40:11::10/64` (gateway `FE80::1`).

**Symptom:** ping to R1 `2001:DB8:40:1::1` and to PC2 `2001:DB8:40:1::11` failed.

![Break 3: the fault (symptom)](screenshots/break3-1-symptom.png)

**Ladder step:** 2 (IP settings).

**Cause:** group 4 (the subnet ID) is `11`, but LAN A uses `1`. PC1 thinks it is on `2001:db8:40:11::/64`, while the cable goes to LAN A. R1 has no route back to `40:11::`, so the replies are lost.

**Fix:** change the address to `2001:DB8:40:1::10/64`.

**Proof:** ping to R1 and PC2 works.

![Break 3: fixed (proof)](screenshots/break3-2-fixed.png)

**Lesson:** compare the **first 4 groups** (the prefix) of the host and the router, not the end of the address.

## 6.4 Break 4: wrong Wi-Fi passphrase (1.5)

**Break:** passphrase on AP1 changed to `newbranch99`. Laptop2 tried to join with the old `branch2027`.

**Symptom:** Laptop2 could not join `Branch-WiFi` with the old passphrase.

![Break 4: the fault (symptom)](screenshots/break4-1-symptom.png)

**Ladder step:** 1 (Link). The laptop is not joined to the AP.

**Fix (two choices):**
- Change the passphrase on the laptop: Laptop2, Config tab, Wireless0, WPA2-PSK, new passphrase. This affects one laptop.
- Set the AP back to `branch2027`: AP1, Config tab, Port 1, PSK Pass Phrase. This affects all clients.
- If someone changed the passphrase **on purpose**, update every client. If it was a **mistake**, set the AP back.

**Proof:** laptop joined, and the ping to `172.16.40.65` works.

![Break 4: fixed (proof)](screenshots/break4-2-fixed.png)

**Lesson:** a wrong SSID, security type or passphrase means the client does not join. That is different from a DHCP fault.

## 6.5 Break 5: DHCP relay removed (1.7)

**Break:** on R1 G0/1, the `ip helper-address` was removed. Laptop1 asked for a new address.

**Symptom:** Laptop1 got a `169.254.x.x` address (APIPA).

![Break 5: the fault (symptom)](screenshots/break5-1-symptom.png)

**Ladder step:** 2 (IP). The laptop is joined, but has no good address.

**Cause:** the DHCP Discover is a broadcast. R1 does not forward it to R2 without a helper address, so no Offer comes back. Only a device that asks for a **new** address fails. Other devices keep their old lease for a while.

**Fix:**
```
R1(config)# interface g0/1
R1(config-if)# ip helper-address 172.16.40.114
```
Then the laptop asks again. It got `172.16.40.67` again, because R2 remembers its MAC address.

**Proof:** Laptop1 shows `172.16.40.67`, and the ping to `172.16.40.65` works.

![Break 5: fixed (proof)](screenshots/break5-2-fixed.png)

**Lesson:** the relay goes on the **client-facing** interface and points to the **server**.

## 6.6 Break 6: wrong DNS in the DHCP pool (1.6)

**Break:** on R2, pool `LAN-A` changed to `dns-server 172.16.40.99`. PC1 asked for a new address.

**Symptom:** `ping 172.16.40.98` worked. `ping www.vesta.lab` failed.

![Break 6: the fault (symptom)](screenshots/break6-1-symptom.png)

**Ladder step:** 5 (Name).

**Cause:** the pool gave DNS `172.16.40.99`. No device has that address. PC1 asked `.99` to turn the name into an IP, nobody answered, so no ping was sent. The ping by IP does not use DNS, so it worked.

**Fix:**
```
R2(config)# ip dhcp pool LAN-A
R2(dhcp-config)# dns-server 172.16.40.98
```
The change reaches PC1 only after PC1 asks for a new address.

**Proof:** both pings work.

![Break 6: fixed (proof)](screenshots/break6-2-fixed.png)

**Lesson:** ping by IP works, ping by name fails = DNS. Look at the DNS address on the host, and at where the host got it (the pool).
**Wrong idea I had:** "the first ping works because the PC is physically connected to the server." Wrong. The packet crosses two routers (TTL 126). It works because **routing works** and an IP ping does not need DNS.

---

# 7. Written answers (1.2 and 1.5)

**Q1. Three VMs or three containers for three web apps?**
Each VM has the web app and a full guest OS, and the VMs share the hardware through the hypervisor. A container has only the app and its libraries, and containers share the host OS **kernel** and the hardware. Containers start faster and use less memory. VMs are better separated from each other.

**Q2. VirtualBox on a Windows laptop: which type?**
Type 2, because it runs as a normal app on a host OS. Under the hypervisor is the host OS (Windows), and under that is the hardware. Type 1 (for example ESXi) runs directly on the hardware.

**Q3. My AP is on channel 6. Neighbours use 6, 7 and 9. Which channel?**
Channel 1. It is one of the 3 non-overlapping channels (1, 6, 11), and it is far from 6, 7 and 9. Channel 11 would overlap with 9 and 7. Channel 6 is the same as a neighbour, so we would share the air.

**Q4. A cordless phone makes the Wi-Fi slow. My boss says change WPA2 to WPA3. Will it fix it?**
No. WPA2 and WPA3 control who can join and encrypt data. Interference is a radio problem. The cordless phone uses 2.4 GHz, like my AP. A real fix: move the AP to 5 GHz, change the channel, or move the phone away.

---

# 8. My mistake log

| # | Mistake | Right answer |
|---|---|---|
| 1 | Cable rule: "same device = crossover" | The rule is groups. PC, server, router and AP are one group. Switch and hub are the other. Same group = crossover |
| 2 | DNS address in the pools: `.110` | Server0, `172.16.40.98` |
| 3 | EUI-64: "flip the 2nd bit" | Flip the **7th bit** of the first byte (`00` to `02`) |
| 4 | IPv6 static route: "`ip route`" | `ipv6 route` |
| 5 | Server0: DNS service **Off**, and an old `www.yahoo.com` record | Service **On**. One record: `www.vesta.lab` |
| 6 | Pinged PC2 by IPv6 when the task meant IPv4 | Read what the task asks: IPv4 or IPv6 |
| 7 | Gave only the EUI-64 answer, not the steps | Write all steps (MAC, cut, FFFE, flip, join) |
| 8 | Break 1: did not understand the duplex break | Mismatch = up/up but slow with errors. A ping is not the proof |
| 9 | Break 2: used `.20` as the new static IP | Use the excluded range (`.2` to `.10`) for static addresses |
| 10 | Break 6: "PC is physically connected to the server" | The packet crosses two routers. IP ping does not use DNS |
| 11 | Missing mode paths in fix answers | Write the full path: mode, then the line |

**Pattern:** my configuring is better than my reading of the task. Most mistakes were one missed part of the instruction. **Read the task twice before I start.**

---

# 9. Packet Tracer limits I saw

These are **not exam facts**. They are only how Packet Tracer behaved for me.

- `show running-config interface g0/0` gave `% Invalid input`. I used `show running-config | section GigabitEthernet0/0`.
- `duplex half` was refused on the gigabit link: `%Duplex cannot be set to half when speed autonegotiation subset contains 1Gbps.`
- On R1, `show interfaces` said `link type is auto` while the config had `speed 100` and `duplex full`.
- A duplex mismatch on a Fast Ethernet link did not break the ping.
- The first ping often times out (ARP). Not a fault.
- The DHCP lease expiration shows `--` in `show ip dhcp binding`.

---

# 10. Must memorize (all of 1.0)

**1.1 Interfaces and cables**
- Duplex mismatch: up/up, slow, errors. Speed mismatch: link down.
- Both ends auto, or both manual and equal.
- `a-` in `show interfaces status` = auto. No `a-` = by hand.
- Half side: collisions, late collisions. Full side: runts, CRC.
- Frame 64 to 1518 bytes. Copper max 100 m.
- MDI send 1,2 receive 3,6. MDIX send 3,6 receive 1,2. Same group = crossover.
- `mdix auto` needs speed and duplex on auto.
- Status: `administratively down` = typed `shutdown`. `notconnect` = no signal. `err-disabled` = switch shut it.

**1.2 Virtualization**
- Type 1 = on hardware. Type 2 = on host OS.
- VM has its own kernel. Container shares the host kernel.
- VM path: vNIC, vSwitch, uplink, physical NIC.

**1.3 IPv4**
- Private: `10/8`, `172.16 to 172.31`, `192.168/16`. APIPA `169.254`. Loopback `127`.
- Block size = 256 − mask number. Usable = 2^(host bits) − 2.
- /26 = 62, /27 = 30, /28 = 14, /29 = 6, /30 = 2.
- Gateway must be in the host's own subnet.
- TTL: Windows 128, Cisco 255, minus 1 per router (check Cisco docs).

**1.4 IPv6**
- 8 groups × 4 hex. One `::` only. No broadcast.
- 2/3 = global. FC/FD = unique local. FE80 = link-local. `::1` = loopback.
- EUI-64: cut, FFFE, flip the 7th bit.
- `ipv6 unicast-routing`. `ipv6 address X/64 [eui-64]`. `ipv6 address FE80::1 link-local`. `ipv6 route`.
- `show ipv6 interface brief`, `show ipv6 route`.

**1.5 Wireless**
- Higher frequency = shorter wavelength = less range.
- dBm: closer to 0 is stronger. +3 dB = double. +10 dB = 10 times.
- 2.4 GHz non-overlapping: 1, 6, 11.
- SNR = signal − noise.
- WEP RC4, WPA TKIP, WPA2 AES-CCMP, WPA3 SAE.
- Personal = PSK. Enterprise = 802.1X + RADIUS.
- Wrong SSID, security or passphrase = no join = 169.254.

**1.6 Client troubleshooting**
- Ladder: Link, IP, Gateway, Public IP, Name. Lowest broken rung.
- IP ping works and name fails = DNS.
- `ipconfig /all`, `/release`, `/renew`, `nslookup`, `tracert`.
- First ping timeout = ARP.

**1.7 DHCP**
- DORA. Server UDP 67, client UDP 68.
- Discover: `0.0.0.0` to `255.255.255.255`.
- T1 at 50%, T2 at 87.5%.
- `ip dhcp excluded-address` first. Then the pool: `network`, `default-router`, `dns-server`.
- Relay: `ip helper-address SERVER-IP` on the client-facing interface.
- The server picks the pool by `giaddr`.
- `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`.

---

# 11. Quick self-check

Cover the answers and try first.

1. A link is up/up, but users say it is slow, and CRC errors rise on one port. What do I check first?
   *Speed and duplex on both ends.*
2. Which cable joins a router and a server?
   *Crossover (same group).*
3. How many usable hosts in a /28? What is the block size?
   *14. 16.*
4. PC has `192.168.10.25/24` and gateway `192.168.20.1`. Why does it fail?
   *The gateway is in a different network.*
5. Make the EUI-64 interface ID for MAC `0030.A348.9C01`.
   *`0230:A3FF:FE48:9C01`.*
6. A client in LAN B has `169.254.x.x`. LAN A clients are fine. What do I check?
   *The `ip helper-address` on the LAN B gateway interface (R1 G0/1), and that it points to the server.*
7. Ping by IP works, ping by name fails. What is the lowest broken rung?
   *Rung 5 (Name). Check the DNS address on the host and in the pool.*
8. Your AP is on channel 6. Which other 2.4 GHz channels do not overlap with it?
   *1 and 11.*
9. Does WPA3 fix interference from a microwave oven?
   *No. Interference is radio. Move to 5 GHz or change the channel.*
10. What does `ipv6 unicast-routing` do?
    *Turns on IPv6 forwarding between networks.*

---

# 12. What this lab does not prove

This is honest. The exam can still ask about these.

- **1.1:** fiber, SFP types and dBm levels, auto-MDIX, error counters on real devices, and a real duplex mismatch (Packet Tracer cannot show it).
- **1.2:** everything (written answers only).
- **1.4:** IPv6 on LAN B, IPv6 static routes (I explained but did not build them).
- **1.5:** wireless LAN controllers, the AP with enterprise security (802.1X, RADIUS), 5 GHz and 6 GHz.
- **1.7:** a router as a DHCP client, DHCP conflicts, and real lease timers.
- DNS records (topic 4.4) are only used here, not studied.

*Verify important commands in Jeremy's IT Lab videos or in the official Cisco documents. This note and my study coach can be wrong.*
