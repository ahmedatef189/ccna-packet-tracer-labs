# Static Routing

Three routers, three LANs, and a triangular set of links. You build the reachability by hand with static routes, then make one path a backup that only shows up when the primary dies.

Finished lab, built and verified in Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the verification screenshots are in this folder.

## What this lab covers

R1, R2 and R3 each own a LAN, and every LAN has to reach every other LAN. The primary path runs R1 to R2 to R3. The direct R1-R3 link is spare capacity, kept out of the routing table with a floating static route until the R1-R2 link fails.

This is the lab where the routing table stops being a mystery: connected routes, a next-hop static, an exit-interface static, a summary, a default, and a floating static with a higher administrative distance all end up in the same table, and you have to say which one wins and why.

## Learning goals

- Read `show ip route` and tell connected, static and candidate-default routes apart by their code and AD.
- Configure a static route with a next-hop address and one with an exit interface, and explain why next-hop is the safer choice on Ethernet.
- Use a default route (`0.0.0.0/0`) and show that a more specific static route still wins over it.
- Configure a floating static route with AD 200 so it only installs when the primary route disappears.
- Use `traceroute` to prove which path traffic actually takes, not which path you think you configured.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Routers | Router **2911** | 3 | Three GigabitEthernet ports each (G0/0, G0/1, G0/2), enough for the triangle plus a LAN. |
| Access switches | Switch **2960-24TT** | 3 | One per LAN, default VLAN only, no configuration needed. |
| End hosts | PC-PT | 3 | One per LAN. |

## Topology

```
        R1 ---- 10.0.12.0/30 ---- R2
        |  \                     /  |
        |   \  10.0.13.0/30     /   |
        |    \                 /    |
        |     \               /     |
  192.168.10.0/24 \         / 192.168.20.0/24
        |          10.0.23.0/30      |
       SW1            \             SW2
        |              \            |
      PC-A              R3 ------- SW3 --- PC-C
                        |
                    192.168.30.0/24
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | R2 G0/0 | Cross-over | 10.0.12.0/30 (primary) |
| R2 G0/1 | R3 G0/0 | Cross-over | 10.0.23.0/30 |
| R1 G0/1 | R3 G0/1 | Cross-over | 10.0.13.0/30 (backup) |
| R1 G0/2 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 |
| R2 G0/2 | SW2 Fa0/1 | Straight-through | 192.168.20.0/24 |
| R3 G0/2 | SW3 Fa0/1 | Straight-through | 192.168.30.0/24 |
| SW1 Fa0/2 | PC-A | Straight-through | VLAN 1 |
| SW2 Fa0/2 | PC-B | Straight-through | VLAN 1 |
| SW3 Fa0/2 | PC-C | Straight-through | VLAN 1 |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 10.0.12.1/30 |
| R1 | G0/1 | 10.0.13.1/30 |
| R1 | G0/2 | 192.168.10.1/24 |
| R2 | G0/0 | 10.0.12.2/30 |
| R2 | G0/1 | 10.0.23.1/30 |
| R2 | G0/2 | 192.168.20.1/24 |
| R3 | G0/0 | 10.0.23.2/30 |
| R3 | G0/1 | 10.0.13.2/30 |
| R3 | G0/2 | 192.168.30.1/24 |
| PC-A | - | 192.168.10.11/24, GW 192.168.10.1 |
| PC-B | - | 192.168.20.11/24, GW 192.168.20.1 |
| PC-C | - | 192.168.30.11/24, GW 192.168.30.1 |

## Key commands and concepts to practise

Primary routes on R1:

```
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.12.2
R1(config)# ip route 192.168.30.0 255.255.255.0 10.0.12.2
R1(config)# ip route 10.0.23.0 255.255.255.252 10.0.12.2
```

The backup, only installed if the R2 path is gone:

```
R1(config)# ip route 192.168.30.0 255.255.255.0 10.0.13.2 200
```

An exit-interface route, for comparison:

```
R2(config)# ip route 192.168.10.0 255.255.255.0 GigabitEthernet0/0
```

A default route and a summary:

```
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.12.2
R2(config)# ip route 192.168.0.0 255.255.0.0 10.0.12.1
```

Verification commands: `show ip route`, `show ip route static`, `show ip route 192.168.30.11`, `show ip interface brief`, `show running-config | include ip route`, `ping` with a source address, and `traceroute` between PCs.

Concepts to be able to explain: connected routes have AD 0 and always beat a static; static routes default to AD 1 and 255 means "never install this"; a longer prefix wins before AD is even considered; and an exit-interface route on Ethernet forces the router to ARP for every destination in the range, which is why next-hop is preferred.

## Steps

1. Cable as in the table and give every router interface its address, plus `no shutdown`. Give each PC its address and gateway.
2. Confirm each router sees only its connected networks: `show ip route` on R1 must show 10.0.12.0/30, 10.0.13.0/30 and 192.168.10.0/24 and nothing else.
3. Ping R1 to R2 and R1 to R3 across the point-to-point links. All four /30 links must work before you add any static route.
4. On R1 add the two statics for the far LANs through R2. Ping PC-A to PC-B, then PC-A to PC-C.
5. On R2 and R3 add the return routes. Full mesh reachability now works; prove it with `traceroute` from PC-A to PC-C and note the hop list.
6. Add the floating static on R1 for 192.168.30.0/24 with AD 200. `show ip route` must still show only one route to that network, the AD 1 one.
7. Break the primary: `shutdown` on R1 G0/0. Wait a few seconds and run `show ip route` again. The AD 200 route should now be installed and PC-A to PC-C should still work through R3. `traceroute` must show the different path.
8. Bring G0/0 back up and confirm the floating route disappears from the table on its own.
9. Optional: replace R1's two specific statics with a default route, and check that the specific route to 192.168.30.0/24 still wins.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ip route` | What is installed, and from where? | `S` for statics, `S*` for the default, one route per remote network |
| `show ip route 192.168.30.11` | Which route will be used for this host? | The AD 1 route via 10.0.12.2, then via 10.0.13.2 after the failure |
| `show ip route static` | Do all configured statics appear? | Every `ip route` line listed; the floating one absent while the primary is up |
| `traceroute 192.168.30.11` (from PC-A) | Which path is traffic taking? | Two hops via R2 normally, one hop via R3 after the failure |
| `ping 192.168.20.11 source 192.168.10.1` (from R1) | Does R1 itself have reachability? | 5/5 replies |
| `show running-config \| include ip route` | Are the routes actually saved as intended? | Exact prefix, mask, next-hop and AD |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Ping works one way only | Return route missing on the far router | `show ip route` on both ends |
| Static route does not appear in the table | Next-hop not reachable, or a wrong mask | `show ip route`; ping the next-hop |
| Floating static took over while the primary is up | AD set lower than 1, or the primary route is missing | `show ip route static`; check the AD number on each line |
| Everything works from the router but not from the PC | PC gateway wrong or missing | `ipconfig` on the PC |
| Exit-interface route fails on Ethernet | Router ARPs for every destination, and PT may not proxy-ARP | Compare with the same route using a next-hop address |
| Default route swallows traffic it should not | A more specific prefix was never configured | `show ip route 192.168.30.11` |

## Files

| File | What it is |
|------|------------|
| `03-static-routing.pkt` | The finished Packet Tracer file with all static, default and floating routes configured and the failover tested. |
| `lab-03-tracert-verification.jpg` | `tracert` from PC-A, PC-B and PC-C: the full path across the three LANs, each remote LAN reached in two router hops through R2. |
| `lab-03-routing-table-verification.jpg` | `show ip route static` on R1, R2 and R3: every static in the table, with R1's floating route to 192.168.30.0/24 absent while the primary path is up. |
| `lab-03-failover-verification.jpg` | The failover test with R1 G0/0 shut down: R1 installs `S 192.168.30.0/24 [200/0] via 10.0.13.2`, PC-A still pings PC-C over R3, and PC-A to PC-B fails because that path went down with the link. |
| `diagram.png` | The topology diagram used in this brief. |

The steps above are enough to rebuild the lab from scratch if you want the practice.

## Author

Eng/Ahmed Atef
