# WAN: PPP, GRE and Site-to-Site VPN

Two sites joined over a provider network: PPP with CHAP on the serial links, a GRE tunnel to carry a private subnet across, and an IPsec site-to-site VPN protecting the traffic between the two sites.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

The WAN side of a branch office. HQ and the branch each have a serial link to a provider router that stands in for the carrier cloud. You bring up the links with PPP, add CHAP so neither side accepts a link without the right credentials, then run a GRE tunnel between the two site routers so a private subnet can cross the provider network. On top of the tunnel, an IPsec profile protects the traffic.

The lab is honest about one thing: Packet Tracer's IPsec support is limited. GRE, PPP and CHAP work reliably; the `crypto` commands work on some builds and are rejected on others. If your build rejects them, the GRE tunnel part is the deliverable, and the IPsec configuration goes into your notes as the design you would apply on real hardware.

## Learning goals

- Explain the difference between HDLC and PPP on a serial link, and why PPP is the one with authentication options.
- Configure PPP with CHAP on both ends and prove that a wrong password stops the link from coming up.
- Build a GRE tunnel across a provider network and route a private subnet over it.
- Describe what IPsec gives you that GRE does not, and configure a basic site-to-site policy.
- Verify a tunnel with `show interfaces tunnel`, `show ip route` and a ping with a source address.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Site routers | Router **2911** | 2 | Each needs a **HWIC-2T** serial module added in the Physical tab before serial ports appear. |
| Provider router | Router **2911** | 1 | Also needs a HWIC-2T for two serial links. |
| Site switches | Switch **2960-24TT** | 2 | One per site. |
| End hosts | PC-PT | 2 | One per site LAN. |

## Topology

```
  PC-A --- SW1 --- R1 (HQ) --- S0/0/0 --- S0/0/0  R2 (provider)  S0/0/1 --- S0/0/0  R3 (branch) --- SW2 --- PC-B
                     |                                                            |
                192.168.10.0/24                                               192.168.30.0/24
                    \____________________ GRE tunnel 172.16.13.0/30 ___________/
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 |
| R1 S0/0/0 | R2 S0/0/0 | Serial DCE/DTE | 10.0.12.0/30 |
| R2 S0/0/1 | R3 S0/0/0 | Serial DCE/DTE | 10.0.23.0/30 |
| R3 G0/0 | SW2 Fa0/1 | Straight-through | 192.168.30.0/24 |
| SW1 Fa0/2 | PC-A | Straight-through | VLAN 1 |
| SW2 Fa0/2 | PC-B | Straight-through | VLAN 1 |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 192.168.10.1/24 |
| R1 | S0/0/0 | 10.0.12.1/30 |
| R1 | Tunnel0 | 172.16.13.1/30 |
| R2 | S0/0/0 | 10.0.12.2/30 |
| R2 | S0/0/1 | 10.0.23.1/30 |
| R3 | S0/0/0 | 10.0.23.2/30 |
| R3 | G0/0 | 192.168.30.1/24 |
| R3 | Tunnel0 | 172.16.13.2/30 |
| PC-A | - | 192.168.10.11/24, GW 192.168.10.1 |
| PC-B | - | 192.168.30.11/24, GW 192.168.30.1 |

The provider router only knows the two /30 links. It has no route to either site LAN, which is exactly why the sites need a tunnel rather than plain routing.

## Key commands and concepts to practise

PPP with CHAP on both site links:

```
R1(config)# username R3 password cisco123
R1(config)# interface Serial0/0/0
R1(config-if)# encapsulation ppp
R1(config-if)# ppp authentication chap
R1(config-if)# ip address 10.0.12.1 255.255.255.252

R3(config)# username R1 password cisco123
R3(config)# interface Serial0/0/0
R3(config-if)# encapsulation ppp
R3(config-if)# ppp authentication chap
R3(config-if)# ip address 10.0.23.2 255.255.255.252
```

GRE tunnel:

```
R1(config)# interface Tunnel0
R1(config-if)# ip address 172.16.13.1 255.255.255.252
R1(config-if)# tunnel source Serial0/0/0
R1(config-if)# tunnel destination 10.0.23.2
R1(config-if)# tunnel mode gre ip
R1(config)# ip route 192.168.30.0 255.255.255.0 172.16.13.2
```

IPsec site-to-site, on builds that accept it:

```
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encr aes
R1(config-isakmp)# hash sha
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 2
R1(config)# crypto isakmp key vpnkey address 10.0.23.2
R1(config)# crypto ipsec transform-set LAB esp-aes esp-sha-hmac
R1(config)# crypto map VPN 10 ipsec-isakmp
R1(config-crypto-map)# set peer 10.0.23.2
R1(config-crypto-map)# set transform-set LAB
R1(config-crypto-map)# match address 120
R1(config)# interface Serial0/0/0
R1(config-if)# crypto map VPN
R1(config)# access-list 120 permit gre host 10.0.12.1 host 10.0.23.2
```

Verification commands: `show interfaces Serial0/0/0`, `show interfaces Tunnel0`, `show ip route`, `show crypto isakmp sa`, `show crypto ipsec sa`, `show crypto map`, and a ping with a pinned source.

Concepts to be able to explain: HDLC is Cisco's default serial encapsulation and has no authentication; PPP adds LCP, authentication and multilink; CHAP never sends the password, it sends a hash of a challenge, so the username must match the other side's configured username; GRE is a tunnel, not encryption, so it carries traffic but protects nothing; IPsec adds confidentiality and integrity, and its interesting traffic is defined by an ACL that matches the GRE packets, not the site subnets, when GRE is the tunnel.

## Steps

1. Add the HWIC-2T modules, cable the serial links, and address everything. Bring up the two serial links with the default HDLC first and confirm they are up/up.
2. On R1 and R3 configure PPP with CHAP as above, using each other's hostname as the username. The links must stay up. Check `show interfaces Serial0/0/0` shows `Encapsulation PPP`.
3. Break CHAP on purpose: change the password on R3 only. The link must drop or stay down. Confirm with `show interfaces Serial0/0/0`. Put the password back.
4. Build the GRE tunnel on both routers with the addresses and source/destination above. `show interfaces Tunnel0` must be up/up.
5. Add the static routes over the tunnel: R1 for 192.168.30.0/24 via 172.16.13.2, R3 for 192.168.10.0/24 via 172.16.13.1.
6. Ping from PC-A to PC-B. Then ping from R1 to 192.168.30.11 with the source set to 192.168.10.1 to prove the tunnel path.
7. Confirm the provider router has no route to either LAN, and that the ping still works. That is the tunnel doing the work.
8. If your build accepts the `crypto` commands, apply the IPsec policy on both routers and check `show crypto isakmp sa` for a `QM_IDLE` state after a ping. If it rejects them, record that and keep the GRE result.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show interfaces Serial0/0/0` | Is the link up with PPP? | `Encapsulation PPP`, `LCP Open`, line protocol up |
| `show interfaces Tunnel0` | Is the tunnel up? | Tunnel source and destination correct, up/up |
| `show ip route` | Is the far LAN routed over the tunnel? | Static route via 172.16.13.2 |
| `show crypto isakmp sa` | Did phase 1 come up? | State `QM_IDLE` (only if IPsec is supported) |
| `show crypto ipsec sa` | Is traffic being encrypted? | Non-zero encapsulated and decapsulated counters |
| `ping 192.168.30.11 source 192.168.10.1` | Does it work end to end? | 5/5 replies |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Serial interface stays down/down | No clock rate on the DCE end, or the cable is the wrong type | `show controllers Serial0/0/0`; set `clock rate 64000` on the DCE side |
| PPP link flaps after enabling CHAP | Username mismatch or wrong password | `debug ppp authentication`; compare usernames on both ends |
| Tunnel up but pings fail | No route over the tunnel, or tunnel source/destination swapped | `show ip route`; `show interfaces Tunnel0` |
| Tunnel protocol down | Destination unreachable from the source address | Ping the tunnel destination from the router itself |
| IPsec SA never comes up | ACL does not match the traffic, or peer address wrong | `show crypto map`; `show crypto isakmp sa` |
| `crypto` commands rejected | This Packet Tracer build has no IPsec support | Try another router model, or document the config for real hardware |

## Files

| File | What it is |
|------|------------|
| `11-wan-ppp-vpn.pkt` | The finished Packet Tracer file: PPP with CHAP on both serial links, GRE tunnel up, both LANs reachable, IPsec where the build supports it. |
| `screenshot.png` | One screenshot showing `show interfaces Tunnel0` up/up and a successful ping from PC-A to PC-B across the tunnel. |
| `configs/` | Device configs as plain text (`R1.txt`, `R2.txt`, `R3.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
