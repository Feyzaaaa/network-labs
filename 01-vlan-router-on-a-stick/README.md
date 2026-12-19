# VLAN Segmentation & Inter-VLAN Routing with Router-on-a-Stick

A Cisco Packet Tracer lab that splits a small office into three departments using VLANs and connects them through a single router using 802.1Q subinterfaces (Router-on-a-Stick).

![Topology](screenshots/topology.png)

---

## 🎯 Scenario

An office with three departments, **HR**, **IT** and **Finance**, is spread across two switches. Each department must be in its own broadcast domain for security and performance, but departments still need to communicate with each other.

**Solution:**
- Each department gets its own **VLAN**
- The switches are connected with an **802.1Q trunk**
- A single router interface handles routing between all VLANs using **subinterfaces**

---

## 🧰 Devices

| Device | Model | Role |
|--------|-------|------|
| R1 | Cisco 2911 | Inter-VLAN routing (Router-on-a-Stick) |
| SW0 | Cisco 2960-24TT | Access switch + trunk to R1 and SW1 |
| SW1 | Cisco 2960-24TT | Access switch + trunk to SW0 |
| PC0 – PC11 | PC-PT | End hosts (6 per switch) |

---

## 📋 VLAN & IP Plan

| VLAN | Name | Subnet | Gateway (R1) | Hosts |
|------|------|--------|--------------|-------|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 (Gi0/0.10) | .10 – .13 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 (Gi0/0.20) | .10 – .13 |
| 30 | FINANCE | 192.168.30.0/24 | 192.168.30.1 (Gi0/0.30) | .10 – .13 |

### Port Assignments (same on SW0 and SW1)

| Ports | Mode | VLAN |
|-------|------|------|
| Fa0/1 – Fa0/2 | Access | 10 (HR) |
| Fa0/3 – Fa0/4 | Access | 20 (IT) |
| Fa0/5 – Fa0/6 | Access | 30 (FINANCE) |

### Trunk Links (verified with `show cdp neighbors`)

| Local | Remote |
|-------|--------|
| SW0 Gi0/1 | R1 Gi0/0 |
| SW0 Gi0/2 | SW1 Gi0/1 |

---

## ⚙️ Key Configuration

### Switch – Access port
```
interface FastEthernet0/1
 description HR-PC0
 switchport mode access
 switchport access vlan 10
```

### Switch – Trunk port
```
interface GigabitEthernet0/1
 description TRUNK-to-R1-Gig0/0
 switchport mode trunk
```

### Router – Subinterfaces
```
interface GigabitEthernet0/0
 description TRUNK-to-SW0-Gig0/1
 no ip address
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

> `encapsulation dot1Q <vlan>` binds each subinterface to a VLAN tag. It must be configured **before** the IP address.

Full configurations: [`configs/`](configs/)

---

## ✅ Verification

### Switch
| Command | Result |
|---------|--------|
| `show vlan brief` | VLANs 10, 20, 30 created, access ports assigned correctly |
| `show interfaces trunk` | Trunk ports in `trunking` state, VLANs 1,10,20,30 allowed and forwarding |
| `show cdp neighbors` | Physical topology confirmed (used to correct port descriptions) |

![SW0 VLANs and trunks](screenshots/SW0-vlan-trunk.png)

### Router
| Command | Result |
|---------|--------|
| `show ip interface brief` | Gi0/0 and all three subinterfaces `up/up` |
| `show ip route` | Three connected (C) and three local (L) routes, one pair per VLAN |
| `show arp` | Hosts learned on the correct subinterface for each VLAN |

![R1 routing table](screenshots/R1-ip-route.png)

### End-to-end tests (TTL tells the story)

| Test | Example | TTL | Proves |
|------|---------|-----|--------|
| Host → Gateway | PC1 → 192.168.20.1 | 255 | Router replied (Cisco default TTL 255) |
| Same VLAN, different switch | PC0 → 192.168.10.12 | 128 | Trunk works, no router involved |
| Different VLAN | PC1 (VLAN 20) → PC10 (VLAN 30) | 127 | Traffic routed through exactly one router |
| Path trace | `tracert 192.168.30.12` from PC1 | 2 hops | Hop 1: 192.168.20.1 (R1), Hop 2: destination |

**Inter-VLAN:** PC1 (VLAN 20) → PC10 (VLAN 30), TTL=127 and two hops through R1

![Inter-VLAN ping and tracert](screenshots/PC1-to-PC10-ping-tracert.png)

**Same VLAN vs. different VLAN from PC0:** TTL=128 inside VLAN 10, TTL=127 to other VLANs. After `arp -d`, the ARP table only contains the host on the other switch, not the gateway.

![PC0 same-VLAN test and ARP table](screenshots/PC0-same-vlan-arp.png)

---

## 📚 Lessons Learned

- **Verify, don't assume.** I first labeled SW0 Gi0/1 as the link to SW1 based on the port labels in the topology. `show cdp neighbors` showed that Gi0/1 actually connects to R1, and I corrected the descriptions.

  ![SW0 CDP neighbors](screenshots/SW0-cdp-neighbors.png)
  ![Corrected trunk descriptions](screenshots/SW0-description-fix.png)
- **Why the first inter-VLAN ping drops.** When pinging another VLAN, the first packet timed out. The router had to resolve the destination MAC with ARP, and Cisco routers drop the packet that triggers ARP. After clearing the PC's ARP table (`arp -d`) and pinging a host in the **same** VLAN, no packet was lost, because the PC itself performs ARP and queues the packet while it waits.
- **ARP follows the VLAN, not the switch.** PC1's ARP table only contained the gateway's MAC, not PC10's, even after a successful ping. Hosts only learn MAC addresses within their own subnet. PC0 learned the MAC of a host on the *other* switch directly, because it was in the same VLAN.
- **Subinterfaces share one MAC.** The gateway MAC seen by every VLAN is the MAC of R1 Gi0/0. The VLAN tag, not the MAC, separates the traffic.
- **Asymmetric CDP.** SW0 could see R1 via CDP, but R1 could not see SW0, even though CDP was enabled on Gi0/0 and data traffic flowed normally. My best explanation is that Packet Tracer does not process the untagged (native VLAN) CDP frames on a router interface that only has tagged subinterfaces.
- **Packet Tracer ≠ real IOS.** Some commands (`show interfaces description`, `show interfaces status`, `terminal length 0`) are not supported on the simulated 2960. `show <command> ?` is the quickest way to check.

---

## 🔜 Future Improvements

- [ ] Move the native VLAN from VLAN 1 to an unused VLAN (e.g. 99) to mitigate VLAN hopping
- [ ] Restrict trunks to required VLANs only (`switchport trunk allowed vlan 10,20,30`)
- [ ] Shut down unused switch ports and place them in a "parking" VLAN
- [ ] Add device hardening: `enable secret`, local users, SSH instead of Telnet, `exec-timeout`
- [ ] Provide DHCP for each VLAN (router DHCP pools or `ip helper-address`)
- [ ] Add a Windows Server for DHCP / DNS / Active Directory
- [ ] Replace Router-on-a-Stick with a Layer 3 switch (SVIs) to remove the single point of failure on Gi0/0

---

## 📁 Repository Structure

```
01-vlan-router-on-a-stick/
├── README.md
├── lab.pkt
├── configs/
│   ├── R1-running-config.txt
│   ├── SW0-running-config.txt
│   └── SW1-running-config.txt
└── screenshots/
    ├── topology.png
    ├── SW0-vlan-trunk.png
    ├── SW0-cdp-neighbors.png
    ├── SW0-description-fix.png
    ├── R1-ip-route.png
    ├── PC1-to-PC10-ping-tracert.png
    └── PC0-same-vlan-arp.png
```

## ▶️ How to Open

1. Install [Cisco Packet Tracer](https://www.netacad.com/) (free with a Networking Academy account)
2. Open `lab.pkt`
3. Use the **CLI** tab on R1, SW0 and SW1, or the **Command Prompt** on any PC, to repeat the verification steps above

---

**Tools:** Cisco Packet Tracer 9.0.1 · **Topics:** VLAN, 802.1Q, Trunking, Router-on-a-Stick, Inter-VLAN Routing, ARP, CDP
