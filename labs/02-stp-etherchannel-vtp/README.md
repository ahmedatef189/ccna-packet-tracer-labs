# STP, EtherChannel and VTP

Three switches in a triangle, a deliberate loop, and the two ways Cisco gear deals with it: Spanning Tree picks which link stays blocked, and EtherChannel turns parallel links into one logical link instead of blocking them. VTP distributes VLAN information between switches in server, client and transparent modes.

Finished lab, built and verified in Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the verification screenshots are in this folder.

## What this lab covers

A redundant switch triangle with VLANs 10 and 20. STP elects a root bridge, and one of the three links goes to blocking. Then two of the links between SW1 and SW2 are bundled into a LACP EtherChannel, which changes both the STP topology and the available bandwidth.

The point of the lab is that you can predict which port blocks and why, then change it deliberately with priority, and that you can read `show spanning-tree` and `show etherchannel summary` without guessing.

## Learning goals

- Explain root bridge election and force a specific switch to be root.
- Read port roles and states (`Root`, `Designated`, `Alt`/`Altn`, `BLK`) and say which physical link is forwarding traffic.
- Make an access port come up instantly with PortFast, and protect it with BPDU Guard.
- Bundle two links into a LACP EtherChannel and confirm it is a single port-channel, not two links.
- Show that an EtherChannel is one STP link: STP does not block half a bundle.
- Put the three switches in VTP server, client and transparent mode, and explain the configuration revision number before it explains itself to you.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Access switches | Switch **2960-24TT** | 3 | 24 FastEthernet ports; 802.1Q and LACP/PAgP both work. |
| End hosts | PC-PT | 3 | Two in VLAN 10, one in VLAN 20. |

## Topology

```
        SW1
       /   \
  bundle     \
 (Fa0/23,24)  Fa0/21
     /         \
   SW2 ------- SW3
        Fa0/22
```

| From | To | Cable | Notes |
|------|----|-------|-------|
| SW1 Fa0/23 | SW2 Fa0/23 | Cross-over | EtherChannel member 1 |
| SW1 Fa0/24 | SW2 Fa0/24 | Cross-over | EtherChannel member 2 |
| SW1 Fa0/21 | SW3 Fa0/21 | Cross-over | STP redundancy link |
| SW2 Fa0/22 | SW3 Fa0/22 | Cross-over | STP redundancy link |
| SW1 Fa0/1 | PC-A | Straight-through | VLAN 10 |
| SW3 Fa0/1 | PC-B | Straight-through | VLAN 10 |
| SW2 Fa0/1 | PC-C | Straight-through | VLAN 20 |

All inter-switch links are trunks carrying VLANs 10 and 20.

## Addressing plan

| Device | Address | VLAN | Gateway |
|--------|---------|------|---------|
| PC-A | 192.168.10.11/24 | 10 | 192.168.10.1 |
| PC-B | 192.168.10.12/24 | 10 | 192.168.10.1 |
| PC-C | 192.168.20.11/24 | 20 | 192.168.20.1 |
| SW1 SVI | 192.168.99.11/24 | 99 | 192.168.99.1 |
| SW2 SVI | 192.168.99.12/24 | 99 | 192.168.99.1 |
| SW3 SVI | 192.168.99.13/24 | 99 | 192.168.99.1 |

There is no router in this lab. The VLAN 99 addresses exist so you can telnet between switches and watch STP reconverge from the far end. Routing between VLAN 10 and 20 is not the goal here, so a ping between PC-A and PC-C is expected to fail.

## Key commands and concepts to practise

VLANs and trunks on all three switches:

```
SW1(config)# vlan 10
SW1(config)# vlan 20
SW1(config)# vlan 99
SW1(config)# interface range Fa0/21-24
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# switchport trunk allowed vlan 10,20,99
```

STP control:

```
SW1(config)# spanning-tree vlan 10,20,99 root primary
SW2(config)# spanning-tree vlan 10,20,99 root secondary
SW3(config)# spanning-tree vlan 10,20,99 priority 4096
SW1(config)# interface Fa0/1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
```

EtherChannel with LACP:

```
SW1(config)# interface range Fa0/23-24
SW1(config-if-range)# channel-group 1 mode active
SW2(config)# interface range Fa0/23-24
SW2(config-if-range)# channel-group 1 mode active
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
```

Verification commands: `show spanning-tree`, `show spanning-tree vlan 10`, `show spanning-tree root`, `show spanning-tree interface Fa0/21`, `show etherchannel summary`, `show etherchannel 1 port-channel`, `show interfaces port-channel 1`, `show interfaces trunk`.

Concepts to be able to explain: default priority 32768 plus VLAN ID decides the bridge ID, lowest bridge ID wins, and the switch with the lowest path cost to the root becomes designated on a segment. Also: why an EtherChannel that is half-configured (one side bundled, one side not) is dangerous, and why PortFast on a port facing another switch is a loop waiting to happen, which is exactly what BPDU Guard is for.

## Steps

1. Cable the triangle and the hosts. Build VLANs 10, 20 and 99 on all three switches.
2. Make Fa0/21-24 trunks on every switch with the same allowed VLAN list. Do not build the EtherChannel yet.
3. Let STP settle, then run `show spanning-tree vlan 10` on all three. Note which switch is root and which port is blocking. Write the answer down before you change anything.
4. Force SW1 to be root for VLAN 10 and 20 with `root primary`. Confirm the blocked port moved.
5. Shut down Fa0/23-24 on SW1 and SW2 for a moment, then build the EtherChannel: `channel-group 1 mode active` on both ends, then make port-channel 1 a trunk. Check `show etherchannel summary` shows `Po1(SU)` with both members flagged `P`.
6. Bring the two bundle members back and confirm STP now treats Po1 as one link, with no member port blocked.
7. On SW1 Fa0/1, add PortFast. Then plug a switch into that port and confirm BPDU Guard err-disables the port. Recover with `shutdown` / `no shutdown`.
8. Deliberately misconfigure the bundle: set SW2 to `channel-group 1 mode on` while SW1 stays `active`. Watch the bundle fail to form and STP block, then fix it back to `active` on both sides.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show spanning-tree vlan 10` | Who is root, what is each port doing? | SW1 as `This bridge is the root`, one `Altn BLK` port on SW3 |
| `show spanning-tree root` | Is the root where you intended? | SW1 lowest bridge ID for VLANs 10 and 20 |
| `show etherchannel summary` | Is the bundle up as one logical link? | `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)` |
| `show etherchannel 1 port-channel` | Are both members in sync? | Both members listed, flags `P` and `U` |
| `show interfaces port-channel 1` | Is the logical interface forwarding? | `up/up`, trunking |
| `show interfaces status` | Any port err-disabled? | `err-disabled` only on the port you deliberately broke |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| EtherChannel will not form | Mode mismatch (`on` with `active`), or different allowed VLAN lists per member | `show etherchannel summary` shows `SD` or members `I`; `show interfaces Fa0/23 switchport` |
| Loop and broadcast storm after cabling | STP disabled, or the two bundle links were never bundled | `show spanning-tree`; check no `no spanning-tree vlan` command is left |
| Port err-disabled after adding a switch | BPDU Guard did its job | `show interfaces status`; `show logging` |
| Root bridge is not the switch you expected | Priority was never set, so MAC address broke the tie | `show spanning-tree root` on all three |
| Bundle up but no traffic passes | Port-channel is not a trunk, or members are access ports | `show interfaces port-channel 1 switchport` |
| Reconvergence takes 30+ seconds every time | PortFast missing on host ports | `show spanning-tree interface Fa0/1` |

## VTP: sharing the VLAN database

VTP lets one switch own the VLAN database and the other switches copy it over the trunk. It is not on the CCNA 200-301 exam (VTP v1 and v2 were dropped with the older blueprint), but every Catalyst switch ships with it enabled in server mode, and it is a common reason a VLAN exists on one switch and not the next. Ten minutes on this topology is worth it.

A switch accepts an advertisement only when the domain name and password match and the revision number in the advertisement is higher than its own, and when it does, it replaces the **whole** VLAN database, not just the VLAN that changed. That is the fact to carry away.

| Mode | Create VLANs | Sends advertisements | Learns from them | Used for |
|------|--------------|----------------------|------------------|----------|
| Server | Yes | Yes | Yes | The default mode; the one place VLANs are authored. |
| Client | No | Yes, forwards what it learns | Yes | Access switches that should not hold their own VLAN list. |
| Transparent | Yes, locally only | No, forwards in v2 | No | A switch you do not want VTP to touch. |

```
SW1(config)# vtp mode server
SW1(config)# vtp domain CCNA-LAB02
SW1(config)# vtp password labs02
SW2(config)# vtp mode client
SW2(config)# vtp domain CCNA-LAB02
SW2(config)# vtp password labs02
SW3(config)# vtp mode transparent
SW3(config)# vtp domain CCNA-LAB02
SW3(config)# vtp password labs02
```

### Steps

1. Before you change anything, run `show vtp status` on all three switches and write down the mode, the domain and the configuration revision. The domain is null and the mode is server on all three, which is why the VLANs from the earlier steps stayed on the switch you built them on.
2. On SW1 set `vtp mode server`, domain `CCNA-LAB02` and password `labs02`. Do the same on SW2 with `vtp mode client` and on SW3 with `vtp mode transparent`. Set the domain by hand on the client too: a client with a null domain adopts the first domain it hears.
3. Create a VLAN on SW1 that nothing uses, `vlan 40` named `VTP-TEST`, and save. Within a few seconds `show vlan brief` on SW2 lists VLAN 40 with no ports, and `show vlan brief` on SW3 does not list it at all.
4. Compare `show vtp status` on SW1 and SW2: the same `Configuration Revision` and the same `Number of existing VLANs`. That is the copy that just happened.
5. VLAN 40 carries no traffic yet because it is not in `switchport trunk allowed vlan 10,20,99`. Add it on the trunks with `switchport trunk allowed vlan add 40` if you want to see the difference between the database and the data plane, then delete VLAN 40 on SW1 and watch it disappear from SW2.
6. Reset the revision before a switch joins the domain: move it to a throwaway domain and back (`vtp domain RESET`, then `vtp domain CCNA-LAB02`), or on hardware erase `vlan.dat` and reload. A switch with a higher revision than the domain erases the VLAN database of every switch it reaches.

### Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show vtp status` on all three | Which mode, which domain, whose database is newer? | Server, Client, Transparent, all on `CCNA-LAB02` |
| `show vtp status` on SW1 and SW2 | Did the client copy the server's database? | Same `Configuration Revision` and the same VLAN count |
| `show vlan brief` on SW1 and SW2 | Is the VLAN really there? | VLAN 40 VTP-TEST listed on both, with no ports |
| `show vlan brief` on SW3 | Did transparent mode do what you asked? | No VLAN 40; VLANs 10, 20 and 99 untouched |
| `show vtp password` | Is the password what you think it is? | The same string on all three switches |

### Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| A VLAN created on SW1 never appears on SW2 | Domain names differ, or SW2 is in transparent mode | `show vtp status` on both, compare domain and mode |
| The VLAN appears but nothing in it crosses the triangle | The VLAN is not in the trunk's allowed list | `show interfaces trunk`, second block, VLAN missing |
| VLANs vanish from several switches at once | A switch with a higher revision joined the domain | `show vtp status` on each switch; the newest revision wins |
| A client refuses `vlan 40` | Clients cannot create VLANs; that is the mode working | `show vtp status` shows `VTP Operating Mode: Client` |
| Nothing propagates at all | The inter-switch link is not a trunk, so no advertisements cross | `show interfaces trunk` on both ends |

## Files

| File | What it is |
|------|------------|
| `02-stp-etherchannel-vtp.pkt` | The finished Packet Tracer file: three switches, working LACP bundle, SW1 as root, PortFast and BPDU Guard on host ports, VTP server/client/transparent in domain `CCNA-LAB02`. |
| `lab-02-vtp-verification.jpg` | `show vtp status` on all three switches: SW1 server, SW2 client, SW3 transparent, domain `CCNA-LAB02`, configuration revision 3. |
| `lab-02-etherchannel-verification.jpg` | `show etherchannel port-channel` on SW1 and SW2: `Po1` up with LACP, `Fa0/23` and `Fa0/24` both Active. |
| `lab-02-stp-verification.jpg` | `show spanning-tree vlan 10` on all three switches: SW1 `This bridge is the root` at priority 24576, SW2 `Po1` Root FWD and `Fa0/22` Desg FWD, SW3 `Fa0/21` Root FWD and `Fa0/22` Altn BLK. |
| `configs/` | Device configs as plain text (`SW1.txt`, `SW2.txt`, `SW3.txt`). |

The steps above are enough to rebuild the lab from scratch if you want the practice.

## Author

Eng/Ahmed Atef
