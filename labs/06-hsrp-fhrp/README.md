# HSRP and First Hop Redundancy

Two routers share one virtual gateway address on the office LAN, so the PCs keep their default gateway when the active router dies.

Finished lab, built and verified in Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the verification screenshot are in this folder.

## What this lab covers

A LAN with two exit routers and one ISP router. R1 and R2 both sit on 192.168.10.0/24 and both run HSRP group 10 with the virtual address 192.168.10.1. Every PC points at the virtual address, not at a physical router. R1 is active, R2 is standby, and the failover is the whole point: shut R1's LAN interface and the PCs keep pinging the internet with nothing changed on the hosts.

The lab also shows the part that catches people out: HSRP follows the LAN interface, so a router whose WAN link has died can still be the active gateway unless you make it notice. That is what interface tracking is for.

## Learning goals

- Configure HSRP with a virtual IP, a priority and preemption, and read `show standby` to see who is active.
- Explain the virtual MAC address HSRP uses and why the PC's ARP cache does not need to change on failover.
- Test a failover by shutting an interface, and watch the standby router take over.
- Add interface tracking so a router gives up the active role when its uplink fails.
- Compare HSRP with VRRP in one line each, and say which is Cisco-only.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Gateway routers | Router **2911** | 2 | R1 and R2, both with a LAN port and a WAN port. |
| ISP router | Router **2911** | 1 | Two WAN links, one to each gateway, plus a loopback as the "internet". |
| LAN switch | Switch **2960-24TT** | 1 | Both gateways and both PCs on the same segment. |
| End hosts | PC-PT | 2 | Gateway set to the virtual address 192.168.10.1. |

## Topology

```
  R1 --- G0/1 --- 10.0.1.0/30 --- G0/0  ISP   (Lo0 203.0.113.1/32)
   |                                    G0/1
   | G0/0                         10.0.2.0/30
   |                                      |
  SW1 --------------- G0/1 -------------- R2
   |
  PC-A, PC-B   (gateway 192.168.10.1, the HSRP virtual address)
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 |
| R2 G0/0 | SW1 Fa0/2 | Straight-through | 192.168.10.0/24 |
| SW1 Fa0/3, Fa0/4 | PC-A, PC-B | Straight-through | VLAN 1 |
| R1 G0/1 | ISP G0/0 | Cross-over | 10.0.1.0/30 |
| R2 G0/1 | ISP G0/1 | Cross-over | 10.0.2.0/30 |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 192.168.10.2/24 |
| R1 | G0/1 | 10.0.1.1/30 |
| R2 | G0/0 | 192.168.10.3/24 |
| R2 | G0/1 | 10.0.2.1/30 |
| ISP | G0/0 | 10.0.1.2/30 |
| ISP | G0/1 | 10.0.2.2/30 |
| ISP | Lo0 | 203.0.113.1/32 |
| HSRP group 10 | virtual | 192.168.10.1 |
| PC-A, PC-B | - | 192.168.10.11 and .12, GW 192.168.10.1 |

Both gateways get a default route to the ISP, and the ISP gets two static routes to 192.168.10.0/24, one per gateway, with the R1 path preferred and the R2 path as backup.

## Key commands and concepts to practise

HSRP on both gateways:

```
R1(config)# interface GigabitEthernet0/0
R1(config-if)# standby 10 ip 192.168.10.1
R1(config-if)# standby 10 priority 110
R1(config-if)# standby 10 preempt

R2(config)# interface GigabitEthernet0/0
R2(config-if)# standby 10 ip 192.168.10.1
R2(config-if)# standby 10 priority 100
R2(config-if)# standby 10 preempt
```

Interface tracking, so the gateway drops the active role when its uplink fails:

```
R1(config)# interface GigabitEthernet0/0
R1(config-if)# standby 10 track GigabitEthernet0/1 30
```

Default routes and the ISP side:

```
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.1.2
R2(config)# ip route 0.0.0.0 0.0.0.0 10.0.2.2
ISP(config)# ip route 192.168.10.0 255.255.255.0 10.0.1.1
ISP(config)# ip route 192.168.10.0 255.255.255.0 10.0.2.1 200
```

Verification commands: `show standby`, `show standby brief`, `show standby GigabitEthernet0/0`, `show ip interface brief`, `show ip route`, and `arp -a` on a PC before and after failover.

Concepts to be able to explain: the virtual MAC is `0000.0c07.ac` plus the group number in hex, so group 10 gives `0000.0c07.ac0a`; priority decides who is active, default 100, highest wins; preemption is off by default, so a router that comes back does not take the role again unless you configure it; VRRP is the open standard with a similar idea, HSRP is Cisco's.

## Steps

1. Cable and address everything. Put static addresses on the PCs first, pointing at 192.168.10.2, and confirm PC-A can ping 203.0.113.1.
2. Add the default routes on both gateways and the two static routes on the ISP. Confirm both paths work by pinging from each router.
3. Configure HSRP on R1 and R2 with the same group and virtual address. Check `show standby brief` on both: R1 active with priority 110, R2 standby.
4. Change both PCs to use 192.168.10.1 as the gateway. Ping 203.0.113.1 from PC-A. It must work through R1.
5. On PC-A run `arp -a` and note the gateway MAC. It should be the HSRP virtual MAC, not R1's own.
6. Shut R1 G0/0. Watch the PCs keep pinging with at most a brief loss. `show standby brief` on R2 must now show it active, and `arp -a` on PC-A must still show the same virtual MAC.
7. Bring R1 G0/0 back up. With preempt configured, R1 takes the active role back within a few seconds.
8. Try the tracking case: with HSRP active on R1, shut R1 G0/1 (the uplink). If your Packet Tracer build supports `standby track`, R1 lowers its priority and R2 becomes active. If the command is rejected, record that and note in your own notes how you would configure it on real hardware.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show standby brief` | Who is active, and with what priority? | R1 `Active` prio 110, R2 `Standby` prio 100 |
| `show standby` | Virtual IP and virtual MAC correct? | `192.168.10.1`, MAC `0000.0c07.ac0a` |
| `arp -a` on PC-A | Is the PC using the virtual MAC? | Gateway entry is the HSRP virtual MAC |
| `ping 203.0.113.1` during failover | Does traffic survive? | A few lost packets, then replies resume |
| `show ip route` on the ISP | Which gateway is preferred? | 192.168.10.0/24 via 10.0.1.1, backup via 10.0.2.1 |
| `show standby GigabitEthernet0/0` | Are the timers and preempt as intended? | Hello 3s, hold 10s, preempt enabled |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Both routers say active | Different group numbers or different virtual IPs | `show standby` on both |
| Failover does not happen | Standby router has no route to the internet, so it is up but useless | `show ip route` on the standby; ping from it |
| Router does not take the role back | Preempt not configured | `show standby` shows `Preemption disabled` |
| PCs lose the gateway after failover | PC gateway points at a physical address, not the virtual one | `ipconfig` on the PC |
| Both routers are standby | Priorities equal and one side has no `standby 10 ip` line | `show standby brief` |
| Traffic goes out the wrong gateway | ISP static routes prefer the wrong next-hop | `show ip route 192.168.10.11` on the ISP |

## Files

| File | What it is |
|------|------------|
| `06-hsrp-fhrp.pkt` | The finished Packet Tracer file: HSRP group 10 on both gateways, preemption on, and R1 tracking GigabitEthernet0/1 with a decrement of 10. |
| `lab-06-hsrp-verification.jpg` | `show standby brief` and `show standby` on R1 and R2, `show interfaces` on both, `arp -a` on PC-A and the topology. R1 active with priority 110, R2 standby with 100, virtual IP 192.168.10.1 with virtual MAC `0000.0c07.ac0a`, and PC-A's default gateway resolving to that virtual MAC. |
| `diagram.png` | The topology diagram used in this brief. |

The steps above are enough to rebuild the lab from scratch if you want the practice.

## Author

Eng/Ahmed Atef
