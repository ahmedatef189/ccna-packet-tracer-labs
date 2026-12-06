# Scenario: Branch Office Build

A 25-person branch office gets its own network from an empty rack: three user networks, one router doing DHCP and NAT, a private circuit to head office, and a rule that keeps visitors off the server.

Scenario brief, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## The customer

A regional logistics company is opening a branch: a sales desk, a dispatch desk, a small server room, and a waiting area where drivers sit. They have one rack, one broadband circuit, and one point-to-point circuit to head office. The IT manager's brief is four sentences:

> Three networks please: staff, phones and visitors. Visitors must not reach our server or our staff machines, but they do need the internet. Everything else should route to head office the way it does in the main building.

The customer is a stand-in for a scenario, not a real engagement. The design, the configuration and the tests are real work.

## What this lab covers

The ordinary shape of a small branch: one edge router with subinterfaces, two access switches, DHCP served from the router, NAT overload to the provider, OSPF to head office over the private circuit, and one extended ACL that makes the guest network behave the way the customer asked.

What makes it a scenario rather than an exercise is that every requirement comes from the customer's sentences and each one has a test attached. The guest rule is the one to watch: an ACL applied in the wrong direction blocks nothing, and a correct rule placed after a `permit any` also blocks nothing. Both look fine in `show run`. This brief makes you prove the rule with pings from a specific source address instead.

The voice network is the second half of the real shape. Phones sit in their own VLAN, tag their own traffic, and pass a PC through on their PC port. Get the voice VLAN wrong and the phone works while the PC behind it gets no address, which is a support ticket nobody enjoys.

Call control is not part of this scenario. The phones get an address and pass data traffic; the IP Telephony lab in this repo is where phones actually register and call.

## Learning goals

- Turn a customer's plain-language requirement into VLANs, subnets and one testable rule.
- Put a voice VLAN on an access port with `switchport voice vlan`, and explain how the phone tags its own frames while the PC behind it stays untagged.
- Serve three subnets from one router with DHCP pools, and give the phones a TFTP option.
- Translate only what needs translating: NAT overload for the user VLANs, nothing for the server VLAN.
- Run OSPF to head office on the private circuit while keeping internet traffic on the broadband circuit with a static default.
- Write an extended ACL that keeps guest traffic off two internal subnets while still letting it out to the internet, and prove it with source-pinned pings and hit counters.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Branch edge router | Router **2911** | 1 | G0/0 to the LAN trunk, G0/1 to the provider for internet, G0/2 to the private circuit to head office. |
| Head office router | Router **2911** | 1 | Stands in for head office. A loopback is the head office server farm. |
| Provider router | Router **2911** | 1 | Stands in for the ISP. A loopback is the internet. |
| Floor switch | Switch **2960-24TT** | 1 | Staff PCs and the two phones. |
| Server room switch | Switch **2960-24TT** | 1 | The server, the guest port, and the uplink to the floor. |
| File and web server | Server-PT | 1 | Sits in the server VLAN. Staff reach it, guests must not. |
| IP phones | **IP Phone 7960** | 2 | In the voice VLAN, with a PC passed through the phone's PC port. |
| Staff PCs | PC-PT | 3 | Two on the floor, one behind a phone. |
| Guest host | PC-PT | 1 | Stands in for the guest access point's uplink. On site this port feeds an AP. |

## Topology

```
   Internet stand-in                        Head office stand-in
   R-ISP  Lo0 203.0.113.10/32               R-HQ  Lo0 10.10.0.1/24
        G0/0 \                              / G0/0
              \   198.51.100.0/30   10.255.0.0/30
               \                        /
        G0/1    \                      /    G0/2
              +--------------------------+
              |         R-BR1            |
              |  NAT out G0/1            |
              |  OSPF out G0/2           |
              +--------------------------+
                        | G0/0 trunk (10, 20, 30, 50, 99)
                        |
              +--------------------------+
              |          SW1             |
              +--------------------------+
                |       |        |    G0/2
              PC-A    PC-B    PHONE1   |
           (VLAN 10)(VLAN 10)(VLAN 20) |
                                 |      |
                                PC-C    |
                             (VLAN 10)  |
                                    +--------------------------+
                                    |          SW2             |
                                    +--------------------------+
                                      |        |          |
                                    SRV1     PHONE2     GUEST-PC
                                  (VLAN 50) (VLAN 20)   (VLAN 30)
```

| From | To | Cable | Port mode |
|------|----|-------|-----------|
| R-BR1 G0/0 | SW1 G0/1 | Straight-through | Trunk, VLANs 10,20,30,50,99, native 99 |
| R-BR1 G0/1 | R-ISP G0/0 | Cross-over | Routed, 198.51.100.0/30 |
| R-BR1 G0/2 | R-HQ G0/0 | Cross-over | Routed, 10.255.0.0/30 |
| SW1 G0/2 | SW2 G0/1 | Cross-over | Trunk, same VLAN list |
| SW1 Fa0/1 | PC-A | Straight-through | Access, VLAN 10 |
| SW1 Fa0/2 | PC-B | Straight-through | Access, VLAN 10 |
| SW1 Fa0/3 | PHONE1 | Straight-through | Voice VLAN 20, data VLAN 10 |
| PHONE1 PC port | PC-C | Straight-through | Untagged, lands in VLAN 10 |
| SW2 Fa0/2 | SRV1 | Straight-through | Access, VLAN 50 |
| SW2 Fa0/3 | PHONE2 | Straight-through | Voice VLAN 20, data VLAN 10 |
| SW2 Fa0/5 | GUEST-PC | Straight-through | Access, VLAN 30 |

Cable PHONE1's PC port to PC-C, not the switch. That single cable is what makes the voice VLAN worth learning: two VLANs arrive on one access port, tagged and untagged.

## Addressing plan

| VLAN | Name | Subnet | Gateway on R-BR1 |
|------|------|--------|------------------|
| 10 | STAFF | 10.20.10.0/24 | 10.20.10.1 (G0/0.10) |
| 20 | VOICE | 10.20.20.0/24 | 10.20.20.1 (G0/0.20) |
| 30 | GUEST | 10.20.30.0/24 | 10.20.30.1 (G0/0.30) |
| 50 | SERVERS | 10.20.50.0/24 | 10.20.50.1 (G0/0.50) |
| 99 | MGMT | 10.20.99.0/24 | 10.20.99.1 (G0/0.99, native) |

| Device | Interface | Address |
|--------|-----------|---------|
| R-BR1 | G0/1 (to provider) | 198.51.100.2/30 |
| R-BR1 | G0/2 (to head office) | 10.255.0.1/30 |
| R-ISP | G0/0 | 198.51.100.1/30 |
| R-ISP | Lo0 (the internet) | 203.0.113.10/32 |
| R-HQ | G0/0 | 10.255.0.2/30 |
| R-HQ | Lo0 (head office servers) | 10.10.0.1/24 |
| SW1, SW2 | Vlan99 | 10.20.99.11, 10.20.99.12 |
| SRV1 | - | 10.20.50.10/24, GW 10.20.50.1 |
| PCs and phones | - | DHCP from R-BR1 |

The customer asked for three networks and the build has five. The server VLAN exists because the guest rule needs a subnet to point at, and the management VLAN exists because a trunk needs a native VLAN and switch management should not sit in a user subnet. That gap between what a customer asks for and what the design needs is worth being able to explain.

## Key commands and concepts to practise

VLANs, access ports, and the voice port:

```
SW1(config)# vlan 10
SW1(config-vlan)# name STAFF
SW1(config)# vlan 20
SW1(config-vlan)# name VOICE
SW1(config)# vlan 30
SW1(config-vlan)# name GUEST
SW1(config)# vlan 50
SW1(config-vlan)# name SERVERS
SW1(config)# vlan 99
SW1(config-vlan)# name MGMT

SW1(config)# interface Fa0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 20
```

Trunks:

```
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30,50,99
SW1(config-if)# switchport trunk native vlan 99
```

Subinterfaces, then DHCP:

```
R-BR1(config)# interface GigabitEthernet0/0
R-BR1(config-if)# no shutdown
R-BR1(config)# interface GigabitEthernet0/0.10
R-BR1(config-subif)# encapsulation dot1Q 10
R-BR1(config-subif)# ip address 10.20.10.1 255.255.255.0
R-BR1(config)# interface GigabitEthernet0/0.99
R-BR1(config-subif)# encapsulation dot1Q 99 native
R-BR1(config-subif)# ip address 10.20.99.1 255.255.255.0

R-BR1(config)# ip dhcp excluded-address 10.20.10.1 10.20.10.10
R-BR1(config)# ip dhcp pool STAFF
R-BR1(dhcp-config)# network 10.20.10.0 255.255.255.0
R-BR1(dhcp-config)# default-router 10.20.10.1
R-BR1(dhcp-config)# dns-server 203.0.113.10
R-BR1(config)# ip dhcp pool VOICE
R-BR1(dhcp-config)# network 10.20.20.0 255.255.255.0
R-BR1(dhcp-config)# default-router 10.20.20.1
R-BR1(dhcp-config)# option 150 ip 10.20.20.1
```

NAT overload, with the server VLAN left out on purpose:

```
R-BR1(config)# access-list 1 permit 10.20.10.0 0.0.0.255
R-BR1(config)# access-list 1 permit 10.20.20.0 0.0.0.255
R-BR1(config)# access-list 1 permit 10.20.30.0 0.0.0.255
R-BR1(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
R-BR1(config)# interface GigabitEthernet0/0.10
R-BR1(config-subif)# ip nat inside
R-BR1(config)# interface GigabitEthernet0/1
R-BR1(config-if)# ip nat outside
```

OSPF to head office, with the LAN interfaces passive:

```
R-BR1(config)# router ospf 1
R-BR1(config-router)# network 10.20.0.0 0.0.255.255 area 0
R-BR1(config-router)# network 10.255.0.0 0.0.0.3 area 0
R-BR1(config-router)# passive-interface GigabitEthernet0/0.10
R-BR1(config-router)# passive-interface GigabitEthernet0/0.20
R-BR1(config-router)# passive-interface GigabitEthernet0/0.30
R-BR1(config-router)# passive-interface GigabitEthernet0/0.50
R-BR1(config-router)# passive-interface GigabitEthernet0/0.99
R-BR1(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.1

R-HQ(config)# router ospf 1
R-HQ(config-router)# network 10.255.0.0 0.0.0.3 area 0
R-HQ(config-router)# network 10.10.0.0 0.0.0.255 area 0
```

Head office has its own internet circuit in this scenario, so neither router learns a default from the other. OSPF carries internal routes only.

The guest rule, applied inbound on the guest subinterface:

```
R-BR1(config)# access-list 130 deny ip 10.20.30.0 0.0.0.255 10.20.50.0 0.0.0.255
R-BR1(config)# access-list 130 deny ip 10.20.30.0 0.0.0.255 10.20.10.0 0.0.0.255
R-BR1(config)# access-list 130 permit ip 10.20.30.0 0.0.0.255 any
R-BR1(config)# interface GigabitEthernet0/0.30
R-BR1(config-subif)# ip access-group 130 in
```

Verification commands: `show vlan brief`, `show interfaces trunk`, `show interfaces Fa0/3 switchport`, `show ip interface brief`, `show ip dhcp binding`, `show ip nat translations`, `show ip access-lists 130`, `show ip ospf neighbor`, `show ip route ospf`.

Concepts to be able to explain: why the ACL is inbound on the guest subinterface and not outbound on the server subinterface (one rule at the source beats four rules at every destination); why the guest subnet has to appear in the NAT ACL as well as the filter ACL, and what happens if it does not; why the voice VLAN works without any tag on the PC's frames; and why the server VLAN is missing from NAT on purpose.

## Build steps

### 1. Cable and address the routers

Build the three routers and both switches, cable as in the table, and address R-BR1 G0/1, G0/2, R-ISP G0/0 and Lo0, and R-HQ G0/0 and Lo0. Leave the LAN side for the next step. Ping R-BR1 to R-ISP's loopback and to R-HQ's loopback. Nothing else works until those two links do.

### 2. VLANs, access ports and the voice port

Create the five VLANs on both switches, put the access ports in their VLANs, and set Fa0/3 on SW1 and Fa0/3 on SW2 as `switchport access vlan 10` plus `switchport voice vlan 20`. `show vlan brief` must show the ports under the right VLANs.

### 3. Trunks

Trunk G0/1 on SW1 to R-BR1, and G0/2 on SW1 to G0/1 on SW2. Allow only VLANs 10, 20, 30, 50 and 99, and set native VLAN 99 on every trunk end. `show interfaces trunk` on both switches must show the allowed list and native VLAN 99.

### 4. Router subinterfaces and DHCP

Build the five subinterfaces, with `encapsulation dot1Q 99 native` on the management one. Then the three DHCP pools. Set every PC and phone to DHCP and confirm with `ipconfig /all` that each one lands in the subnet you expected. The phone should show an address in 10.20.20.0/24 and the PC behind it an address in 10.20.10.0/24.

### 5. NAT overload

Add access list 1, the overload statement, and `ip nat inside` on the user subinterfaces with `ip nat outside` on G0/1. Ping 203.0.113.10 from PC-A and watch `show ip nat translations` on R-BR1. Then ping the same address from SRV1 and watch it fail: the server VLAN is not in the NAT list, so the packet leaves with a private source address and the provider has no route back to it. That failure is the design working as intended, not a fault to chase.

### 6. OSPF to head office

Run OSPF on R-BR1 and R-HQ, advertise the branch's VLAN range on the branch side and the loopback on the head office side, and make every LAN subinterface passive. `show ip ospf neighbor` must show R-HQ as FULL, and `show ip route ospf` on R-BR1 must show 10.10.0.0/24 as an O route. Ping PC-A to 10.10.0.1.

### 7. The guest rule

Apply access list 130 inbound on G0/0.30. From GUEST-PC, ping SRV1 (must fail), ping PC-A (must fail), and ping 203.0.113.10 (must succeed). Then check `show ip access-lists 130`: the two deny lines must have hit counters, and the permit line must be rising.

### 8. Prove it, then break it once

Run the whole verification table. Then break three things in turn and put them back: remove `switchport voice vlan 20` from SW1 Fa0/3 and watch PC-C keep working while PHONE1 falls into VLAN 10; remove VLAN 30 from SW1's trunk allowed list and watch the guest lose everything; move the `permit ip` line above the two denies and watch the guest reach the server again while `show run` still looks reasonable. That last one is the lesson worth keeping.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show vlan brief` | Are the VLANs there and are the ports in them? | Five VLANs listed, Fa0/3 under VLAN 10 with voice VLAN 20 |
| `show interfaces Fa0/3 switchport` | Is the voice VLAN on the port? | `Voice VLAN: 20`, access mode VLAN 10 |
| `show interfaces trunk` | Is the uplink carrying every VLAN? | Allowed list 10,20,30,50,99, native VLAN 99 |
| `show ip dhcp binding` | Who got an address, and from which pool? | Staff, voice and guest bindings, each in its own subnet |
| `show ip nat translations` | Is user traffic translating? | Entries for 10.20.10.x and 10.20.30.x, none for 10.20.50.x |
| `show ip access-lists 130` | Is the guest rule matching traffic? | Deny counters rising, permit counter rising |
| `ping 10.20.50.10 source 10.20.30.11` (from R-BR1) | Does the rule hold when traffic is generated elsewhere? | Fails, and the deny counter moves |
| `show ip ospf neighbor` | Is head office reachable over the private circuit? | R-HQ in FULL state |
| `show ip route ospf` | Did the head office route arrive? | 10.10.0.0/24 via 10.255.0.2 |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Guest reaches the server | ACL not applied, applied outbound, or a `permit` above the deny | `show run interface G0/0.30`; `show ip access-lists 130` |
| Guest has no internet but internal pings work | Guest subnet missing from the NAT access list | `show ip access-lists 1`; `show ip nat translations` stays empty |
| Phone works, PC behind it has no address | Data VLAN wrong on the port, or the PC is cabled to the switch instead of the phone | `show interfaces Fa0/3 switchport`; check the cable |
| Phone lands in the staff subnet | `switchport voice vlan` missing, so the phone takes the access VLAN | `show ip dhcp binding`; `show interfaces Fa0/3 switchport` |
| PC gets 169.254.x.x | VLAN not allowed on the trunk, or the subinterface is down | `show interfaces trunk`; `show ip interface brief` |
| OSPF neighbour is up but no routes arrive | `passive-interface` applied to the WAN link, or a `network` statement missing | `show ip ospf interface brief`; `show ip protocols` |
| Neighbour stuck in EXSTART or EXCHANGE | MTU mismatch on the link | `show ip ospf neighbor`; `show interfaces G0/2` |
| Everything to the internet fails after the ACL | The guest subnet is permitted by the filter ACL but the ACL also blocks DNS or the return path | `show ip access-lists 130`; ping by address first, then by name |

One decision the customer did not make: the guest network can reach head office's 10.10.0.0/24, because the permit line allows any destination that is not the two internal subnets. That is usually fine, but write it down as a decision rather than letting it be an accident. If the customer wants guests cut off from head office too, that is one more deny line, and the brief is where it gets recorded.

## Files

| File | What it is |
|------|------------|
| `scenario-branch-office.pkt` | The finished Packet Tracer file: five VLANs, voice ports, trunks, DHCP, NAT overload, OSPF to head office and the guest ACL, with every test in the verification table passing. |
| `screenshot.png` | One screenshot of the topology with green links, plus a PC's command prompt showing the guest ping to the server failing and the guest ping to the internet succeeding. |
| `configs/` | Device configs as plain text, one file per device (`R-BR1.txt`, `R-HQ.txt`, `R-ISP.txt`, `SW1.txt`, `SW2.txt`). |

The `.pkt` and the screenshot are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
