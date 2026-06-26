# Command Quick Reference

A condensed cheat-sheet of every command used in this project, grouped by task. Useful for quick review before an interview or when re-building the lab from scratch.

---

## Basic Navigation

```
enable                      → Privileged EXEC mode
configure terminal          → Global config mode
interface <name>            → Enter interface config mode
exit                        → Step back one level
end                         → Return to Privileged EXEC
write memory  (or: wr)      → Save running-config to NVRAM
no shutdown                 → Administratively enable an interface
```

---

## VLANs (Access Switches)

```
vlan 10
name HR
exit

interface range FastEthernet0/1-3
switchport mode access
switchport access vlan 10
exit
```

## Trunking

```
interface FastEthernet0/4
switchport trunk encapsulation dot1q   ! required on some platforms before trunk mode
switchport mode trunk
exit
```

---

## Router-on-a-Stick (Inter-VLAN Routing)

```
interface GigabitEthernet0/0
no shutdown
exit

interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
```

---

## DHCP

```
ip dhcp pool HR-POOL
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit

! Optional: reserve a range outside the pool
ip dhcp excluded-address 192.168.10.1 192.168.10.5
```

---

## Extended ACLs

```
ip access-list extended BLOCK-HR-TO-MGMT
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit

interface GigabitEthernet0/0.10
ip access-group BLOCK-HR-TO-MGMT in
exit
```

One-way (protocol-aware) variant using `established`:
```
ip access-list extended ONE-WAY-EXAMPLE
deny tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 established
permit ip any any
```

---

## WAN Link (Point-to-Point /30)

```
interface GigabitEthernet0/1
ip address 192.168.100.1 255.255.255.252
no shutdown
exit
```

---

## OSPF

```
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.100.0 0.0.0.3 area 0
exit
```

---

## Verification Commands

```
show vlan brief                                    → VLAN-to-port mapping
show interfaces trunk                              → Confirm trunk ports & status
show interfaces fastEthernet 0/1 switchport         → Detailed port mode/VLAN info
show running-config                                 → Full active configuration
show ip interface GigabitEthernet0/0.10             → ACL direction/binding on an interface
show access-lists                                   → ACL rules + per-line match counters
show ip ospf neighbor                                → OSPF adjacency status (look for FULL)
ping <ip>                                            → Connectivity + TTL-based hop analysis
```

---

## TTL Quick Reference (for diagnosing hop count)

| OS / Device | Default TTL |
|---|---|
| Windows | 128 |
| Cisco IOS | 255 |
| Linux/Unix | 64 |

Each router hop subtracts 1 from the TTL. A reply with TTL 126 from a Windows host (default 128) means the packet crossed **2 routers**.

