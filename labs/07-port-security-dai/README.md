# Port Security, DHCP Snooping and DAI

One access switch, one trusted uplink, and three ways to stop a host from lying about who it is: pin the MAC address on the port, refuse DHCP offers that come from the wrong port, and drop ARP replies that do not match the snooping table.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

A single VLAN with two legitimate PCs, one attacker PC and one rogue DHCP server, all on the same access switch. You secure the host ports with port security, enable DHCP snooping with the uplink as the only trusted port, and turn on Dynamic ARP Inspection so the attacker cannot poison the gateway's ARP entry.

The lab is built around breaking things on purpose: you change a MAC address, plug in a second device, and start a rogue DHCP server, and each time you prove which feature caught it and how to recover the port.

**A note on Packet Tracer support:** port security works on the 2960 and 3560 in Packet Tracer. DHCP snooping works on the 3560 and on recent 2960 builds. `ip arp inspection` and `ip verify source` are accepted by some Packet Tracer builds and rejected by others. Check with `ip arp inspection ?` after entering global config; if the command is not there, complete the port security and snooping parts, and write the DAI commands you would apply on real hardware into your own notes and into the lab README when you upload it.

## Learning goals

- Configure port security with sticky MAC learning and all three violation modes, and explain the difference between `protect`, `restrict` and `shutdown`.
- Recover an err-disabled port, and set errdisable recovery so a violation clears itself.
- Enable DHCP snooping, trust only the uplink, and read the snooping binding table.
- Show what a rogue DHCP server does to clients and how snooping stops it.
- Enable DAI so a forged ARP reply is dropped, and explain why DAI needs the snooping table first.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Access switch | Switch **3560-24PS** | 1 | The 3560 accepts more of the Layer 2 security features in Packet Tracer than the 2960. A 2960-24TT works for the port security part. |
| DHCP server | Router **2911** | 1 | Legitimate DHCP server on the trusted side of the uplink. |
| Legitimate hosts | PC-PT | 2 | Normal users. |
| Attacker host | PC-PT | 1 | Used for the MAC spoof and the ARP poison. |
| Rogue server | Server-PT | 1 | Runs a DHCP pool that must never reach the users. |

## Topology

```
  R1 (DHCP) --- Fa0/24 --- SW1 --- Fa0/1 --- PC-A
                              --- Fa0/2 --- PC-B
                              --- Fa0/3 --- ATK (attacker)
                              --- Fa0/4 --- ROGUE (server)
```

| From | To | Cable | Port role |
|------|----|-------|-----------|
| R1 G0/0 | SW1 Fa0/24 | Straight-through | Uplink, trusted |
| SW1 Fa0/1 | PC-A | Straight-through | Access, port security |
| SW1 Fa0/2 | PC-B | Straight-through | Access, port security |
| SW1 Fa0/3 | ATK | Straight-through | Access, port security |
| SW1 Fa0/4 | ROGUE | Straight-through | Access, port security |

## Addressing plan

| Device | Address | Notes |
|--------|---------|-------|
| R1 G0/0 | 192.168.10.1/24 | Gateway and DHCP server |
| PC-A, PC-B | DHCP from R1 | 192.168.10.0/24, gateway .1 |
| ATK | 192.168.10.66/24 | Static, so it can act without DHCP |
| ROGUE | 192.168.10.67/24 | Static, with its own DHCP pool 192.168.10.0/24 gateway .67 |
| VLAN | 10 | All ports in VLAN 10 |

## Key commands and concepts to practise

Port security on the host ports:

```
SW1(config)# interface range Fa0/1-4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security mac-address sticky
SW1(config-if-range)# switchport port-security violation restrict
```

Errdisable recovery:

```
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 300
```

DHCP snooping and DAI:

```
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
SW1(config)# interface Fa0/24
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# ip arp inspection trust
SW1(config)# ip arp inspection vlan 10
SW1(config)# interface range Fa0/1-4
SW1(config-if-range)# ip verify source
```

Verification commands: `show port-security`, `show port-security interface Fa0/1`, `show port-security address`, `show ip dhcp snooping`, `show ip dhcp snooping binding`, `show ip arp inspection`, `show ip arp inspection statistics`, `show interfaces status`, `show errdisable recovery`.

Concepts to be able to explain: a sticky MAC is learned once and written to the running config, so it survives a reload only if you save; `protect` drops silently, `restrict` drops and counts, `shutdown` err-disables the port; snooping trusts the port that faces the real DHCP server and untrusts everything a client can plug into; DAI compares ARP packets against the snooping binding table, which is why snooping has to be on first.

## Steps

1. Build VLAN 10 on SW1, put Fa0/1-24 in it, and configure R1 as the DHCP server for 192.168.10.0/24. Confirm PC-A and PC-B get addresses.
2. Set ATK and ROGUE to static addresses. From ATK, ping the gateway to prove the segment is open before you secure it.
3. Apply port security to Fa0/1-4 with maximum 1 and sticky learning. Run `show port-security address` and confirm each port learned exactly one MAC.
4. Test the violation: on ATK, change the MAC address of its adapter (Config tab, or `ipconfig` if the PC allows it) and then send a ping. The port must go to `Secure-shutdown` or start counting violations, depending on the mode. Record which one you saw.
5. Recover the port: `shutdown` then `no shutdown`, or let errdisable recovery do it. Confirm with `show interfaces status`.
6. Enable DHCP snooping for VLAN 10, trust Fa0/24, then check `show ip dhcp snooping binding`. PC-A and PC-B must be in the table with their MAC, IP, VLAN and port.
7. Start the rogue DHCP server on ROGUE with a pool whose gateway is 192.168.10.67. Release and renew PC-A. It must keep getting an address from R1, and `show ip dhcp snooping statistics` should show the offer dropped on an untrusted port.
8. Enable DAI on VLAN 10 and trust Fa0/24. From ATK, try to poison PC-A's ARP entry for the gateway (a static ARP entry on ATK pointing the gateway IP at ATK's MAC, then traffic from PC-A). Confirm the forged reply does not take effect.
9. Write down which of the three features your Packet Tracer build actually enforced. That list goes in the lab's own notes.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show port-security` | Is port security on, and on which ports? | Four ports secured, max 1 each |
| `show port-security interface Fa0/1` | Has it learned a MAC? | Sticky MAC present, violation count as expected |
| `show ip dhcp snooping` | Is snooping on for VLAN 10? | `DHCP snooping is enabled`, VLAN 10 listed, one trusted port |
| `show ip dhcp snooping binding` | Which clients are trusted? | PC-A and PC-B with correct MAC, IP and port |
| `show ip arp inspection` | Is DAI on? | VLAN 10 listed as enabled |
| `show interfaces status` | Any port err-disabled? | Only the port you deliberately violated |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Port security refuses to apply | Port is not in access mode, or is a trunk | `show interfaces Fa0/1 switchport` |
| Clients lose DHCP after enabling snooping | Uplink is not trusted | `show ip dhcp snooping`; check the trust flag |
| Everyone loses connectivity after DAI | Uplink not trusted for ARP inspection | `show ip arp inspection interfaces` |
| Sticky MAC disappears after reload | Running config not saved | `write memory`, then check `show port-security address` |
| `ip arp inspection` rejected | This Packet Tracer build or switch model does not support it | Try the 3560, or record the command set for real hardware |
| Port stuck err-disabled | Violation mode `shutdown`, and recovery not enabled | `show interfaces status`; `show errdisable recovery` |

## Files

| File | What it is |
|------|------------|
| `07-port-security-dai.pkt` | The finished Packet Tracer file: port security on all host ports, snooping with a trusted uplink, and DAI where the build supports it. |
| `screenshot.png` | One screenshot showing `show port-security address` with one MAC per port, plus `show ip dhcp snooping binding` with the two legitimate clients. |
| `configs/` | Device configs as plain text (`SW1.txt`, `R1.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
