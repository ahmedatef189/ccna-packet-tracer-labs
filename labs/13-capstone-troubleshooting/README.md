# Capstone: Multi-Site Build and Troubleshooting

One network that uses everything in this repo: two sites, VLANs and trunks, EtherChannel and STP, OSPF, DHCP, NAT and ACLs, HSRP at the HQ gateway, a wireless LAN, and a set of faults you inject yourself and then hunt down from the symptoms alone.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

A small company with an HQ and a branch, joined by a WAN link through a provider router. HQ has a core and an access switch with an EtherChannel between them, three VLANs, a wireless controller with one AP, a server in its own VLAN, and two gateway routers running HSRP. The branch is one router and one switch. OSPF carries the internal routes, both edges NAT their users to the provider, and ACLs limit management access.

The build is half the lab. The other half is the fault sheet: once the network works, you break it in six specific ways, write down the symptom for each, then fix them by diagnosis only. That is the skill this repo has been building toward, and it is what an interview or a first week on the job actually tests.

## Learning goals

- Build a complete multi-site network from a written design, with no step-by-step hand-holding.
- Make every layer work together: switching, routing, address assignment, translation, filtering, redundancy and wireless.
- Diagnose from a symptom to a layer, then to a device, then to a command, without changing configs at random.
- Keep a fault sheet: symptom, what you checked, what it was, what fixed it.
- Prove a fix with evidence, not with "it works now".

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| HQ edge routers (HSRP pair) | Router **2911** | 2 | Both on the HQ core VLAN, both with a WAN link to the provider. |
| Branch edge router | Router **2911** | 1 | One LAN port, one WAN port. |
| Provider router | Router **2911** | 1 | Stands in for the internet; a loopback is the public server. |
| HQ core switch | Switch **3560-24PS** | 1 | Trunks, EtherChannel, STP root, DHCP snooping. |
| HQ access switch | Switch **2960-24TT** | 1 | Access ports with port security. |
| Branch switch | Switch **2960-24TT** | 1 | Branch access ports. |
| Wireless LAN controller | **WLC-3504** | 1 | One SSID, one AP. |
| Lightweight AP | **AccessPoint-PT** | 1 | Joins the controller. |
| Server | Server-PT | 1 | HQ server VLAN. |
| Wired hosts | PC-PT | 3 | Two at HQ, one at the branch. |
| Wireless clients | Laptop-PT | 1 | Joins the SSID. |

## Topology

```
   HQ                                                    Branch
   PC-A, PC-B --- SW2 (access) --- SW1 (core) --- R1 ---  \
                                     |            R2 ------ R3 (provider) --- R4 --- SW3 --- PC-C
                                    WLC --- AP1        /
                                     |          \_____/
                                  SRV1          WAN links
```

| From | To | Cable | Notes |
|------|----|-------|-------|
| R1 G0/0 | SW1 Fa0/24 | Straight-through | Trunk, HSRP group 10 |
| R2 G0/0 | SW1 Fa0/23 | Straight-through | Trunk, HSRP group 10 |
| SW1 Fa0/1, Fa0/2 | SW2 Fa0/1, Fa0/2 | Cross-over | LACP EtherChannel, trunk |
| SW1 Fa0/3 | WLC-3504 management port | Straight-through | VLAN 30 (management) |
| SW1 Fa0/4 | AP1 | Straight-through | VLAN 30 |
| SW2 Fa0/3, Fa0/4 | PC-A, PC-B | Straight-through | VLAN 10 |
| SW2 Fa0/5 | SRV1 | Straight-through | VLAN 20 |
| R1 G0/1 | R3 G0/0 | Cross-over | WAN, 209.165.200.224/30 |
| R2 G0/1 | R3 G0/1 | Cross-over | WAN, 209.165.200.228/30 |
| R4 G0/1 | R3 G0/2 | Cross-over | Branch WAN, 209.165.200.232/30 |
| R4 G0/0 | SW3 Fa0/1 | Straight-through | Branch LAN |
| SW3 Fa0/2 | PC-C | Straight-through | Branch VLAN 1 |

## Addressing plan

| What | HQ | Branch |
|------|----|--------|
| Users | VLAN 10, 192.168.10.0/24 | VLAN 1, 192.168.40.0/24 |
| Servers | VLAN 20, 192.168.20.0/24 | - |
| Management / wireless | VLAN 30, 192.168.30.0/24 | - |
| Native | VLAN 99, 192.168.99.0/24 | - |
| HSRP virtual gateway (users) | 192.168.10.1 | - |
| R1 / R2 real addresses | 192.168.10.2 / 192.168.10.3 | - |
| WAN to provider | 209.165.200.225 and .229 /30 | 209.165.200.233/30 |
| Provider loopback | 203.0.113.10/32 (the "internet") | - |
| NAT pool for users | R1 and R2 overload to their WAN address | R4 overloads to its WAN address |

DHCP for all HQ VLANs lives on the HQ gateway pair, with the branch pool on R4. OSPF area 0 on R1, R2 and R4, with the WAN links in the same area and a default route from each edge to the provider. Static NAT publishes the HQ server at 209.165.200.230.

## Key commands and concepts to practise

Every one of these appears in an earlier lab; here they have to work together.

```
! Switching
SW1(config)# interface range Fa0/1-2
SW1(config-if-range)# channel-group 1 mode active
SW1(config)# spanning-tree vlan 10,20,30,99 root primary
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10,20,30
SW2(config)# interface range Fa0/3-5
SW2(config-if-range)# switchport port-security
SW2(config-if-range)# switchport port-security mac-address sticky

! Redundancy
R1(config)# interface GigabitEthernet0/0.10
R1(config-subif)# standby 10 ip 192.168.10.1
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt

! Routing
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.0.0 0.0.255.255 area 0
R1(config-router)# default-information originate

! Translation and filtering
R1(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
R1(config)# ip nat inside source static 192.168.20.10 209.165.200.230
R1(config)# access-list 10 permit 192.168.30.0 0.0.0.255
R1(config)# line vty 0 4
R1(config-line)# access-class 10 in
```

Verification commands to have ready: `show ip interface brief`, `show interfaces trunk`, `show etherchannel summary`, `show spanning-tree vlan 10`, `show ip route`, `show ip ospf neighbor`, `show standby brief`, `show ip dhcp binding`, `show ip nat translations`, `show access-lists`, `show port-security`, `show ip dhcp snooping binding`, and the controller's AP and client lists.

## Steps

1. Build HQ switching first: VLANs on both switches, the EtherChannel trunk, SW1 as root. Nothing else works until this does.
2. Build the gateway pair: subinterfaces, HSRP, DHCP pools, and a static route to the provider. Confirm a PC in VLAN 10 can reach its own gateway and the server.
3. Build the branch: R4 with its LAN, its DHCP pool and its WAN link. Confirm PC-C can reach its own gateway.
4. Add OSPF on R1, R2 and R4 and confirm every internal subnet appears in `show ip route` on all three. Confirm HSRP is still active and still passing traffic.
5. Add NAT on both edges and a default route to the provider. Confirm a PC at each site can reach 203.0.113.10, and that the published server is reachable from the provider.
6. Add the ACLs: VTY access limited to the management VLAN, and an extended ACL at the HQ edge that blocks the server VLAN from the internet while allowing users.
7. Build the wireless side: controller management address, dynamic interface for VLAN 10, one SSID, AP joined, laptop associated and getting an address.
8. Run the full check: PC-A to PC-C, PC-C to the server, laptop to the server, everyone to 203.0.113.10 except the server VLAN. Save this working file.
9. Now make the broken copy. Inject the six faults below, one at a time, saving after each so you know exactly what you changed. Then close the file, reopen the broken copy, and diagnose all six using only the symptoms.

## Faults to inject

| # | Fault | The symptom a user would report |
|---|-------|--------------------------------|
| 1 | Remove VLAN 20 from the allowed list on one side of the EtherChannel trunk | Server unreachable from the branch and from wireless, users fine |
| 2 | Change the native VLAN on one trunk end only | Intermittent loss, `%CDP-4-NATIVE_VLAN_MISMATCH` in the log |
| 3 | Set one EtherChannel member to `mode on` and leave the other `active` | Everything at HQ slows down and one side of the bundle goes unused |
| 4 | Remove `default-router` from the users DHCP pool | New PCs get an address but cannot leave their own VLAN |
| 5 | Change an OSPF `network` wildcard so the server VLAN is not advertised | Branch and wireless cannot reach the server, HQ users can |
| 6 | Move the extended ACL's deny above its permits, or apply it in the wrong direction | Users lose internet, or the server becomes reachable from outside when it should not be |

Add your own seventh if you want: shut one HSRP router's LAN interface and see whether the users notice.

## Verification

| Check | Question | Healthy sign |
|-------|----------|--------------|
| End-to-end pings, all pairs | Does everything reach everything it should? | Every allowed pair replies; blocked pairs do not |
| `show ip ospf neighbor` on R1, R2, R4 | Is the routing domain intact? | All adjacencies FULL |
| `show standby brief` | Is the gateway redundant? | One active, one standby, same virtual IP |
| `show ip nat translations` | Is translation working on both edges? | Dynamic entries per site, plus the static for the server |
| `show interfaces trunk` and `show etherchannel summary` | Is the HQ core sound? | Bundle up, VLANs allowed, native VLAN matching |
| `show ip dhcp binding` | Does every host have an address from the right pool? | Each host in its own VLAN's range |
| Controller AP and client lists | Is the wireless side healthy? | AP joined, laptop associated with a VLAN 10 address |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| One VLAN missing everywhere | Trunk allowed list on one side, or the VLAN was never created on a switch | `show interfaces trunk`; `show vlan brief` on each switch |
| Branch cannot reach HQ but HQ can reach branch | Return route missing, or OSPF not enabled on the branch WAN interface | `show ip route` on R4; `show ip ospf interface brief` |
| Internet works, server does not | NAT ACL excludes the server VLAN, or the static NAT is wrong | `show ip nat translations`; `show access-lists` |
| Wireless clients get the wrong subnet | WLAN mapped to the wrong dynamic interface | Controller WLAN advanced page |
| Failover does not work | Standby router has no route out, or preempt missing | `show standby brief`; `show ip route` on the standby |
| Everything works, then stops after a reload | Sticky MACs or config changes never saved | `write memory`; compare `show run` with `show start` |

## Files

| File | What it is |
|------|------------|
| `13-capstone-troubleshooting.pkt` | The finished, working Packet Tracer file for the whole two-site network, saved before any faults are injected. |
| `screenshot.png` | One screenshot of the working topology with green links, plus one end-to-end ping from the branch to the HQ server. |
| `configs/` | Device configs as plain text for every router and switch, plus a filled-in fault sheet (`faults.md`) with the six faults, their symptoms and your fixes. |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
