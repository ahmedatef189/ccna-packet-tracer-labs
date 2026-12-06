# IPv6 and OSPFv3

Two routers running IPv4 and IPv6 side by side on the same links, with the IPv6 side routed by OSPFv3, hosts getting their addresses by SLAAC, and every IPv6 habit you will need on real gear: link-local addresses, EUI-64, prefix advertisement and neighbour discovery.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

A dual-stack network. IPv4 keeps working exactly as it did in the earlier labs, and IPv6 is added on top of it on the same interfaces. R1 and R2 are joined by a /64 WAN link, each has a LAN /64, and OSPFv3 in area 0 carries the IPv6 routes. The PCs get their IPv6 address, prefix length and default gateway from Router Advertisement, not from DHCP.

The lab is deliberately dual-stack because that is what you meet in the field: you rarely get to build IPv6-only, you add it to a network that already works.

## Learning goals

- Enable IPv6 routing and put addresses on interfaces, both manually and with EUI-64.
- Explain link-local addresses, how they are formed, and why OSPFv3 neighbours form over them.
- Configure Router Advertisement so a host builds its own address and default route by SLAAC.
- Run OSPFv3 with a router ID and passive interfaces, and read `show ipv6 ospf neighbor`.
- Ping and traceroute over IPv6, and prove IPv4 and IPv6 are independent paths.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Routers | Router **2911** | 2 | IPv6 routing is supported on the 2911 in Packet Tracer. |
| Access switches | Switch **2960-24TT** | 2 | One per LAN. |
| End hosts | PC-PT | 2 | Set to DHCP for IPv4 and automatic for IPv6. |

## Topology

```
  PC-A --- SW1 --- G0/0  R1  G0/1 ---- G0/0  R2  G0/1 --- SW2 --- PC-B
```

| From | To | Cable | IPv4 network | IPv6 network |
|------|----|-------|--------------|--------------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 | 2001:db8:10::/64 |
| SW1 Fa0/2 | PC-A | Straight-through | VLAN 1 | same |
| R1 G0/1 | R2 G0/0 | Cross-over | 10.0.12.0/30 | 2001:db8:12::/64 |
| R2 G0/1 | SW2 Fa0/1 | Straight-through | 192.168.20.0/24 | 2001:db8:20::/64 |
| SW2 Fa0/2 | PC-B | Straight-through | VLAN 1 | same |

## Addressing plan

| Device | Interface | IPv4 | IPv6 |
|--------|-----------|------|------|
| R1 | G0/0 | 192.168.10.1/24 | 2001:db8:10::1/64 |
| R1 | G0/1 | 10.0.12.1/30 | 2001:db8:12::1/64 |
| R2 | G0/0 | 10.0.12.2/30 | 2001:db8:12::2/64 |
| R2 | G0/1 | 192.168.20.1/24 | 2001:db8:20::1/64 |
| PC-A | - | 192.168.10.11/24, GW .1 | SLAAC from R1 |
| PC-B | - | 192.168.20.11/24, GW .1 | SLAAC from R2 |

Documentation prefixes from 2001:db8::/32 are used on purpose: they are reserved for examples, so nothing here can collide with a real network.

## Key commands and concepts to practise

Turning IPv6 on and addressing interfaces:

```
R1(config)# ipv6 unicast-routing
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ipv6 address 2001:db8:10::1/64
R1(config-if)# ipv6 enable
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ipv6 address 2001:db8:12::1/64
```

EUI-64 on a LAN, so the host part comes from the interface MAC:

```
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ipv6 address 2001:db8:20::/64 eui-64
R2(config-if)# no ipv6 nd suppress-ra
```

OSPFv3:

```
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 1.1.1.1
R1(config-rtr)# passive-interface GigabitEthernet0/0
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ipv6 ospf 1 area 0
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ipv6 ospf 1 area 0
```

Verification commands: `show ipv6 interface brief`, `show ipv6 interface G0/0`, `show ipv6 route`, `show ipv6 route ospf`, `show ipv6 ospf neighbor`, `show ipv6 ospf interface brief`, `show ipv6 routers`, `ping 2001:db8:20::1`, `traceroute 2001:db8:20::1`.

Concepts to be able to explain: every IPv6 interface has a link-local address (`fe80::/10`) even before you assign anything, and OSPFv3 forms neighbours over those; there is no broadcast, so ARP is replaced by neighbour solicitation and advertisement; a Router Advertisement carries the prefix and the default gateway, which is why SLAAC needs no DHCP server; and OSPFv3 still needs an IPv4-style 32-bit router ID even on an IPv6-only network.

## Steps

1. Build the IPv4 side first, exactly as in the earlier labs, and confirm PC-A can ping PC-B over IPv4.
2. Enable `ipv6 unicast-routing` on both routers. Do this before anything else IPv6, or the router will not forward IPv6 at all.
3. Address the WAN link on both routers. Ping the far end with `ping 2001:db8:12::2` from R1. Note the link-local address on each interface with `show ipv6 interface brief`.
4. Address R1's LAN manually with `::1/64`, and R2's LAN with EUI-64. On PC-A, look at its IPv6 address after a moment: it should have built one from the advertised prefix.
5. On PC-A, check the default gateway. It is the router's link-local address, not the global one. Confirm with `ipconfig /all` or the PC's IPv6 settings.
6. Configure OSPFv3 on both routers with router IDs, network interfaces in area 0, and the LAN interfaces passive. Check `show ipv6 ospf neighbor`: the neighbour address shown is a link-local address.
7. Confirm `show ipv6 route` on R1 shows the remote LAN as an `O` route.
8. Ping from PC-A to PC-B over IPv6. Then shut the IPv6 stack on one router's LAN interface (`no ipv6 address`) and confirm IPv4 still works while IPv6 stops, proving the two are independent.
9. Optional: add `ipv6 nd other-config-flag` and a stateless DHCPv6 pool so the hosts get a DNS server over DHCPv6 while still using SLAAC for addresses.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ipv6 interface brief` | Are the interfaces up with addresses? | Global and link-local addresses on every interface |
| `show ipv6 route` | Did the remote prefix arrive? | `O` route to 2001:db8:20::/64 via the WAN next-hop |
| `show ipv6 ospf neighbor` | Is the adjacency up? | Neighbour in `FULL/ -` state over a `fe80::` address |
| `show ipv6 routers` | Is the router advertising? | R1 listed as a default router on the LAN |
| `ipconfig` on PC-A | Did SLAAC work? | Global address in 2001:db8:10::/64, gateway is a `fe80::` address |
| `ping 2001:db8:20::1` | Does it route end to end? | 5/5 replies |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| No IPv6 address on the PC | `ipv6 unicast-routing` off, so no Router Advertisement is sent | `show ipv6 interface G0/0`; `show ipv6 routers` |
| Ping to a global address fails but link-local works | No route to the far prefix | `show ipv6 route` on both routers |
| OSPFv3 adjacency never forms | Interfaces not enabled with `ipv6 ospf 1 area 0`, or no IPv6 address on the link | `show ipv6 ospf interface brief` |
| Router ID is 0.0.0.0 | No `router-id` and no IPv4 address on a loopback | `show ipv6 ospf` |
| Host has an address but no default route | RA suppressed on the LAN interface | `show ipv6 interface G0/0`; check `ipv6 nd suppress-ra` |
| Duplicate address warning | Two devices with the same manual address | `show ipv6 interface`; check the plan |

## Files

| File | What it is |
|------|------------|
| `09-ipv6-ospfv3.pkt` | The finished Packet Tracer file: dual-stack routers, SLAAC on both LANs, OSPFv3 adjacency up. |
| `screenshot.png` | One screenshot showing `show ipv6 ospf neighbor` with the link-local neighbour, plus `show ipv6 route` with the remote prefix. |
| `configs/` | Device configs as plain text (`R1.txt`, `R2.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
