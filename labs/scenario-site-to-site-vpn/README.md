# Scenario: Site-to-Site VPN

Two offices that need to reach each other's file servers over the internet without exposing anything: a GRE tunnel first, then IPsec on top of it, then the part that matters in production, which is proving the tunnel is actually carrying protected traffic and knowing what breaks it.

Scenario brief, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## The customer

An accountancy firm has two offices: the main office in the city and a records office across town. The records office holds scanned documents and the main office needs them daily. There is no private circuit, only broadband at each end. The partner's brief:

> The records office is on a normal internet line. I need my staff to open files there as if they were here, and I do not want the documents crossing the internet in the clear. If the link drops I need to know before a client calls me about it.

The customer is a stand-in for a scenario, not a real engagement. The design, the configuration and the tests are real work.

## What this lab covers

The tunnel is the easy part. A GRE tunnel between two routers is six lines and it comes up. What this scenario drills is everything after that: putting IPsec over the GRE so the traffic is encrypted, routing both LANs through it while leaving internet traffic on the local default route, and then the operational half, which is the section most lab write-ups skip.

That section is the one worth reading twice. A GRE tunnel with no keepalives stays `up/up` when the far end disappears, because GRE has no idea whether anything is listening at the other end. `show interface tunnel0` will happily tell you the tunnel is fine while every packet disappears into it. So the proof that a tunnel is up is not the interface state, it is a ping through it and a rising encrypted-packet counter. This brief makes you read both.

Packet Tracer's IPsec support is limited, the same way it is in the WAN lab earlier in this repo. GRE, routing and keepalives work reliably; the `crypto` commands work on some builds and are rejected on others. If your build rejects them, the GRE half is still a complete deliverable and the IPsec configuration goes into your notes as the design you would apply on real hardware. Say which of the two you built rather than implying both.

## Learning goals

- Build a GRE tunnel across a provider network and route a private subnet over it.
- Explain why GRE alone is encapsulation and not protection, and what IPsec adds.
- Configure IPsec over the GRE with a crypto map, matching the GRE protocol rather than the inner subnets.
- Prove the tunnel is carrying encrypted traffic with `show crypto ipsec sa` counters, not with `show interface`.
- Use keepalives so a dead far end shows up as a down tunnel instead of silent packet loss.
- Know the six or seven things that break a site-to-site VPN, and the one command that proves each of them.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Site A router | Router **2911** | 1 | LAN port to site A, WAN port to the provider. |
| Site B router | Router **2911** | 1 | Same shape at the other end. |
| Provider router | Router **2911** | 1 | Two WAN links and a loopback standing in for the internet. |
| Site switches | Switch **2960-24TT** | 2 | One per site. |
| Site A host | PC-PT | 1 | The user who opens the files. |
| Site B server | Server-PT | 1 | The records file server. |
| Site B host | PC-PT | 1 | A second host, to prove the whole subnet routes and not just one address. |

No serial modules are needed here: both WAN links are Ethernet, which is what a broadband handoff actually looks like. The earlier WAN lab uses serial links, so between the two you cover both.

## Topology

```
   Site A                                            Site B
   PC-A --- SW-A --- R-A --- G0/1 ----------------  R-B --- SW-B --- SRV1
                     G0/0    198.51.100.0/30    G0/1     G0/0   \-- PC-B
                       |          |                  |
                  192.168.10.0/24 |                  | 192.168.20.0/24
                                  |                  |
                            G0/0  +----------------+ G0/1
                                  |    R-ISP       |
                                  |  Lo0 203.0.113.99/32  (the internet)
                                  +----------------+

            GRE tunnel 172.16.1.0/30 between R-A Tunnel0 and R-B Tunnel0
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R-A G0/0 | SW-A Fa0/1 | Straight-through | 192.168.10.0/24 |
| SW-A Fa0/2 | PC-A | Straight-through | VLAN 1 |
| R-A G0/1 | R-ISP G0/0 | Cross-over | 198.51.100.0/30 |
| R-ISP G0/1 | R-B G0/1 | Cross-over | 198.51.100.4/30 |
| R-B G0/0 | SW-B Fa0/1 | Straight-through | 192.168.20.0/24 |
| SW-B Fa0/2 | SRV1 | Straight-through | VLAN 1 |
| SW-B Fa0/3 | PC-B | Straight-through | VLAN 1 |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R-A | G0/0 | 192.168.10.1/24 |
| R-A | G0/1 (public) | 198.51.100.2/30 |
| R-A | Tunnel0 | 172.16.1.1/30 |
| R-ISP | G0/0 | 198.51.100.1/30 |
| R-ISP | G0/1 | 198.51.100.5/30 |
| R-ISP | Lo0 (the internet) | 203.0.113.99/32 |
| R-B | G0/1 (public) | 198.51.100.6/30 |
| R-B | G0/0 | 192.168.20.1/24 |
| R-B | Tunnel0 | 172.16.1.2/30 |
| PC-A | - | 192.168.10.11/24, GW 192.168.10.1 |
| SRV1 | - | 192.168.20.50/24, GW 192.168.20.1 |
| PC-B | - | 192.168.20.51/24, GW 192.168.20.1 |

The provider router knows only its two /30 links. It has no route to either site LAN, which is exactly why the sites need a tunnel instead of plain routing. Keep it that way: adding a route on R-ISP would let you cheat and would teach nothing.

## Key commands and concepts to practise

The tunnel, with keepalives on:

```
R-A(config)# interface Tunnel0
R-A(config-if)# ip address 172.16.1.1 255.255.255.252
R-A(config-if)# tunnel source GigabitEthernet0/1
R-A(config-if)# tunnel destination 198.51.100.6
R-A(config-if)# keepalive 10 3
```

R-B is the mirror: 172.16.1.2 and destination 198.51.100.2. The keepalive sends a probe every 10 seconds and gives up after 3 misses. Leave it out and the tunnel stays up while the far end is gone, which is the failure this scenario is built around.

Routing, with the tunnel route more specific than the default:

```
R-A(config)# ip route 192.168.20.0 255.255.255.0 Tunnel0
R-A(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.1

R-B(config)# ip route 192.168.10.0 255.255.255.0 Tunnel0
R-B(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.5
```

The /24 route wins over the default, so site-to-site traffic enters the tunnel and everything else goes to the internet. Check `show ip route 192.168.20.50` and read which route matches.

IPsec over the GRE, site A side:

```
R-A(config)# crypto isakmp policy 10
R-A(config-isakmp)# encr aes
R-A(config-isakmp)# hash sha
R-A(config-isakmp)# authentication pre-share
R-A(config-isakmp)# group 2
R-A(config-isakmp)# lifetime 86400

R-A(config)# crypto isakmp key CiscoLab2026 address 198.51.100.6
R-A(config)# crypto ipsec transform-set TS esp-aes esp-sha-hmac
R-A(cfg-crypto-trans)# mode tunnel

R-A(config)# access-list 100 permit gre host 198.51.100.2 host 198.51.100.6
R-A(config)# crypto map S2S 10 ipsec-isakmp
R-A(config-crypto-map)# set peer 198.51.100.6
R-A(config-crypto-map)# set transform-set TS
R-A(config-crypto-map)# match address 100

R-A(config)# interface GigabitEthernet0/1
R-A(config-if)# crypto map S2S
```

Two things to notice. The crypto ACL matches GRE, not the two LAN subnets, because the LAN traffic is already inside the GRE packet and protecting the GRE packet protects everything in it. And the key is a placeholder for a lab: on real gear it is a long random string, it lives in a vault rather than in a text file, and it is never committed. The `configs/` folder for this lab uses the same placeholder for that reason.

Packet Tracer accepts `group 2` and `esp-sha-hmac`; newer IOS uses group 14 or 19 with SHA-256, which is what you would configure on real hardware. Write the difference in your notes rather than pretending the lab version is current best practice.

Verification commands: `show interface tunnel0`, `show ip route`, `show crypto isakmp sa`, `show crypto ipsec sa`, `show crypto map`, `show access-lists 100`, and pings with the source address pinned.

Concepts to be able to explain: why a GRE tunnel is encapsulation and not encryption; why the crypto ACL matches protocol 47 between the two public addresses; why the tunnel interface address is a /30 and has nothing to do with either LAN; and why `show interface tunnel0` is not proof that the tunnel carries traffic.

## Build steps

### 1. Cable, address and prove the underlay

Build the three routers and two switches, address both WAN links and the provider loopback, and ping R-A to R-B's public address. The underlay has to work before the tunnel means anything, and when the tunnel fails later this is the first thing to re-check.

### 2. LANs and default routes

Address both LANs and add the default routes to the provider. Confirm PC-A can reach 203.0.113.99 and cannot reach 192.168.20.50 yet. That failure is the starting point the scenario is about.

### 3. GRE tunnel

Build Tunnel0 on both routers with source, destination and `keepalive 10 3`. `show interface tunnel0` must be up/up, and `ping 172.16.1.2` from R-A must work. Nothing is encrypted at this point, which is the next lesson.

### 4. Routing over the tunnel

Add the /24 route to the far LAN on each side. PC-A to SRV1 must now work end to end, and `traceroute` from PC-A must show the tunnel hop. Look at the ping on the WAN link in Simulation mode and note that the inner packet is visible in the clear.

### 5. IPsec over the GRE

Build the IKE policy, the pre-shared key, the transform set, the crypto ACL matching GRE, the crypto map and the map on the WAN interface, on both routers with mirrored addresses and the same key. `show crypto isakmp sa` must show a QM_IDLE state, and `show crypto ipsec sa` must show packets encapsulated and decapsulated.

### 6. Prove it is encrypted

Clear the counters with `clear crypto ipsec sa`, send a ping from PC-A to SRV1, and read `show crypto ipsec sa` again: `pkts encaps` and `pkts decaps` must have risen by the number of pings. Then use Simulation mode, send a ping, and open the packet at the WAN link: the outbound PDU details show ESP, not GRE carrying a readable ICMP.

### 7. Break it five ways

Work through the "what breaks the tunnel" table below, one item at a time, breaking and restoring each. Write down the symptom you saw and the command that proved it. That table, filled in with your own observations, is the most useful page in this folder.

## What breaks the tunnel

| What you did | What you see | What proves it |
|--------------|--------------|----------------|
| Far end router shut down, keepalives on | Tunnel0 goes down within about 30 seconds, and the route through it is withdrawn | `show interface tunnel0` shows `line protocol down`; `show ip route` loses the tunnel route |
| Far end router shut down, keepalives off | Tunnel0 stays up/up and every packet vanishes | Pings fail while `show interface tunnel0` looks healthy. This is why the interface state is not proof |
| Wrong pre-shared key on one side | No phase 1, so no phase 2, so nothing crosses | `show crypto isakmp sa` shows no QM_IDLE entry; `debug crypto isakmp` shows the failure |
| Mismatched transform set or IKE policy | Phase 1 may come up and phase 2 never does | `show crypto ipsec sa` has no SAs; `pkts encaps` stays at zero |
| Crypto ACL does not match the GRE traffic | Tunnel works and carries cleartext; no SAs exist at all | `show crypto ipsec sa` empty while pings still succeed, which is the dangerous case |
| Crypto map missing from the WAN interface | Same as above: traffic flows, nothing is protected | `show crypto map` lists the map; `show run interface G0/1` shows whether it is applied |
| No route to the far LAN, or the default route wins | Tunnel is up and SAs exist, but nothing is encrypted | `show ip route 192.168.20.50`; `pkts encaps` stays at zero while pings fail |
| Tunnel source or destination wrong | Tunnel flaps or never comes up | `show interface tunnel0`; `show run interface Tunnel0` |
| Both sites using the same subnet | Routing breaks in a way that looks like the tunnel | `show ip route` on both; overlapping subnets are a design fault, not a config fault |
| MTU too large for the path | Small pings work, large ones fail or hang | `ping 192.168.20.50 size 1500 df-bit` from R-A fails while `size 100` succeeds |

The row that matters most is the third from the bottom: a tunnel that carries unprotected traffic looks exactly like a working tunnel from a user's chair. Only the SA counters tell you the difference.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show interface tunnel0` | Is the tunnel up? | up/up, source and destination as configured |
| `ping 192.168.20.50 source 192.168.10.11` (from R-A) | Does the far LAN answer through the tunnel? | 5/5 replies |
| `show ip route 192.168.20.50` | Which route carries this traffic? | Via Tunnel0, not via the default route |
| `show crypto isakmp sa` | Did phase 1 come up? | One entry in QM_IDLE |
| `show crypto ipsec sa` | Is traffic actually being protected? | `pkts encaps` and `pkts decaps` rising, non-zero `#send errors` only if something is wrong |
| `show crypto map` | Is the map applied and matching the right traffic? | Interface G0/1, peer, transform set and ACL 100 all listed |
| `show access-lists 100` | Is the crypto ACL matching? | Hit counter rising as pings run |
| Simulation mode, packet at the WAN link | Is the payload encrypted? | ESP header visible, inner ICMP not readable |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Tunnel is up but pings to the far LAN fail | No route to the far LAN, or a wrong tunnel destination | `show ip route`; `show run interface Tunnel0` |
| Tunnel flaps every 30 seconds | Keepalive is running but the far end never answers, usually because the underlay route is missing | `show ip route 198.51.100.6`; `show interface tunnel0` |
| Phase 1 never completes | Pre-shared key, peer address or IKE policy mismatch | `show crypto isakmp sa`; `debug crypto isakmp` |
| Phase 1 up, no SAs | Transform set or crypto ACL mismatch | `show crypto ipsec sa`; `show crypto map` |
| Pings work but nothing is encrypted | Crypto map not on the interface, or the ACL matches the wrong traffic | `show run interface G0/1`; `show crypto ipsec sa` |
| Large pings fail, small ones work | MTU and fragmentation over the tunnel | `ping size 1500 df-bit`; lower the tunnel MTU |
| Tunnel comes up but the internet stops working at that site | The tunnel route is catching all traffic, or the default route points into the tunnel | `show ip route`; check the prefix lengths |
| Everything works, then stops after a while | Phase 2 lifetime expired with no traffic to renegotiate, or a changed key on one side only | `show crypto ipsec sa` lifetimes; re-check both configs |

## Files

| File | What it is |
|------|------------|
| `scenario-site-to-site-vpn.pkt` | The finished Packet Tracer file: GRE tunnel with keepalives, routing between both LANs, IPsec over the GRE with SAs up and counters rising. |
| `screenshot.png` | One screenshot of `show crypto ipsec sa` with non-zero encaps and decaps counters, beside a successful ping from PC-A to SRV1. |
| `configs/` | Device configs as plain text (`R-A.txt`, `R-B.txt`, `R-ISP.txt`), with the pre-shared key left as the placeholder it is in this brief. |
| `break-it-log.md` | Your filled-in copy of the "what breaks the tunnel" table: what you did, what you saw, what proved it. |

The `.pkt` and the screenshot are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
