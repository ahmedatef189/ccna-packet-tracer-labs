# DHCP, NAT and ACLs

An office network with two internal subnets, a router doing DHCP and NAT overload, one server published to the outside, and access control lists deciding who can reach what.

Finished lab, built and verified in Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the verification screenshot are in this folder.

## What this lab covers

The inside of a small company: users in 192.168.10.0/24 get addresses from the edge router, servers in 192.168.20.0/24 get theirs from a DHCP server across the WAN using a relay, and everything going to the internet is translated to the edge router's public address. One internal web server is published with a static NAT so the outside world can reach it. A standard ACL limits who can manage the routers over telnet, and an extended ACL on the ISP side protects the published server.

This is the lab where NAT and ACLs get mixed up most often, so the brief keeps the directions explicit: NAT inside and outside interfaces, ACL direction relative to the interface, and the order of the rules.

## Learning goals

- Build DHCP pools on a router and give out address, gateway and DNS.
- Configure a DHCP relay with `ip helper-address` so a pool on another router serves a local subnet.
- Configure NAT overload with an access list, and a static NAT for one published server.
- Explain `ip nat inside` and `ip nat outside` and why a missing one makes translations fail silently.
- Write a standard ACL for VTY access and an extended ACL for traffic filtering, in the right order and applied in the right direction.
- Read `show ip nat translations` and `show access-lists` and see the hit counts move.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Edge router | Router **2911** | 1 | G0/0 to users, G0/1 to servers, G0/2 to the ISP. |
| ISP router | Router **2911** | 1 | Stands in for the internet; hosts a loopback as the "public web server" and runs a DHCP pool for the server subnet. |
| Access switches | Switch **2960-24TT** | 2 | One per internal subnet. |
| User hosts | PC-PT | 2 | DHCP clients. |
| Internal server | Server-PT | 1 | 192.168.20.10, published with static NAT. |

## Topology

```
PC-A --- SW1 --- G0/0  R1 (edge)  G0/2 ---- G0/0  R2 (ISP)
PC-B ---/                G0/1
                           |
                          SW2 --- SRV1
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 |
| SW1 Fa0/2, Fa0/3 | PC-A, PC-B | Straight-through | VLAN 1 |
| R1 G0/1 | SW2 Fa0/1 | Straight-through | 192.168.20.0/24 |
| SW2 Fa0/2 | SRV1 | Straight-through | VLAN 1 |
| R1 G0/2 | R2 G0/0 | Cross-over | 209.165.200.224/30 |
| R2 Lo0 | - | - | 203.0.113.10/32 (the "public" web server) |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 192.168.10.1/24 (DHCP server for this subnet) |
| R1 | G0/1 | 192.168.20.1/24 (DHCP relay to R2) |
| R1 | G0/2 | 209.165.200.225/30 |
| R2 | G0/0 | 209.165.200.226/30 |
| R2 | Lo0 | 203.0.113.10/32 |
| PC-A, PC-B | - | DHCP from R1, pool 192.168.10.0/24 |
| SRV1 | - | DHCP from R2 via relay, pool 192.168.20.0/24 |
| Static NAT | - | 192.168.20.10 published as 209.165.200.230 |

DNS for both pools is 203.0.113.10, which is R2's loopback. It is not a real DNS server, but the address is what the pool hands out and it is what you will see in `ipconfig /all`.

## Key commands and concepts to practise

DHCP on the edge router, and the relay toward the ISP router:

```
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
R1(config)# ip dhcp pool USERS
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 203.0.113.10
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip helper-address 209.165.200.226

R2(config)# ip dhcp pool SERVERS
R2(dhcp-config)# network 192.168.20.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.20.1
R2(dhcp-config)# dns-server 203.0.113.10
```

NAT:

```
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1(config)# access-list 1 permit 192.168.20.0 0.0.0.255
R1(config)# ip nat inside source list 1 interface GigabitEthernet0/2 overload
R1(config)# ip nat inside source static 192.168.20.10 209.165.200.230
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip nat inside
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip nat inside
R1(config)# interface GigabitEthernet0/2
R1(config-if)# ip nat outside
```

ACLs, one standard for management and one extended for traffic:

```
R1(config)# access-list 10 permit 192.168.10.0 0.0.0.255
R1(config)# line vty 0 4
R1(config-line)# access-class 10 in

R2(config)# access-list 110 permit tcp any host 203.0.113.10 eq 80
R2(config)# access-list 110 deny ip any host 203.0.113.10
R2(config)# access-list 110 permit ip any any
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip access-group 110 in
```

Verification commands: `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp server statistics`, `show ip nat translations`, `show ip nat statistics`, `show access-lists`, `show ip interface G0/2`, `show running-config | include nat`.

Concepts to be able to explain: why the NAT ACL uses a wildcard mask and permits the inside subnets only; why the static NAT entry shows up before any traffic flows while dynamic entries only appear after a packet; why an ACL placed inbound on R2 G0/0 sees translated source addresses, not the original private ones; and that the implicit deny at the end of every ACL is what makes a missing `permit` rule look like a broken link.

## Steps

1. Cable and address everything as in the table. Set static addresses on R1 and R2 first.
2. Add a static route on R1 for 203.0.113.10/32 via 209.165.200.226, and one on R2 for 192.168.10.0/24 and 192.168.20.0/24 via 209.165.200.225. Ping R1 to R2 Lo0 to prove the WAN works.
3. Configure the R1 DHCP pool for the users. Set PC-A and PC-B to DHCP and confirm they get addresses with `ipconfig /all`.
4. Configure the R2 pool for servers, then the relay on R1 G0/1. Set SRV1 to DHCP and confirm it gets an address from R2, not R1.
5. Configure NAT overload with access list 1 and the inside/outside interfaces. Ping from PC-A to 203.0.113.10 and watch `show ip nat translations` on R1.
6. Add the static NAT for SRV1. From R2, ping 209.165.200.230 and confirm it reaches 192.168.20.10. `show ip nat translations` must show the static entry with the inside local address.
7. Apply ACL 10 to the VTY lines on R1 and test: telnet from PC-A (allowed) and from SRV1 (blocked). Check `show access-lists` hit counts.
8. Apply ACL 110 on R2 G0/0. From PC-A, ping the public address (should fail, the ACL denies ICMP to that host) and from R2 try to reach port 80 on its own loopback (should pass).
9. Break it once: remove `ip nat outside` from R1 G0/2 and watch translations stop while pings to R1 itself still work. Put it back.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ip dhcp binding` | Who got an address? | PC-A and PC-B bound on R1; SRV1 bound on R2 |
| `ipconfig /all` on a PC | Did the client get the full set? | Address, mask, gateway 192.168.10.1, DNS 203.0.113.10 |
| `show ip nat translations` | Are translations happening? | Dynamic entry per inside host, plus the static line for SRV1 |
| `show ip nat statistics` | Is NAT counting hits on the right interfaces? | Inside and outside interfaces listed as configured |
| `show access-lists` | Are the ACLs matching traffic? | Hit counters rising on the intended lines |
| `ping 209.165.200.230` (from R2) | Is the server published? | Replies, with the source translated to the inside address |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Client gets 169.254.x.x | No DHCP reply: pool missing, interface not in the pool's subnet, or relay missing | `show ip dhcp binding`; `show run \| section dhcp` |
| Relay client gets nothing but local clients work | `ip helper-address` missing, or no route back to the pool's subnet | `show run interface G0/1`; `show ip route` on R2 |
| NAT translations never appear | `ip nat inside` / `ip nat outside` missing on an interface | `show ip nat statistics` |
| Ping to the internet fails but the router can ping it | NAT access list does not cover that subnet | `show access-lists`; compare with the inside addresses |
| Published server unreachable from outside | Static NAT missing, or no route to the public address | `show ip nat translations`; `show ip route` on R2 |
| Telnet from the wrong subnet still works | ACL applied to the wrong line, or `access-class` direction wrong | `show run \| section line vty`; `show access-lists` |
| Everything blocked after adding an ACL | Implicit deny, or a `deny` before the needed `permit` | `show access-lists` hit counts per line |

## Files

| File | What it is |
|------|------------|
| `05-dhcp-nat-acl.pkt` | The finished Packet Tracer file: both DHCP pools, the relay, NAT overload, static NAT and both ACLs working. |
| `lab-05-dhcp-nat-acl-verification.jpg` | `show ip dhcp binding`, `show ip dhcp pool`, `show ip nat translations`, `show ip nat statistics`, `show access-lists` and `show ip route` on R1 and R2, plus `ipconfig /all` on PC-A and SRV1, over the topology. Both clients bound, the static and dynamic NAT entries, the ACL hit counts and the default route toward the ISP. |
| `diagram.png` | The topology diagram used in this brief. |

The steps above are enough to rebuild the lab from scratch if you want the practice.

## Author

Eng/Ahmed Atef
