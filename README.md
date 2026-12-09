# ccna-packet-tracer-labs

Cisco Packet Tracer labs for CCNA practice. Each lab lives in its own folder under `labs/` with a brief, the Packet Tracer file, the device configs and a screenshot. Six of the thirteen numbered labs are finished; the other seven are scaffolded with full briefs and are being built. Four portfolio scenarios sit alongside the numbered labs, written as client work rather than as exercises.

## Labs

| Lab | Topic | Devices | Status | Packet Tracer file |
|-----|-------|---------|--------|--------------------|
| [VLANs and Trunking](labs/01-vlans-trunking) | VLANs, 802.1Q trunks, native VLAN, router-on-a-stick | 2x 2960, 1x 2811, 4x PC, 1x Server | Done | [lab-01-vlans-trunking.pkt](labs/01-vlans-trunking/lab-01-vlans-trunking.pkt) |
| [STP, EtherChannel and VTP](labs/02-stp-etherchannel-vtp) | Root bridge election, port roles, PortFast, LACP bundles, VTP server/client/transparent | 3x 2960, 3x PC | Done | [02-stp-etherchannel-vtp.pkt](labs/02-stp-etherchannel-vtp/02-stp-etherchannel-vtp.pkt) |
| [Static Routing](labs/03-static-routing) | Next-hop and exit-interface statics, default route, floating static | 3x 2911, 3x 2960, 3x PC | Done | [03-static-routing.pkt](labs/03-static-routing/03-static-routing.pkt) |
| [OSPF Single Area](labs/04-ospf-single-area) | Area 0, neighbours, DR/BDR, passive interfaces, cost | 3x 2911, 3x 2960, 2x PC | Done | [04-ospf-single-area.pkt](labs/04-ospf-single-area/04-ospf-single-area.pkt) |
| [DHCP, NAT and ACLs](labs/05-dhcp-nat-acl) | DHCP pools and relay, NAT overload, static NAT, standard and extended ACLs | 2x 2911, 2x 2960, 2x PC, 1x Server | Done | [05-dhcp-nat-acl.pkt](labs/05-dhcp-nat-acl/05-dhcp-nat-acl.pkt) |
| [HSRP and FHRP](labs/06-hsrp-fhrp) | Virtual gateway, priority, preempt, interface tracking, failover | 3x 2911, 1x 2960, 2x PC | Done | [06-hsrp-fhrp.pkt](labs/06-hsrp-fhrp/06-hsrp-fhrp.pkt) |
| [Port Security and DAI](labs/07-port-security-dai) | Sticky MACs, violation modes, DHCP snooping, ARP inspection | 1x 3560, 1x 2911, 3x PC, 1x Server | Planned | Not yet added |
| [Network Services](labs/08-network-services) | DNS, NTP, syslog, TFTP config backup, SNMP, SSH | 2x 2911, 1x 2960, 1x Server, 1x PC | Planned | Not yet added |
| [IPv6 and OSPFv3](labs/09-ipv6-ospfv3) | Dual stack, SLAAC, link-local addresses, OSPFv3 | 2x 2911, 2x 2960, 2x PC | Planned | Not yet added |
| [Wireless with a WLC](labs/10-wireless-wlc) | Controller interfaces, lightweight APs, WPA2-PSK SSID, client VLANs | 1x WLC-3504, 2x AP, 1x 2911, 1x 2960, 2x Laptop | Planned | Not yet added |
| [WAN: PPP, GRE and VPN](labs/11-wan-ppp-vpn) | PPP with CHAP, GRE tunnel, IPsec site-to-site | 3x 2911, 2x 2960, 2x PC | Planned | Not yet added |
| [Automation and REST APIs](labs/12-automation-rest) | Controllers, RESTCONF and NETCONF, YANG, Python, Ansible (design exercise, no Packet Tracer build) | Diagram only | Planned | Not yet added |
| [Capstone: Troubleshooting](labs/13-capstone-troubleshooting) | Full two-site build plus six faults to inject and diagnose | 4x 2911, 3 switches, WLC, AP, server, 4 hosts | Planned | Not yet added |
| [IP Telephony with CME](labs/ip-telephony-cme) | Two sites, four IP phones, cross-site calls with dial-peers | 2x 2811, 2x 3560-24PS, 4x IP Phone 7960 | Done | [ip-telephony-cme.pkt](labs/ip-telephony-cme/ip-telephony-cme.pkt) |

## Portfolio scenarios

Four scenarios written as client work rather than as exercises. Each one starts from a customer and a requirement in their own words, then attaches a test to every requirement. They sit outside the numbered sequence because each one combines topics from several labs at once.

Three are Packet Tracer builds. The Zabbix one runs outside Packet Tracer on a Linux VM with emulated or real Cisco devices, and it is the strongest operations item in the repo.

| Scenario | Topic | Devices | Status | Packet Tracer file |
|----------|-------|---------|--------|--------------------|
| [Branch Office Build](labs/scenario-branch-office) | Three user VLANs plus servers and management, voice VLAN, DHCP from the router, NAT overload, OSPF to head office, guest ACL | 3x 2911, 2x 2960-24TT, 1x Server, 2x IP Phone 7960, 4x PC | Planned | Not yet added |
| [Campus Redundancy](labs/scenario-campus-redundancy) | Redundant links, EtherChannel, per-VLAN STP root placement, HSRP gateway pair, WLC with corporate and guest SSIDs | 2x 3560-24PS, 2x 2960-24TT, 2x 2911, 1x WLC-3504, 2x AP, 1x Server, 3x PC, 2x Laptop | Planned | Not yet added |
| [Site-to-Site VPN](labs/scenario-site-to-site-vpn) | GRE tunnel with keepalives, routing between the sites, IPsec over GRE, what breaks a tunnel and how to prove it is up | 3x 2911, 2x 2960-24TT, 1x Server, 2x PC | Planned | Not yet added |
| [Zabbix Monitoring](labs/scenario-zabbix-monitoring) | Linux VM running Zabbix, SNMP v2c on the Cisco devices, templates, triggers that fire, a dashboard | 1x Ubuntu VM, 2x 2911, 2x 2960-24TT, 1x app VM | Planned | Not applicable (runs outside Packet Tracer) |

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

Scenario folders under `labs/scenario-*` follow the same shape: a `README.md` brief, the build file, the `configs/` folder and a screenshot. What differs is the brief. A lab brief starts from a topic; a scenario brief starts from a customer and a requirement in their words, and it ends with the tests that prove the requirement is met. A scenario that is not a Packet Tracer build keeps the same folder shape too, with the setup notes in place of the `.pkt`.

## Author

Eng/Ahmed Atef
