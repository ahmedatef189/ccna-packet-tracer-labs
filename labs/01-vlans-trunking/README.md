# VLANs and Trunking

Split one physical switch network into three VLANs, carry them between two switches on an 802.1Q trunk, and route between the VLANs with a router on a stick.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

Two access switches joined by one trunk, three user VLANs plus a management VLAN, and one router with subinterfaces doing the inter-VLAN routing. This is the base every other lab in this repo sits on: if the VLAN and trunk build here is wrong, routing, DHCP and NAT later will all fail for reasons that look unrelated.

The lab also shows what a trunk does to frames: tags added on egress, tags stripped on access ports, and the native VLAN crossing untagged.

## Learning goals

- Create VLANs, name them, and put access ports in the right VLAN.
- Configure an 802.1Q trunk between two switches and restrict which VLANs it carries.
- Change the native VLAN on both ends and explain why a mismatch causes problems.
- Configure router-on-a-stick subinterfaces with `encapsulation dot1Q` and a native VLAN subinterface.
- Prove the difference between a Layer 2 problem (VLAN or trunk) and a Layer 3 problem (gateway or route) using `show` commands before changing anything.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Inter-VLAN router | Router **2811** | 1 | Two FastEthernet ports; Fa0/0 goes to the trunk. |
| Access switches | Switch **2960-24TT** | 2 | Supports 802.1Q, so trunks work. The plain 2950 also works but is slower to boot. |
| End hosts | PC-PT | 4 | Two per switch, in different VLANs. |
| File server | Server-PT | 1 | Sits in the server VLAN on SW2. |

## Topology

```
PC-A --- Fa0/1  SW1  Fa0/24 --------- Fa0/24  SW2  Fa0/1 --- PC-C
PC-B --- Fa0/2         |                        |    Fa0/2 --- PC-D
                       |                        Fa0/3 --- SRV1
                    Fa0/0
                     R1 (subinterfaces)
```

| From | To | Cable | Port mode |
|------|----|-------|-----------|
| R1 Fa0/0 | SW1 Fa0/24 | Straight-through | Trunk |
| SW1 Fa0/23 | SW2 Fa0/23 | Cross-over (PT accepts straight-through) | Trunk |
| SW1 Fa0/1 | PC-A | Straight-through | Access, VLAN 10 |
| SW1 Fa0/2 | PC-B | Straight-through | Access, VLAN 20 |
| SW2 Fa0/1 | PC-C | Straight-through | Access, VLAN 10 |
| SW2 Fa0/2 | PC-D | Straight-through | Access, VLAN 30 |
| SW2 Fa0/3 | SRV1 | Straight-through | Access, VLAN 20 |

## Addressing plan

| VLAN | Name | Subnet | Gateway (R1 subinterface) |
|------|------|--------|---------------------------|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 (Fa0/0.10) |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 (Fa0/0.20) |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 (Fa0/0.30) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 (Fa0/0.99, native) |
| 999 | UNUSED | - | - |

PC-A 192.168.10.11, PC-C 192.168.10.12, PC-B 192.168.20.11, SRV1 192.168.20.50, PC-D 192.168.30.11. Set the gateway on every host to its VLAN's router address, otherwise the pings between VLANs will fail and the config will look fine.

## Key commands and concepts to practise

VLANs and access ports:

```
SW1(config)# vlan 10
SW1(config-vlan)# name USERS
SW1(config)# interface Fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport nonegotiate
```

Trunk and native VLAN:

```
SW1(config)# interface Fa0/23
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
SW1(config-if)# switchport trunk native vlan 99
```

Router on a stick:

```
R1(config)# interface Fa0/0
R1(config-if)# no shutdown
R1(config)# interface Fa0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config)# interface Fa0/0.99
R1(config-subif)# encapsulation dot1Q 99 native
```

Verification commands: `show vlan brief`, `show interfaces trunk`, `show interfaces Fa0/23 switchport`, `show interfaces status`, `show ip interface brief`, `show ip route connected`, and a ping between two VLANs with the source address pinned.

Concepts to be able to explain: why an access port must be in the same VLAN as the host's subnet, why the trunk must allow a VLAN before its traffic crosses, what the native VLAN does to untagged frames, and why `switchport mode access` on a host port matters (a port left in dynamic mode can end up trunking).

## Steps

1. Cable everything as in the table. Do not configure the router yet.
2. On SW1 create VLANs 10, 20, 30, 99 and 999. Repeat on SW2. `show vlan brief` on both must list the same VLAN IDs.
3. Put the access ports in their VLANs on both switches, then check with `show vlan brief` that each port sits under the right VLAN.
4. Make Fa0/23 on both switches a trunk, allow only VLANs 10, 20, 30 and 99, and set native VLAN 99 on both. `show interfaces trunk` must show the port trunking with the allowed list.
5. Configure R1 Fa0/0 with `no shutdown`, then the four subinterfaces with `encapsulation dot1Q`. Fa0/0 itself gets no IP address.
6. Give every PC and the server its address and gateway. Ping PC-A to PC-C (same VLAN, across the trunk): this must work before any routing is involved.
7. Ping PC-A to PC-B (different VLAN, same switch). Watch it fail, then fix the host gateway if it was wrong. This ping is the proof that router-on-a-stick works.
8. Ping PC-D (VLAN 30) to SRV1 (VLAN 20) and to PC-A. All three VLANs must reach each other.
9. Break it on purpose once: remove VLAN 30 from the allowed list on SW1 Fa0/23 and confirm PC-D loses only the cross-switch pings. Put it back.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show vlan brief` | Are the VLANs there and are the ports in them? | VLANs 10/20/30/99/999 listed, ports under the right VLAN |
| `show interfaces trunk` | Is the uplink trunking, and with which VLANs? | Fa0/23 trunking, native VLAN 99, allowed list 10,20,30,99 |
| `show interfaces Fa0/1 switchport` | Is the host port access mode in the right VLAN? | `Administrative Mode: static access`, `Access Mode VLAN: 10` |
| `show ip interface brief` | Are the subinterfaces up? | Fa0/0.10, .20, .30, .99 all up/up |
| `ping 192.168.20.11 source 192.168.10.11` (from R1) | Does R1 route between VLANs? | 5/5 replies |
| `show mac address-table` | Where did a host's MAC get learned? | Host MAC on its own access port, never on the wrong VLAN |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Same-VLAN ping across switches fails | Trunk not formed, or the VLAN is not in the allowed list | `show interfaces trunk`; `show vlan brief` on both |
| Subinterface is down/down | `encapsulation dot1Q` missing, or the VLAN is not allowed on the trunk | `show ip interface brief`; `show interfaces Fa0/0.10` |
| Ping to another VLAN fails but same-VLAN works | Host has no gateway, or a wrong one | `ipconfig` on the host; check against the addressing table |
| `%CDP-4-NATIVE_VLAN_MISMATCH` in the log | Native VLAN differs on the two trunk ends | `show interfaces trunk` on both switches |
| Host in VLAN 10 gets an address from another VLAN's range | Port is in the wrong VLAN, or the host was moved to another port | `show interfaces status`; `show vlan brief` |
| Trunk shows `not-trunking` or `auto` | One side is `switchport mode access`, or `nonegotiate` on one side only | `show interfaces Fa0/23 switchport` on both |

## Files

| File | What it is |
|------|------------|
| `01-vlans-trunking.pkt` | The finished Packet Tracer file, with all VLANs, trunks and subinterfaces configured and every ping in the steps working. |
| `screenshot.png` | One screenshot of the working lab: the topology with green links, plus a successful cross-VLAN ping on a PC's command prompt. |
| `configs/` | The device configs as plain text, one file per device (`SW1.txt`, `SW2.txt`, `R1.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
