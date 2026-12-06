# STP and EtherChannel

Three switches in a triangle, a deliberate loop, and the two ways Cisco gear deals with it: Spanning Tree picks which link stays blocked, and EtherChannel turns parallel links into one logical link instead of blocking them.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

A redundant switch triangle with VLANs 10 and 20. STP elects a root bridge, and one of the three links goes to blocking. Then two of the links between SW1 and SW2 are bundled into a LACP EtherChannel, which changes both the STP topology and the available bandwidth.

The point of the lab is that you can predict which port blocks and why, then change it deliberately with priority, and that you can read `show spanning-tree` and `show etherchannel summary` without guessing.

## Learning goals

- Explain root bridge election and force a specific switch to be root.
- Read port roles and states (`Root`, `Designated`, `Alt`/`Altn`, `BLK`) and say which physical link is forwarding traffic.
- Make an access port come up instantly with PortFast, and protect it with BPDU Guard.
- Bundle two links into a LACP EtherChannel and confirm it is a single port-channel, not two links.
- Show that an EtherChannel is one STP link: STP does not block half a bundle.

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

## Files

| File | What it is |
|------|------------|
| `02-stp-etherchannel.pkt` | The finished Packet Tracer file: three switches, working LACP bundle, SW1 as root, PortFast and BPDU Guard on host ports. |
| `screenshot.png` | One screenshot showing `show spanning-tree vlan 10` with the blocked port, next to `show etherchannel summary` with both members bundled. |
| `configs/` | Device configs as plain text (`SW1.txt`, `SW2.txt`, `SW3.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
