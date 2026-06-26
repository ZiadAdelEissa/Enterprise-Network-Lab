# Enterprise Multi-Branch Network Simulation

A complete enterprise network design built in Cisco Packet Tracer, simulating a Main Office with three departments and a remote Sales Branch connected via a WAN link, with full VLAN segmentation, Inter-VLAN Routing, DHCP automation, ACL-based security, and OSPF dynamic routing between sites.

---

## 📋 Project Overview

This project simulates a realistic two-site corporate network:

- **Main Office** — 3 departments (HR, IT, Management) segmented with VLANs
- **Sales Branch** — A remote branch office connected over a WAN link
- **Dynamic routing (OSPF)** between both sites
- **Security policy** isolating sensitive departments via ACLs

The goal was to practice real-world network design decisions (not just commands) — including device selection, addressing schemes, and security policy — the way they'd be approached in an actual enterprise environment.

---

## 🗺️ Network Topology

```
                              MAIN OFFICE                                    SALES BRANCH
                                                                          
   PC-HR(1-3)      PC-IT(1-3)      PC-MGMT(1-3)                            PC-Sales(1-3)
       |                |                |                                       |
   SW2-HR           SW3-IT          SW4-MGMT (2960, Access)              SW5-Sales (2960, Access)
       |                |                |                                       |
       └────────────────┼────────────────┘                                       |
                         |                                                       |
                  Core SW1 (3560)                                       Core SW2 (3650)
                         |                                                       |
                     Router R1 ── Gi0/0 (LAN)                          Router R2 ── Gi0/0 (LAN)
                         |                                                       |
                         └── Gi0/1 ════════ WAN Link (OSPF) ════════ Gi0/1 ──────┘
```

**Design note:** the Main Office Core Switch is a Catalyst 3560, while the Sales Branch uses a newer Catalyst 3650 — a deliberate choice to gain hands-on exposure to configuration differences between Cisco IOS switch platforms (e.g., trunk encapsulation behavior).

---

## 🌐 IP Addressing Scheme

| Site | Department / Link | VLAN | Network | Gateway |
|---|---|---|---|---|
| Main Office | HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Main Office | IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Main Office | Management | 30 | 192.168.30.0/24 | 192.168.30.1 |
| WAN Link | R1 ↔ R2 | — | 192.168.100.0/30 | — |
| Sales Branch | Sales | — | 192.168.40.0/24 | 192.168.40.1 |

All department subnets use DHCP for automatic host addressing. The WAN link uses a /30 subnet (point-to-point, only 2 usable addresses needed).

---

## 🛠️ Technologies & Concepts Implemented

- VLAN segmentation & 802.1Q trunking
- Router-on-a-Stick (Inter-VLAN Routing via sub-interfaces)
- DHCP server configuration (per-VLAN scopes)
- Extended Access Control Lists (ACL-based department isolation)
- WAN link configuration between two sites
- OSPF (Open Shortest Path First) dynamic routing
- Structured troubleshooting using ping/TTL analysis

---

## 🔧 Configuration Walkthrough

### 1. VLAN Configuration (Access Switches — SW2, SW3, SW4)

Each access switch hosts one department. Example shown for SW2 (HR) — the same pattern was repeated for SW3 (VLAN 20/IT) and SW4 (VLAN 30/MGMT).

```
enable
configure terminal

! Create the VLAN
vlan 10
name HR
exit

! Assign PC-facing ports to the VLAN
interface range FastEthernet0/1-3
switchport mode access
switchport access vlan 10
exit

! Configure the uplink to the Core Switch as a trunk
interface FastEthernet0/4
switchport trunk encapsulation dot1q
switchport mode trunk
exit

end
write memory
```

> **Note:** `switchport trunk encapsulation dot1q` is required on switches that support multiple trunking encapsulations (e.g. ISL/dot1q) before they can be set to trunk mode — without it, IOS returns: *"An interface whose trunk encapsulation is 'Auto' can not be configured to 'trunk' mode."*

---

### 2. Core Switch Configuration (SW1 — 3560)

The Core Switch needs to be aware of all VLANs and trunk toward every access switch and the router.

```
enable
configure terminal

vlan 10
name HR
exit
vlan 20
name IT
exit
vlan 30
name MGMT
exit

! Trunk ports toward each access switch
interface FastEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit

interface FastEthernet0/2
switchport trunk encapsulation dot1q
switchport mode trunk
exit

interface FastEthernet0/3
switchport trunk encapsulation dot1q
switchport mode trunk
exit

! Trunk port toward the router
interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit

end
write memory
```

---

### 3. Router-on-a-Stick — Inter-VLAN Routing (R1)

A single physical interface (Gi0/0) is divided into sub-interfaces, one per VLAN, each acting as that VLAN's default gateway.

```
enable
configure terminal

interface GigabitEthernet0/0
no shutdown
exit

interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

interface GigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit

end
write memory
```

> The physical interface (Gi0/0) itself does **not** carry an IP address in this design — it only needs to be administratively up. Each VLAN's gateway IP lives on its sub-interface.

---

### 4. DHCP Configuration (R1)

```
enable
configure terminal

ip dhcp pool HR-POOL
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit

ip dhcp pool IT-POOL
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
exit

ip dhcp pool MGMT-POOL
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 8.8.8.8
exit

end
write memory
```

---

### 5. Security Policy — Access Control List (HR/MGMT Isolation)

**Business requirement:** HR handles sensitive employee data (salaries, contracts, personal records) that should not be accessible from the Management VLAN over this link, while still allowing HR to reach IT for support.

```
enable
configure terminal

ip access-list extended BLOCK-HR-TO-MGMT
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit

interface GigabitEthernet0/0.10
ip access-group BLOCK-HR-TO-MGMT in
exit

end
write memory
```

**Verification:**
```
show access-lists
show ip interface GigabitEthernet0/0.10
```

> **Design insight:** because ICMP-based testing (ping) is bidirectional, a one-directional `deny` between two networks effectively isolates them completely — the reply packet from the "allowed" side is itself sourced from the blocked network and gets denied on its way back. For protocol-aware (TCP) one-way access policies — e.g., allowing Management to initiate sessions with HR while blocking the reverse — the `established` keyword can be used to permit only return traffic of sessions initiated from the trusted side.

---

### 6. WAN Link Configuration (R1 ↔ R2)

A direct point-to-point link between the two site routers using a /30 subnet.

**On R1:**
```
enable
configure terminal
interface GigabitEthernet0/1
ip address 192.168.100.1 255.255.255.252
no shutdown
exit
end
write memory
```

**On R2:**
```
enable
configure terminal
interface GigabitEthernet0/1
ip address 192.168.100.2 255.255.255.252
no shutdown
exit
end
write memory
```

---

### 7. Sales Branch LAN (R2)

The branch has a single department, so no VLAN segmentation was needed — the Core Switch (3650) and Access Switch (2960) operate on the default VLAN.

```
enable
configure terminal

interface GigabitEthernet0/0
ip address 192.168.40.1 255.255.255.0
no shutdown
exit

ip dhcp pool SALES-POOL
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
exit

end
write memory
```

---

### 8. OSPF — Dynamic Routing Between Sites

Rather than configuring static routes, OSPF was used so each router dynamically learns about the other site's networks.

**On R1:**
```
enable
configure terminal

router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.30.0 0.0.0.255 area 0
network 192.168.100.0 0.0.0.3 area 0
exit

end
write memory
```

**On R2:**
```
enable
configure terminal

router ospf 1
network 192.168.40.0 0.0.0.255 area 0
network 192.168.100.0 0.0.0.3 area 0
exit

end
write memory
```

**Verification:**
```
show ip ospf neighbor
```
Expected result: each router lists the other as a `FULL` neighbor (DR/BDR roles assigned automatically), confirming the OSPF adjacency is established and routes are being exchanged.

---

## ✅ Testing & Verification

| Test | From | To | Result | Notes |
|---|---|---|---|---|
| Same-VLAN connectivity | PC-HR1 | PC-HR2 | ✅ Reply, TTL 128 | Direct host-to-host, no routing hop |
| Gateway reachability | PC-HR1 | 192.168.10.1 | ✅ Reply, TTL 255 | Router responds directly |
| Inter-VLAN routing | PC-HR1 | PC-IT1 | ✅ Reply, TTL 127 | 1 router hop confirmed via TTL decrement |
| ACL enforcement | PC-HR1 | PC-MGMT1 | ❌ Destination host unreachable | Router actively rejects via ACL (not a silent timeout) |
| Cross-site (OSPF) connectivity | PC-HR1 | PC-Sales1 | ✅ Reply, TTL 126 | 2 router hops confirmed via TTL decrement |

> TTL analysis was used throughout as a diagnostic technique: each routed hop decrements the IP TTL by 1, so the TTL value received back independently confirms how many routers a packet traversed — a useful verification method beyond a simple pass/fail ping result.

---

## 📌 Key Design Decisions (Interview Talking Points)

- **Why VLANs at the Main Office but not the Branch:** the Main Office has three distinct departments needing logical traffic separation; the Sales Branch has a single function, so adding VLANs there would be unnecessary complexity without a corresponding benefit.
- **Why a /30 for the WAN link:** point-to-point links only ever need two usable addresses, so allocating a full /24 would waste address space.
- **Why OSPF instead of static routes:** with two routers and a growing topology, dynamic routing scales better and avoids manual route maintenance — also more representative of real enterprise environments.
- **Why the ACL was deliberately scoped to one VLAN sub-interface, inbound:** filtering as close to the source as possible is more efficient than filtering at every other interface the traffic might cross.
- **Mixed switch hardware (3560 vs 3650) by design:** intentionally used to gain hands-on familiarity with configuration differences across Cisco IOS switch platforms.

---

## 🚀 Possible Future Extensions

- Convert the HR↔MGMT ACL to a protocol-aware one-way policy using `established`
- Add a secondary WAN link with OSPF cost tuning for redundancy
- Implement port security on access ports
- Add SNMP-based monitoring (e.g., Zabbix) with a custom dashboard

---

## 🧰 Tools Used

- Cisco Packet Tracer
- Cisco IOS (Router 2911, Switch 2960 / 3560 / 3650)

---

## 👤 Author

**Ziad Adel Eissa**
[LinkedIn](https://www.linkedin.com/in/ziad-adel-8904a3231) | [GitHub](https://github.com/ZiadAdelEissa)

