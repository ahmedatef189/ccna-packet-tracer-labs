# ccna-packet-tracer-labs

Cisco Packet Tracer labs for CCNA practice. Each lab lives in its own folder under `labs/` with a brief, the Packet Tracer file, the device configs and a screenshot. One lab is finished; thirteen are scaffolded with full briefs and are being built.

## Labs

| Lab | Topic | Devices | Status | Packet Tracer file |
|-----|-------|---------|--------|--------------------|
| [VLANs and Trunking](labs/01-vlans-trunking) | VLANs, 802.1Q trunks, native VLAN, router-on-a-stick | 2x 2960, 1x 2811, 4x PC, 1x Server | Planned | Not yet added |
| [STP and EtherChannel](labs/02-stp-etherchannel) | Root bridge election, port roles, PortFast, LACP bundles | 3x 2960, 3x PC | Planned | Not yet added |
| [Static Routing](labs/03-static-routing) | Next-hop and exit-interface statics, default route, floating static | 3x 2911, 3x 2960, 3x PC | Planned | Not yet added |
| [OSPF Single Area](labs/04-ospf-single-area) | Area 0, neighbours, DR/BDR, passive interfaces, cost | 3x 2911, 3x 2960, 2x PC | Planned | Not yet added |
| [DHCP, NAT and ACLs](labs/05-dhcp-nat-acl) | DHCP pools and relay, NAT overload, static NAT, standard and extended ACLs | 2x 2911, 2x 2960, 2x PC, 1x Server | Planned | Not yet added |
| [HSRP and FHRP](labs/06-hsrp-fhrp) | Virtual gateway, priority, preempt, interface tracking, failover | 3x 2911, 1x 2960, 2x PC | Planned | Not yet added |
| [Port Security and DAI](labs/07-port-security-dai) | Sticky MACs, violation modes, DHCP snooping, ARP inspection | 1x 3560, 1x 2911, 3x PC, 1x Server | Planned | Not yet added |
| [Network Services](labs/08-network-services) | DNS, NTP, syslog, TFTP config backup, SNMP, SSH | 2x 2911, 1x 2960, 1x Server, 1x PC | Planned | Not yet added |
| [IPv6 and OSPFv3](labs/09-ipv6-ospfv3) | Dual stack, SLAAC, link-local addresses, OSPFv3 | 2x 2911, 2x 2960, 2x PC | Planned | Not yet added |
| [Wireless with a WLC](labs/10-wireless-wlc) | Controller interfaces, lightweight APs, WPA2-PSK SSID, client VLANs | 1x WLC-3504, 2x AP, 1x 2911, 1x 2960, 2x Laptop | Planned | Not yet added |
| [WAN: PPP, GRE and VPN](labs/11-wan-ppp-vpn) | PPP with CHAP, GRE tunnel, IPsec site-to-site | 3x 2911, 2x 2960, 2x PC | Planned | Not yet added |
| [Automation and REST APIs](labs/12-automation-rest) | Controllers, RESTCONF and NETCONF, YANG, Python, Ansible (design exercise, no Packet Tracer build) | Diagram only | Planned | Not yet added |
| [Capstone: Troubleshooting](labs/13-capstone-troubleshooting) | Full two-site build plus six faults to inject and diagnose | 4x 2911, 3 switches, WLC, AP, server, 4 hosts | Planned | Not yet added |
| [IP Telephony with CME](labs/ip-telephony-cme) | Two sites, four IP phones, cross-site calls with dial-peers | 2x 2811, 2x 3560-24PS, 4x IP Phone 7960 | Done | [ip-telephony-cme.pkt](labs/ip-telephony-cme/ip-telephony-cme.pkt) |

## How to open a lab in Packet Tracer

1. Install Cisco Packet Tracer (free with a Cisco Networking Academy account).
2. Download the lab's `.pkt` file (linked in the table above) and open it. Each lab README also lists the device configs, so you can rebuild the lab by hand instead.
3. In Packet Tracer, use **File > Open** and pick the `.pkt` file. Double-clicking the file also works if Packet Tracer is installed.
4. Click **Fast Forward Time** (the `>>` button at the bottom) to skip phone boot and DHCP waits.

## Packet Tracer version

Built and checked on Packet Tracer 8.2.2. The labs also run on 9.0.0, since the devices and commands used are unchanged there.

## Adding a lab

Every lab folder has the same shape:

```
labs/<lab-name>/
  README.md            the lab brief: what it covers, devices, topology, commands, files
  <lab-name>.pkt       the Packet Tracer file
  screenshot.png       a screenshot of the working lab
  configs/             device configs as plain text
```

To add a lab, write the brief first, because the brief is the design. Then build it in Packet Tracer, save the `.pkt` and a screenshot into the folder, export the device configs into `configs/`, and add a row to the table above with its status.

A `.pkt` is opened in Packet Tracer 8.2.2. Check that the file opens and runs there before you commit it, since a file saved by a newer version may not open in 8.2.2.

## Author

Eng/Ahmed Atef
