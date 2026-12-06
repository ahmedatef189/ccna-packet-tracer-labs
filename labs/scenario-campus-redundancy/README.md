# Scenario: Campus Redundancy

A two-floor campus where nothing is allowed to be a single point of failure: four switches with redundant links, two gateways sharing one virtual address, and a wireless controller serving a staff SSID and a guest SSID that cannot see the inside network.

Scenario brief, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## The customer

A private training institute runs two floors of classrooms and offices: 60 staff machines, a server room, and a student network. Their old network was one switch and one router, and a power supply failure took the whole building offline for a morning. The operations manager's brief:

> I do not want one box failing to stop teaching. Staff and students need to keep working if a switch or a router dies. And students get Wi-Fi, but they must not be able to reach the office network or the file server.

The customer is a stand-in for a scenario, not a real engagement. The design, the configuration and the tests are real work.

## What this lab covers

Redundancy, which is mostly about what happens when you pull a cable. Four switches: two distribution switches joined by an EtherChannel trunk, and two access switches each dual-homed to both distribution switches. Two routers sit off the distribution pair and share one virtual gateway address per VLAN with HSRP, so a host's default gateway survives one router dying.

The switching side is where the thinking is. Four switches in a loop means Spanning Tree has to decide, and the decision is yours to make rather than the election's: distribution switch 1 is root for the staff, wireless and server VLANs, distribution switch 2 is root for the guest VLAN, and the other is secondary for each. Tune it that way and traffic takes the path you designed. Leave it to the defaults and one of your two uplinks sits idle while the other carries everything.

The wireless side adds two SSIDs on one controller: a corporate SSID mapped to the staff wireless VLAN, and a guest SSID mapped to its own VLAN. Packet Tracer's controller has no client isolation or guest role, so the isolation is enforced on the routers with an ACL, which is how a lot of real campuses do it anyway.

## Learning goals

- Design a two-tier campus with no single point of failure and say which failures each piece covers.
- Build an EtherChannel trunk between two distribution switches and confirm it is forwarding on every member link.
- Place the STP root deliberately per VLAN, and explain why the root bridge should be a distribution switch and never an access switch.
- Protect access ports with PortFast and BPDU guard so a loopback cable in a classroom does not take the campus down.
- Run HSRP between two routers as the gateway for every VLAN, with priority, preempt and interface tracking.
- Serve two SSIDs from one controller with different VLANs, and prove that a guest client cannot reach an internal address.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Distribution switches | Switch **3560-24PS** | 2 | Layer 2 here, with trunks, the EtherChannel, and the STP root role. |
| Access switches | Switch **2960-24TT** | 2 | One per floor, each dual-homed with its two gigabit uplinks. |
| Gateway routers | Router **2911** | 2 | One LAN port each, trunked to its own distribution switch. HSRP pair. |
| Wireless LAN controller | **WLC-3504** | 1 | Two WLANs, two dynamic interfaces. |
| Lightweight access points | **AccessPoint-PT** | 2 | One per floor, both on the management VLAN. |
| Server | Server-PT | 1 | File server in the server VLAN. |
| Staff PCs | PC-PT | 3 | On the access switches, staff VLAN. |
| Wireless clients | Laptop-PT | 2 | One joins the corporate SSID, one the guest SSID. |

## Topology

```
              R1 (HSRP active)              R2 (HSRP standby)
                 G0/0 |                          | G0/0
                      | trunk                    | trunk
              +---------------+          +---------------+
              |   SW-D1       |==========|   SW-D2       |   EtherChannel Po1 (Fa0/1-2)
              |  3560-24PS    |  trunk   |  3560-24PS    |
              +---------------+          +---------------+
                | Fa0/3    | Fa0/4          | Fa0/4   | Fa0/3
                |          |                |         |
        +---------------+  |                |  +---------------+
        |   SW-A1       |<-+----------------+->|   SW-A2       |
        |  2960-24TT    |  dual-homed uplinks  |  2960-24TT    |
        +---------------+                      +---------------+
          |    |    |                              |    |
        PC-A  PC-B  AP1                          PC-C  AP2

              SW-D1 Fa0/5 --- WLC-3504 (management port)
              SW-D1 Fa0/10 --- SRV1
```

| From | To | Cable | Notes |
|------|----|-------|-------|
| R1 G0/0 | SW-D1 Fa0/23 | Straight-through | Trunk, all VLANs, native 99 |
| R2 G0/0 | SW-D2 Fa0/23 | Straight-through | Trunk, all VLANs, native 99 |
| SW-D1 Fa0/1 | SW-D2 Fa0/1 | Cross-over | EtherChannel member, LACP |
| SW-D1 Fa0/2 | SW-D2 Fa0/2 | Cross-over | EtherChannel member, LACP |
| SW-D1 Fa0/3 | SW-A1 G0/1 | Cross-over | Trunk |
| SW-D2 Fa0/4 | SW-A1 G0/2 | Cross-over | Trunk |
| SW-D1 Fa0/4 | SW-A2 G0/1 | Cross-over | Trunk |
| SW-D2 Fa0/3 | SW-A2 G0/2 | Cross-over | Trunk |
| SW-D1 Fa0/5 | WLC-3504 management port | Straight-through | Access, VLAN 99 |
| SW-D1 Fa0/10 | SRV1 | Straight-through | Access, VLAN 50 |
| SW-A1 Fa0/1 | AP1 | Straight-through | Access, VLAN 99 |
| SW-A2 Fa0/1 | AP2 | Straight-through | Access, VLAN 99 |
| SW-A1 Fa0/2, Fa0/3 | PC-A, PC-B | Straight-through | Access, VLAN 10 |
| SW-A2 Fa0/2 | PC-C | Straight-through | Access, VLAN 10 |

Cross-over for the switch-to-switch links matters in Packet Tracer, which does not auto-negotiate crossover on these models. Straight-through will show the link down and you will spend an hour on it.

## Addressing plan

| VLAN | Name | Subnet | HSRP virtual gateway |
|------|------|--------|----------------------|
| 10 | STAFF | 10.30.10.0/24 | 10.30.10.1 (group 10) |
| 20 | CORP-WIFI | 10.30.20.0/24 | 10.30.20.1 (group 20) |
| 30 | GUEST-WIFI | 10.30.30.0/24 | 10.30.30.1 (group 30) |
| 50 | SERVERS | 10.30.50.0/24 | 10.30.50.1 (group 50) |
| 99 | MGMT | 10.30.99.0/24 | 10.30.99.1 (group 99, native) |

| Device | Address |
|--------|---------|
| R1 (active) | 10.30.10.2, 10.30.20.2, 10.30.30.2, 10.30.50.2, 10.30.99.2 |
| R2 (standby) | 10.30.10.3, 10.30.20.3, 10.30.30.3, 10.30.50.3, 10.30.99.3 |
| SW-D1 Vlan99 | 10.30.99.11 |
| SW-D2 Vlan99 | 10.30.99.12 |
| SW-A1 Vlan99 | 10.30.99.21 |
| SW-A2 Vlan99 | 10.30.99.22 |
| WLC management | 10.30.99.50 |
| AP1, AP2 | DHCP from the management pool, 10.30.99.100 and .101 |
| SRV1 | 10.30.50.10 |
| Staff PCs | DHCP, 10.30.10.0/24 |
| Corporate Wi-Fi clients | DHCP, 10.30.20.0/24 |
| Guest Wi-Fi clients | DHCP, 10.30.30.0/24 |

DHCP for every VLAN is served from the HSRP pair with `ip helper-address` on the distribution switches pointing at both router addresses. That detail is the one people skip: a relay pointing only at R1 leaves every wireless client without an address the moment R1 goes down, which defeats the whole point of the exercise.

## Key commands and concepts to practise

The EtherChannel, built with LACP and made a trunk:

```
SW-D1(config)# interface range Fa0/1-2
SW-D1(config-if-range)# channel-group 1 mode active
SW-D1(config)# interface Port-channel1
SW-D1(config-if)# switchport mode trunk
SW-D1(config-if)# switchport trunk allowed vlan 10,20,30,50,99
SW-D1(config-if)# switchport trunk native vlan 99
```

The same commands on SW-D2. Configure the trunk on the Port-channel interface, not on the members, or the two halves will disagree.

STP root placement, deliberately opposite per VLAN:

```
SW-D1(config)# spanning-tree mode rapid-pvst
SW-D1(config)# spanning-tree vlan 10,20,50,99 root primary
SW-D1(config)# spanning-tree vlan 30 root secondary

SW-D2(config)# spanning-tree mode rapid-pvst
SW-D2(config)# spanning-tree vlan 30 root primary
SW-D2(config)# spanning-tree vlan 10,20,50,99 root secondary
```

Access ports, with PortFast and BPDU guard:

```
SW-A1(config)# spanning-tree portfast default
SW-A1(config)# spanning-tree portfast bpduguard default
```

HSRP on both routers, one group per VLAN, R1 preferred:

```
R1(config)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 10.30.10.2 255.255.255.0
R1(config-subif)# standby 10 ip 10.30.10.1
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt
```

R2 gets the same with .3 as its address, default priority 100, and preempt. Preempt is what makes the preferred router take the gateway back after it recovers; without it the standby stays active until it fails, which is not what "preferred" means.

This scenario gives each router one LAN port and no WAN, so the failure the pair reacts to is the LAN port itself. Add a circuit behind the routers later and the next step is `standby <group> track` with a decrement, so the pair reacts to a failure behind the router rather than only to the router dying.

The wireless side, in the controller's GUI:

- Management interface 10.30.99.50/24, gateway 10.30.99.1, VLAN 99.
- Dynamic interface `corp-wifi` on VLAN 20, port 1.
- Dynamic interface `guest-wifi` on VLAN 30, port 2.
- WLAN `CORP-WIFI` with WPA2-PSK, mapped to `corp-wifi`.
- WLAN `GUEST-WIFI` with WPA2-PSK, mapped to `guest-wifi`.

Guest isolation, on the routers:

```
R1(config)# access-list 140 deny ip 10.30.30.0 0.0.0.255 10.30.0.0 0.0.255.255
R1(config)# access-list 140 permit ip 10.30.30.0 0.0.0.255 any
R1(config)# interface GigabitEthernet0/0.30
R1(config-subif)# ip access-group 140 in
```

Apply the same list on R2, otherwise the isolation lasts until the next HSRP failover.

Verification commands: `show etherchannel summary`, `show spanning-tree vlan 10`, `show spanning-tree vlan 30`, `show spanning-tree root`, `show standby brief`, `show interfaces trunk`, `show ip dhcp binding`, and the controller's client and AP lists.

Concepts to be able to explain: why the root bridge for a VLAN should be the distribution switch closest to the gateway; why an EtherChannel between two switches must be a trunk on the Port-channel interface and why a mismatched member leaves the bundle down; why HSRP priority alone does not fail traffic over without preempt; and why an access switch should never win a root election.

## Build steps

### 1. Place and cable the switching layer

Build the four switches and cable them exactly as in the table, cross-over for every switch-to-switch link. Nothing configured yet: confirm every link is up with `show interfaces status` on each switch.

### 2. VLANs on all four switches

Create VLANs 10, 20, 30, 50 and 99 on every switch. Consistency matters more than anywhere else in this repo: a VLAN missing on one switch shows up later as a single host that cannot reach anything.

### 3. EtherChannel between the distribution switches

Build Port-channel 1 from Fa0/1-2 on both distribution switches with LACP, then make the Port-channel a trunk with native VLAN 99. `show etherchannel summary` must show `Po1(SU)` with both members flagged `P` in the same bundle.

### 4. Access switch uplinks and access ports

Trunk both gigabit uplinks on each access switch to the two distribution switches, and put the host ports in VLAN 10, the AP ports in VLAN 99, and the server port in VLAN 50. Add `spanning-tree portfast default` and `spanning-tree portfast bpduguard default` on both access switches.

### 5. STP root placement

Set SW-D1 as root primary for VLANs 10, 20, 50 and 99 and secondary for 30. Set SW-D2 the other way round. Then check `show spanning-tree root` on all four switches: SW-D1 must be root for four VLANs and SW-D2 for one, and every access switch must reach its root over the uplink you intended.

### 6. Router subinterfaces and HSRP

Build five subinterfaces on each router, then the five HSRP groups with R1 at priority 110 and preempt on both routers. `show standby brief` on both must show R1 active on all five groups and R2 standby.

### 7. DHCP and the relays

Pools for staff, wireless, guest and management on both routers, so DHCP keeps working when the pair fails over, with `ip helper-address` on every distribution switch SVI pointing at both 10.30.x.2 and 10.30.x.3. Confirm a PC and an AP get addresses.

### 8. Controller and SSIDs

Configure the controller's management interface, two dynamic interfaces and two WLANs, then join both APs. Connect one laptop to CORP-WIFI and one to GUEST-WIFI. Both must appear in the controller's client list with the right VLAN, and each must get an address from its own pool.

### 9. Guest isolation and the failover tests

Apply access list 140 on both routers' guest subinterface. From the guest laptop, ping SRV1 (must fail) and ping the corporate wireless client (must fail). Then run the four failure tests below and record the result of each.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show etherchannel summary` | Is the bundle up on every member? | `Po1(SU)`, both members `P` |
| `show spanning-tree root` | Is the root where you put it? | SW-D1 root for 10,20,50,99; SW-D2 root for 30 |
| `show spanning-tree vlan 30` | Which port is blocking, and is it the one you expected? | The non-preferred uplink blocking, not the EtherChannel |
| `show standby brief` | Which router holds each virtual gateway? | R1 active on all five groups, R2 standby |
| `show interfaces trunk` | Are all trunks carrying every VLAN? | Allowed list 10,20,30,50,99 on every trunk |
| `show ip dhcp binding` | Do wireless clients get addresses from the right pool? | Corporate clients in 10.30.20.x, guest in 10.30.30.x |
| `ping 10.30.50.10` (from the guest laptop) | Is the guest SSID isolated? | Fails, and ACL 140's deny counter moves |
| Controller client list | Did both laptops associate? | Both listed, each with its SSID and VLAN |

The four failure tests, run one at a time and written down:

| Test | What to do | What must happen |
|------|------------|------------------|
| Router failure | Shut R1 G0/0 | R2 takes every HSRP group within ten seconds; pings to the virtual gateway continue after a few lost packets |
| Uplink failure | Shut SW-A1 G0/1 | SW-A1's traffic moves to G0/2; STP reconverges in about a second on rapid-pvst |
| EtherChannel member failure | Shut SW-D1 Fa0/1 | Po1 stays up on Fa0/2; no STP change, no outage |
| Access port loop | Cable SW-A1 Fa0/5 back to Fa0/6 | BPDU guard err-disables the port and the rest of the campus keeps working |

That last test is the one that sells the design in an interview: without BPDU guard, a loop in a classroom takes the campus down, and the fix is a shutdown port rather than a call to everyone in the building.

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| EtherChannel shows `SD` or one member `I` | Mode mismatch (one side `active`, other `on`), or a member port has a different VLAN config | `show etherchannel summary`; `show run interface Fa0/1` on both |
| Trunk up but one VLAN missing everywhere | VLAN not created on one switch, or not in the allowed list on a trunk | `show vlan brief`; `show interfaces trunk` |
| Access switch is the STP root | Root placement never applied, or priority left at default | `show spanning-tree root`; `show spanning-tree vlan 10` |
| HSRP stays on the standby after recovery | `preempt` missing | `show standby brief` |
| Wireless clients get no address | Relay points at one router only, or the dynamic interface VLAN does not match the pool | `show ip dhcp binding`; controller interface settings |
| Guest laptop reaches the server | ACL missing on the router that is currently active | `show run interface G0/0.30` on both routers |
| Access port goes err-disabled | BPDU guard tripped: a switch or a loopback cable on an access port | `show interfaces status err-disabled`; `show spanning-tree inconsistentports` |
| Link stays down on a switch-to-switch cable | Straight-through cable between switches | Swap for a cross-over |

## Files

| File | What it is |
|------|------------|
| `scenario-campus-redundancy.pkt` | The finished Packet Tracer file: EtherChannel, per-VLAN STP root placement, HSRP pair, controller with two SSIDs and both APs joined, guest ACL in place, all four failure tests passing. |
| `screenshot.png` | One screenshot of `show standby brief` on both routers beside the topology, plus the controller's client list showing both laptops on different SSIDs. |
| `configs/` | Device configs as plain text (`R1.txt`, `R2.txt`, `SW-D1.txt`, `SW-D2.txt`, `SW-A1.txt`, `SW-A2.txt`) and a text copy of the controller's interfaces and WLANs. |

The `.pkt` and the screenshot are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
