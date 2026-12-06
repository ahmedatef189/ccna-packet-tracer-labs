# Network Services

The services that make a network manageable: one server providing DNS, TFTP, syslog, NTP and a test web page, with two routers logging to it, syncing their clocks from it, backing their configs up to it, and reachable only over SSH.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

A small management plane. One Server-PT runs DNS, TFTP, syslog, NTP and HTTP. The local router and a remote router both send their logs to it, take their time from it, and push a copy of their running config to it. On the routers you lock down management: a hostname and domain name, RSA keys, a local admin user, SSH only on the VTY lines, an exec timeout, an MOTD banner and encrypted passwords.

This is the lab that makes the rest of the repo easier to operate: once the clock is right and the logs land in one place, every other lab's troubleshooting gets faster.

## Learning goals

- Configure DNS records on a server and use them from a client and from a router.
- Make a router an NTP client and confirm its clock moved.
- Send syslog to a server with timestamps and a severity level, and generate a log message on purpose.
- Back up a running config to a TFTP server and restore it.
- Configure SNMP read-only access and explain what a community string is and is not.
- Replace telnet with SSH: keys, local user, `transport input ssh`, and a test from a PC.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Services server | Server-PT | 1 | Services tab has HTTP, TFTP, DNS, Syslog and NTP in Packet Tracer. |
| Local router | Router **2911** | 1 | Management target. |
| Remote router | Router **2911** | 1 | Second management target across a WAN link. |
| Access switch | Switch **2960-24TT** | 1 | Default VLAN 1. |
| Client | PC-PT | 1 | Tests DNS, HTTP and SSH. |

## Topology

```
  PC-A --- SW1 --- G0/0  R1  G0/1 ---- 10.0.0.0/30 ---- G0/0  R2
                     |                                          |
                   SRV1 (server)                            (remote site)
```

| From | To | Cable | Network |
|------|----|-------|---------|
| R1 G0/0 | SW1 Fa0/1 | Straight-through | 192.168.10.0/24 |
| SW1 Fa0/2 | SRV1 | Straight-through | VLAN 1 |
| SW1 Fa0/3 | PC-A | Straight-through | VLAN 1 |
| R1 G0/1 | R2 G0/0 | Cross-over | 10.0.0.0/30 |

## Addressing plan

| Device | Interface | Address |
|--------|-----------|---------|
| R1 | G0/0 | 192.168.10.1/24 |
| R1 | G0/1 | 10.0.0.1/30 |
| R2 | G0/0 | 10.0.0.2/30 |
| R2 | Lo0 | 192.168.20.1/24 (remote LAN stand-in) |
| SRV1 | - | 192.168.10.50/24, GW 192.168.10.1 |
| PC-A | - | 192.168.10.11/24, GW 192.168.10.1, DNS 192.168.10.50 |

DNS record to create: `r1.lab.local` pointing at 192.168.10.1 and `r2.lab.local` pointing at 10.0.0.2. Static routes: R1 needs `ip route 192.168.20.0 255.255.255.0 10.0.0.2`, R2 needs `ip route 192.168.10.0 255.255.255.0 10.0.0.1`.

## Key commands and concepts to practise

NTP and syslog on the routers:

```
R1(config)# ntp server 192.168.10.50
R1(config)# clock timezone EET 2
R1(config)# service timestamps log datetime msec localtime
R1(config)# logging host 192.168.10.50
R1(config)# logging trap informational
```

SNMP read-only:

```
R1(config)# snmp-server community labRO ro
R1(config)# snmp-server host 192.168.10.50 version 2c labRO
R1(config)# snmp-server location "Lab rack 1"
R1(config)# snmp-server contact "netadmin@lab.local"
```

SSH, and turning telnet off:

```
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 1024
R1(config)# username admin privilege 15 secret Cisco123
R1(config)# ip ssh version 2
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
R1(config)# banner motd #Authorized access only#
R1(config)# service password-encryption
```

Config backup to TFTP:

```
R1# copy running-config tftp:
```

Verification commands: `show clock`, `show ntp status`, `show ntp associations`, `show logging`, `show users`, `show ip ssh`, `show ssh`, `show snmp`, `show running-config | include logging|ntp|snmp`, and `dir` after a TFTP transfer.

Concepts to be able to explain: NTP needs reachability and a sane stratum, so the server must be reachable before the router's clock will sync; syslog severity 0 to 7 and why `informational` is a common trap level; a community string is a shared password sent in clear text, which is why it is read-only in this lab; SSH needs a hostname, a domain name and RSA keys before `transport input ssh` will let anyone in; and an unencrypted `enable secret` is not the same as `service password-encryption`, which only scrambles the weaker `password` lines.

## Steps

1. Cable and address everything. Confirm PC-A can reach SRV1 and both routers.
2. On SRV1, open the Services tab, enable HTTP and put a short index page in. Browse to it from PC-A by IP.
3. Add the DNS records on SRV1, set PC-A's DNS to 192.168.10.50, and browse to `http://r1.lab.local`. Then try `ping r2.lab.local` from R1 after `ip name-server 192.168.10.50` and `ip domain lookup`.
4. On SRV1 enable the NTP service. On R1 and R2 configure `ntp server 192.168.10.50`, then check `show ntp status` until it says synchronised. Compare `show clock` on both routers.
5. Enable the syslog service on SRV1, point both routers at it, then force a message: shut and no-shut an unused interface and watch the line appear in the server's syslog page.
6. Enable TFTP on SRV1. Run `copy running-config tftp:` on R1, give the file a name, and confirm it appears in the server's file list.
7. Configure SSH on R1 as above. From PC-A, try telnet (must be refused) and then SSH with the admin user.
8. Add the SNMP community and host, then check `show snmp` shows the community and the host.
9. Optional: change R1's clock manually to a wrong time, then wait for NTP to correct it. Note how long it took.

## Verification

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ntp status` | Is the clock synchronised? | `Clock is synchronized`, stratum 2 or higher |
| `show clock` | Do both routers agree? | Same time within a second |
| `show logging` | Where do logs go? | Syslog host listed, messages appearing |
| `show ip ssh` | Is SSH v2 running? | `SSH Enabled - version 2.0` |
| `show users` | Who is connected, and over what? | Your SSH session, no VTY over telnet |
| `show snmp` | Is SNMP configured as intended? | Community `labRO` read-only, host listed |
| Server pages | Did the service receive anything? | HTTP index page, syslog lines, the TFTP file |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| NTP never synchronises | Server unreachable, or NTP service not enabled on the server | `show ntp associations`; server NTP page |
| Logs do not appear on the server | `logging host` missing, wrong address, or the syslog service is off | `show run \| include logging`; server page |
| `crypto key generate rsa` rejected | No hostname or no domain name set | `show run \| include hostname\|domain` |
| SSH connection refused | `transport input ssh` with no local user, or RSA keys never generated | `show ip ssh`; `show run \| section line vty` |
| DNS name does not resolve | Client DNS not set, or record missing | `nslookup` on the PC; server DNS page |
| TFTP copy hangs | Server TFTP service off, or wrong file path | Server TFTP page; `show run \| include tftp` |

## Files

| File | What it is |
|------|------------|
| `08-network-services.pkt` | The finished Packet Tracer file: server with all five services, both routers logging, syncing, backing up and SSH-only. |
| `screenshot.png` | One screenshot of the server's syslog page showing log lines from both routers, plus `show ntp status` on R1. |
| `configs/` | Device configs as plain text (`R1.txt`, `R2.txt`). |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
