# OSPF Single Area

Three routers on one shared segment plus two LANs, all in OSPF area 0. You replace the hand-written routes from the previous lab with a dynamic routing protocol and then look at what OSPF actually decided: neighbours, DR and BDR, metrics, and which networks made it into the database.

Finished lab, built and verified in Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the verification screenshots are in this folder.

## What this lab covers

OSPFv2 in a single area, with three routers sharing a broadcast segment. That shared segment is what makes this lab worth doing: with three routers on one Ethernet segment, OSPF elects a Designated Router and a Backup, and the third router stays in DROTHER state with a full adjacency only to the DR and BDR.

Each router also has a loopback used as its router ID, and R1 and R3 each have a LAN. Everything is area 0, so the focus stays on neighbour formation, timers, cost and the database rather than on area types.

## Learning goals

- Configure OSPF with `router ospf`, `router-id` and `network ... area 0` statements, using wildcard masks correctly.
- Predict the DR and BDR election from interface priority and router ID, then force the result you want.
- Use `passive-interface` so LAN interfaces are advertised without forming adjacencies on them.
- Read `show ip ospf neighbor` and explain every state column, including why a router shows `2WAY/DROTHER`.
- Change the OSPF cost of a link and show the effect in `show ip route` and `show ip ospf interface`.
- Explain what `auto-cost reference-bandwidth` does when links are faster than 100 Mbps.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Routers | Router **2911** | 3 | G0/0 to the shared segment, G0/1 to the LAN where there is one. |
| Shared segment switch | Switch **2960-24TT** | 1 | Plain Layer 2 switch, default VLAN 1, no configuration needed. |
| LAN switches | Switch **2960-24TT** | 2 | One behind R1, one behind R3. |
| End hosts | PC-PT | 2 | One on each LAN. |

## Topology

```
   R1 ----\
           \
   R2 ---- SW1 (10.0.0.0/24 shared segment)
           /
   R3 ----/
    |
   SW3
    |
  PC-B (192.168.30.0/24)

  R1 --- SW2 --- PC-A (192.168.10.0/24)
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 10.0.0.0/24 |
| R2 G0/0 | SW1 Fa0/2 | Straight-through | 10.0.0.0/24 |
| R3 G0/0 | SW1 Fa0/3 | Straight-through | 10.0.0.0/24 |
| R1 G0/1 | SW2 Fa0/1 | Straight-through | 192.168.10.0/24 |
| SW2 Fa0/2 | PC-A | Straight-through | VLAN 1 |
| R3 G0/1 | SW3 Fa0/1 | Straight-through | 192.168.30.0/24 |
| SW3 Fa0/2 | PC-B | Straight-through | VLAN 1 |

R2 has no LAN on purpose. It is a transit router, which makes the point that a router can be fully in OSPF with only the shared segment and a loopback.

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 10.0.0.1/24 |
| R1 | G0/1 | 192.168.10.1/24 |
| R1 | Lo0 | 1.1.1.1/32 |
| R2 | G0/0 | 10.0.0.2/24 |
| R2 | Lo0 | 2.2.2.2/32 |
| R3 | G0/0 | 10.0.0.3/24 |
| R3 | G0/1 | 192.168.30.1/24 |
| R3 | Lo0 | 3.3.3.3/32 |
| PC-A | - | 192.168.10.11/24, GW 192.168.10.1 |
| PC-B | - | 192.168.30.11/24, GW 192.168.30.1 |

## Key commands and concepts to practise

OSPF on each router, with the wildcard mask doing the work:

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.0.0 0.0.0.255 area 0
R1(config-router)# network 192.168.10.0 0.0.0.255 area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0
R1(config-router)# passive-interface GigabitEthernet0/1
```

Forcing the DR and BDR on the shared segment:

```
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip ospf priority 100
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip ospf priority 0
```

Cost and reference bandwidth:

```
R3(config)# interface GigabitEthernet0/1
R3(config-if)# ip ospf cost 50
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 10000
```

Verification commands: `show ip ospf neighbor`, `show ip ospf interface brief`, `show ip ospf interface G0/0`, `show ip protocols`, `show ip route ospf`, `show ip ospf database`, `show ip ospf`.

Concepts to be able to explain: the `network` command enables OSPF on interfaces that match, it does not advertise a route directly; the router ID is chosen from the manual `router-id`, then the highest loopback, then the highest physical interface; hello and dead timers must match or neighbours never form; on a broadcast segment the DR is the highest priority, then the highest router ID, and it is not preemptive, so a new router with a higher priority does not take over until the process restarts.

## Steps

1. Cable the topology and configure all interface addresses and loopbacks. No OSPF yet.
2. Confirm the three routers can ping each other on 10.0.0.0/24 and that each router can ping only its own LAN host.
3. Before enabling OSPF, decide who should be DR and BDR, and why.
4. Configure OSPF on R1, R2 and R3 with the router IDs and network statements above. Include the loopbacks.
5. Watch the adjacency form: `show ip ospf neighbor` should show two neighbours on each router, one in `FULL/DR` or `FULL/BDR` and one in `FULL/DROTHER` or `2WAY/DROTHER` depending on the router.
6. Add `passive-interface` on R1 G0/1 and R3 G0/1, then confirm the LANs are still advertised in `show ip route ospf` on the other routers.
7. Check that PC-A can reach PC-B. Then run `show ip route 192.168.30.11` on R1 and note the metric and next-hop.
8. Set R1's G0/0 priority to 0 and R2's to 100, then restart the OSPF process on all three (`clear ip ospf process`). Confirm the DR moved to R2.
9. Change R3's LAN cost to 50 and confirm the metric for 192.168.30.0/24 changed everywhere.
10. Optional: set `auto-cost reference-bandwidth 10000` on all three and compare costs before and after.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ip ospf neighbor` | Are all adjacencies up? | Every neighbour `FULL`, DR and BDR present |
| `show ip ospf interface brief` | Which interfaces run OSPF and at what cost? | G0/0 and G0/1 in area 0, loopback passive |
| `show ip protocols` | What is this router advertising? | Router ID correct, networks listed, passive interfaces listed |
| `show ip route ospf` | Did the remote LANs arrive? | `O` routes to the far LANs with sensible metrics |
| `show ip ospf database` | What is in the link-state database? | Router links for all three, one network link for the shared segment |
| `ping 192.168.30.11 source 192.168.10.1` (from R1) | Does routing actually work? | 5/5 replies |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| No neighbours at all | Interfaces still shut down, or the `network` statement does not match the interface address | `show ip interface brief`; `show ip ospf interface brief` |
| Neighbour stuck in `INIT` or `EXSTART` | Hello or dead timers differ, or MTU mismatch | `show ip ospf interface G0/0` on both ends |
| Neighbour in `2WAY/DROTHER` | Normal for a non-DR on a broadcast segment | Nothing to fix; check `show ip ospf neighbor` shows FULL to the DR |
| Remote LAN missing from the table | Wildcard mask wrong, so the interface is not enabled | `show ip ospf interface brief` |
| Routes present but pings fail | LAN host gateway wrong, or the LAN was never advertised | `show ip route` on the far router; `ipconfig` |
| DR is not the router you wanted | Election is not preemptive, or priority not set before the process started | `clear ip ospf process`, then recheck |

## Files

| File | What it is |
|------|------------|
| `04-ospf-single-area.pkt` | The finished Packet Tracer file: three routers in area 0, loopbacks as router IDs, both LANs advertised, adjacencies full on the shared segment. |
| `lab-04-tracert-verification.jpg` | `tracert` and `ping` from PC-A and PC-B: the path across the shared segment in two router hops, 0% packet loss in both directions. |
| `lab-04-ospf-verification.jpg` | `show ip ospf neighbor`, `show ip ospf interface brief`, `show ip protocols`, `show ip ospf database` and `show ip route ospf` on R1, R2 and R3, with the DR, BDR and DROTHER states visible. |
| `diagram.png` | The topology diagram used in this brief. |

The steps above are enough to rebuild the lab from scratch if you want the practice.

## Author

Eng/Ahmed Atef
