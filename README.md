<div align="center">

# ⚖️ EtherChannel Load Balancing (dst-mac & src-mac)
### LACP Link Aggregation with Per-Switch Hashing Methods – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/CCNP-ENCOR-orange?style=for-the-badge)
![Switching](https://img.shields.io/badge/Topic-Switching-green?style=for-the-badge)
![EtherChannel](https://img.shields.io/badge/EtherChannel-LACP-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Addressing & VLAN Plan](#-addressing--vlan-plan)
5. [Theory: How EtherChannel Load Balancing Works](#-theory-how-etherchannel-load-balancing-works)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Verification](#-stage-by-stage-verification)
8. [Load-Balancing Methods Compared](#-load-balancing-methods-compared)
9. [Key Takeaways](#-key-takeaways)
10. [Troubleshooting & Best Practices](#-troubleshooting--best-practices)
11. [Files in this Repository](#-files-in-this-repository)
12. [Author](#-author)

---

## 🎯 Project Overview

This lab is part of my **Switching series** and follows the **LACP**, **PAgP** and **Layer 3 EtherChannel** labs. Those labs built the bundle. This one focuses on **how traffic is distributed across the physical links inside the bundle**.

Two Cisco **3560-24PS** switches (**S-1** and **S-2**) are connected by **four links (Fa0/21–24)** combined into **Port-Channel 1** with **LACP**. A different load-balancing method is then configured on each switch and verified from the CLI.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer |
| Devices | 2 × Catalyst 3560-24PS, 4 × PC-PT |
| Bundle | Port-Channel 1 (Fa0/21–24), LACP |
| LACP roles | S-1 **Active**, S-2 **Passive** |
| VTP | S-1 Server, S-2 Client, domain `cisco`, v2 |
| Trunk | dot1q, native VLAN 99, allowed 1,10,20 |
| S-1 hash | `dst-mac` |
| S-2 hash | `src-mac` |

---

## 🎯 Objectives

- ✅ Build a 4-link LACP EtherChannel between two switches
- ✅ Distribute VLANs with VTP (server → client)
- ✅ Trunk the bundle with dot1q and a custom native VLAN
- ✅ Explore every `port-channel load-balance` option
- ✅ Configure `dst-mac` on S-1 and keep `src-mac` on S-2
- ✅ Verify with `show etherchannel load-balance`
- ✅ Understand how each hash affects link utilisation

---

## 🗺️ Topology

```
 VLAN 10                                                      VLAN 10
 ┌────────────┐                                          ┌────────────┐
 │ PC0        │                                          │ PC2        │
 │ 10.1.1.3   │──┐                                    ┌──│ 10.1.1.2   │
 └────────────┘  │ Fa0/1-10                  Fa0/1-10 │  └────────────┘
                 │                                     │
              ┌──┴───┐       Active      Passive    ┌──┴───┐
              │ S-1  │══════════════════════════════│ S-2  │
              │3560  │   Fa0/21-24  (Port-Channel 1)│3560  │
              └──┬───┘   4 links · LACP · dot1q     └──┬───┘
                 │ Fa0/11-20                Fa0/11-20  │
 ┌────────────┐  │                                     │  ┌────────────┐
 │ PC1        │──┘                                     └──│ PC3        │
 │ 20.1.1.3   │                                           │ 20.1.1.2   │
 └────────────┘                                           └────────────┘
 VLAN 20                                                      VLAN 20

 S-1 → port-channel load-balance dst-mac
 S-2 → port-channel load-balance src-mac
```

![Topology](load-balance.png)

---

## 🧾 Addressing & VLAN Plan

### Hosts

| Device | VLAN | IP Address | Connected To | Ports |
|---|---|---|---|---|
| PC0 | 10 | 10.1.1.3 | S-1 | Fa0/1–10 range |
| PC2 | 10 | 10.1.1.2 | S-2 | Fa0/1–10 range |
| PC1 | 20 | 20.1.1.3 | S-1 | Fa0/11–20 range |
| PC3 | 20 | 20.1.1.2 | S-2 | Fa0/11–20 range |

### VLANs (created on S-1, learned by S-2 through VTP)

| VLAN ID | Name | Access Ports |
|---|---|---|
| 10 | cisco | Fa0/1–10 |
| 20 | MS | Fa0/11–20 |
| 99 | (native, trunk only) | Port-Channel 1 |

### EtherChannel

| Parameter | S-1 | S-2 |
|---|---|---|
| Member ports | Fa0/21–24 | Fa0/21–24 |
| Channel-group | 1 | 1 |
| Protocol | LACP | LACP |
| Mode | **active** | **passive** |
| Trunk encapsulation | dot1q | dot1q |
| Native VLAN | 99 | 99 |
| Allowed VLANs | 1,10,20 | 1,10,20 |
| Load-balance | **dst-mac** | **src-mac** |

---

## 📚 Theory: How EtherChannel Load Balancing Works

An EtherChannel bundles multiple physical links into one logical link. Traffic is **not** sprayed packet by packet, because that would cause out-of-order delivery. The switch runs a **hash** over selected header fields and the result picks **one** member link. The same flow always produces the same hash, so it always uses the same link.

**Rules to remember**

| # | Rule |
|---|---|
| 1 | Balancing is **per flow**, not per packet. |
| 2 | The setting is **global** on the switch (`port-channel load-balance`), not per interface. |
| 3 | A switch hashes only the traffic it **sends out** of the bundle. |
| 4 | Both ends **may** use different methods. Each direction is independent. |
| 5 | Few unique addresses in the hashed field means **uneven** distribution. |

**Available methods (seen in the CLI on S-1)**

| Keyword | Hash input |
|---|---|
| `src-mac` | Source MAC address |
| `dst-mac` | Destination MAC address |
| `src-ip` | Source IP address |
| `dst-ip` | Destination IP address |
| `src-dst-mac` | Source XOR Destination MAC |
| `src-dst-ip` | Source XOR Destination IP |

---

## ⚙️ Configuration

### 🔹 S-1 (LACP Active, VTP Server)

```cisco
Switch(config)# hostname S-1

! ---- VTP ----
S-1(config)# vtp mode server
S-1(config)# vtp domain cisco
S-1(config)# vtp version 2

! ---- VLANs ----
S-1(config)# vlan 10
S-1(config-vlan)# name cisco
S-1(config)# vlan 20
S-1(config-vlan)# name MS

! ---- Access ports ----
S-1(config)# interface range fastEthernet 0/1-10
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 10

S-1(config)# interface range fastEthernet 0/11-20
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 20

! ---- EtherChannel (LACP Active) ----
S-1(config)# interface range fastEthernet 0/21-24
S-1(config-if-range)# channel-group 1 mode active

! ---- Port-Channel trunk ----
S-1(config)# interface port-channel 1
S-1(config-if)# switchport trunk encapsulation dot1q
S-1(config-if)# switchport mode trunk
S-1(config-if)# switchport trunk native vlan 99
S-1(config-if)# switchport trunk allowed vlan 1,10,20

! ---- Load balancing ----
S-1(config)# port-channel load-balance dst-mac
S-1(config)# do write
```

### 🔹 S-2 (LACP Passive, VTP Client)

```cisco
Switch(config)# hostname S-2

! ---- VTP ----
S-2(config)# vtp mode client

! ---- Access ports ----
S-2(config)# interface range fastEthernet 0/1-10
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 10

S-2(config)# interface range fastEthernet 0/11-20
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 20

! ---- EtherChannel (LACP Passive) ----
S-2(config)# interface range fastEthernet 0/21-24
S-2(config-if-range)# channel-group 1 mode passive

! ---- Port-Channel trunk ----
S-2(config)# interface port-channel 1
S-2(config-if)# switchport trunk encapsulation dot1q
S-2(config-if)# switchport mode trunk
S-2(config-if)# switchport trunk native vlan 99
S-2(config-if)# switchport trunk allowed vlan 1,10,20

! S-2 keeps the src-mac load-balancing method
```

> 💡 At least one side of an LACP bundle must be **active**. Active/Passive and Active/Active both form a channel. Passive/Passive never does.

---

## ✅ Stage-by-Stage Verification

### 🧪 Stage 1: Explore the load-balancing options on S-1

Using the `?` help to list what the platform supports:

```text
S-1(config)#port-channel ?
  load-balance  Load Balancing method

S-1(config)#port-channel load-balance ?
  dst-ip       Dst IP Addr
  dst-mac      Dst Mac Addr
  src-dst-ip   Src XOR Dst IP Addr
  src-dst-mac  Src XOR Dst Mac Addr
  src-ip       Src IP Addr
  src-mac      Src Mac Addr
```

| Observation | Meaning |
|---|---|
| `port-channel` has only one sub-command here | Load balancing is a **global** switch setting |
| Six methods are offered | Three single-field and three XOR (source and destination) |

---

### 🧪 Stage 2: Apply `dst-mac` on S-1 and save

```text
S-1(config)#port-channel load-balance dst-mac
S-1(config)#do wr
Building configuration...
[OK]
```

| Observation | Meaning |
|---|---|
| Command accepted with no error | S-1 now hashes **outgoing** frames on the destination MAC |
| `[OK]` | The setting survives a reload |

---

### 🧪 Stage 3: Verify S-1 (`dst-mac`)

```text
S-1#show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        dst-mac

EtherChannel Load-Balancing Addresses Used Per-Protocol:
Non-IP: Destination MAC address
  IPv4: Destination MAC address
  IPv6: Destination MAC address
```

| Line | Meaning |
|---|---|
| `dst-mac` | The configured method |
| Non-IP / IPv4 / IPv6 | **All** traffic types use the destination MAC |

---

### 🧪 Stage 4: Verify S-2 (`src-mac`)

```text
S-2#show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-mac

EtherChannel Load-Balancing Addresses Used Per-Protocol:
Non-IP: Source MAC address
  IPv4: Source MAC address
  IPv6: Source MAC address
```

| Line | Meaning |
|---|---|
| `src-mac` | S-2 still uses its platform method |
| Non-IP / IPv4 / IPv6 | **All** traffic types use the source MAC |

---

### 🧪 Stage 5: Side-by-side result

| Switch | Method | Non-IP | IPv4 | IPv6 |
|---|---|---|---|---|
| **S-1** | `dst-mac` | Destination MAC | Destination MAC | Destination MAC |
| **S-2** | `src-mac` | Source MAC | Source MAC | Source MAC |

✅ The two switches run **different** methods and the EtherChannel stays up, which confirms the setting is local to each switch.

---

### 🧪 Recommended extra checks (run and add your own screenshots)

```cisco
S-1# show etherchannel summary
S-1# show etherchannel port-channel
S-1# show interfaces trunk
S-1# show vtp status
S-1# show vlan brief
S-1# test etherchannel load-balance interface port-channel 1 mac <src-mac> <dst-mac>
```

> The `test etherchannel` command is not supported in Packet Tracer, but it works on real Catalyst hardware and tells you which member link a given flow will use.

---

## 🔬 Load-Balancing Methods Compared

| Method | Hashes on | Best when | Weakness |
|---|---|---|---|
| `src-mac` | Source MAC | Many different senders | Poor spread if one host sends most traffic |
| `dst-mac` | Destination MAC | Many different receivers | Poor spread to a single server or gateway |
| `src-ip` | Source IP | Many different client IPs | Same limit as src-mac, at Layer 3 |
| `dst-ip` | Destination IP | Many different destinations | Poor spread to a single server |
| `src-dst-mac` | Src XOR Dst MAC | Mixed Layer 2 traffic | Needs several MAC pairs |
| `src-dst-ip` | Src XOR Dst IP | Routed, mixed traffic | Needs several IP pairs |

### 🧠 Why the choice matters (this lab)

Frames from S-1 hash on **destination MAC**. Only two destination MACs exist in each direction through the bundle, so S-1 will not use all four links evenly. The same limitation applies to S-2 with source MACs. With only 4 PCs in the lab, the spread will always be limited. In a real network with many hosts, the distribution improves.

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | EtherChannel balances **per flow**, not per packet, so frame order is preserved. |
| 2 | `port-channel load-balance` is a **global** command, not an interface command. |
| 3 | Each switch controls only its **outgoing** direction. |
| 4 | Different methods on each end are allowed and fully functional. |
| 5 | `show etherchannel load-balance` confirms the method for Non-IP, IPv4 and IPv6. |
| 6 | The hash must match the traffic pattern. Few unique addresses means an uneven spread. |
| 7 | Combined methods (`src-dst-mac`, `src-dst-ip`) usually give the best distribution. |
| 8 | Always `write` the configuration so the setting survives a reboot. |

---

## 🛠️ Troubleshooting & Best Practices

| Problem | Likely Cause | Fix |
|---|---|---|
| Channel does not form | Passive/Passive on both ends | Set at least one side to `active` |
| Ports suspended (`s`) | Mismatched speed, duplex, trunk or VLAN settings | Make all member ports identical |
| One link carries most traffic | Hash input has too few unique values | Switch to `src-dst-mac` or `src-dst-ip` |
| Native VLAN mismatch log | Different native VLAN on each side | Set the same native VLAN on both Port-Channels |
| VLANs missing on S-2 | VTP domain, version or mode wrong | Check `show vtp status` |
| Native VLAN 99 inactive | VLAN 99 not created in the VLAN database | Create VLAN 99 on the VTP server |

**Best practices**
- Prefer `src-dst-ip` or `src-dst-mac` for the widest spread.
- Use identical load-balancing on both ends for predictable, symmetric traffic paths.
- Use a power-of-two number of links (2, 4 or 8) for the most even hashing.
- Apply configuration to the **Port-Channel** interface, not the individual members.

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `load-balance.pkt` | Packet Tracer lab file |
| `load-balance.png` | Topology with configurations |
| `README.md` | This documentation |

---

## 📸 Screenshots

**S1 etherchannel load balance**

![S1 etherchannel load balance](01-s1-etherchannel-load-balance.png)

**S1 etherchannel load balance**

![S1 etherchannel load balance](02-s1-etherchannel-load-balance.png)

**S2 etherchannel load balance**

![S2 etherchannel load balance](03-s2-etherchannel-load-balance.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>
