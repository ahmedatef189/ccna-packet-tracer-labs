# IP Telephony with CME (two sites)

Two offices, two Cisco Unified Communications Manager Express (CME) routers, four IP phones, and a call across the link between the sites.

Tested on Packet Tracer 8.2.2 (also fine on 9.0.0).

The finished lab is in this folder: [ip-telephony-cme.pkt](ip-telephony-cme.pkt). Open it in Packet Tracer to see the working build, or follow the steps below to build it yourself.

## What it builds

Each site has its own CME router, a PoE switch, two Cisco 7960 IP phones and one PC. Phones inside a site call each other through the local CME. A phone at Site A calls a phone at Site B across the router-to-router link, because each CME has a dial-peer pointing at the other site.

## Devices that work in Packet Tracer

| Role | Model | Qty | Why |
|------|-------|-----|-----|
| Call control (CME) | Router **2811** | 2 | The only PT router that supports `telephony-service`. On a 2911, 1941 or 4331 you get `% Invalid input detected`. |
| Access switch | Switch **3560-24PS** | 2 | Provides PoE for the phones. The PT 2960 does not. |
| Phones | IP Phone **7960** | 4 | SCCP phone, gets IP from DHCP and its number from CME. |
| Data host | PC-PT | 2 | Optional. Shows the data VLAN works on the same port. |

## Topology

![Topology](diagram.png)

| From | To | Cable |
|------|----|-------|
| CME-A Fa0/0 | SW-A Fa0/24 | Straight-through |
| SW-A Fa0/1, Fa0/2 | Phone 1001, Phone 1002 (port marked Switch) | Straight-through |
| SW-A Fa0/3 | PC-A | Straight-through |
| CME-A Fa0/1 | CME-B Fa0/1 | Cross-over (PT also accepts straight-through) |
| CME-B Fa0/0 | SW-B Fa0/24 | Straight-through |
| SW-B Fa0/1, Fa0/2 | Phone 2001, Phone 2002 | Straight-through |

## Addressing and dial plan

| What | Site A (HQ) | Site B (Branch) |
|------|-------------|-----------------|
| Voice VLAN / subnet | VLAN 10, 10.10.10.0/24 | VLAN 10, 10.20.10.0/24 |
| Gateway (router subinterface) | 10.10.10.1 | 10.20.10.1 |
| Data VLAN / subnet | VLAN 20, 10.10.20.0/24 | VLAN 20, 10.20.20.0/24 |
| Gateway | 10.10.20.1 | 10.20.20.1 |
| Extensions | 1001, 1002 | 2001, 2002 |
| WAN address | 10.0.0.1/30 | 10.0.0.2/30 |

Dial plan: the first digit picks the site. `1...` is Site A, `2...` is Site B. Each CME has one dial-peer for the other site's range.

## Configs

| File | Device |
|------|--------|
| [configs/SW-A.txt](configs/SW-A.txt) | Switch A (VLANs, trunk, voice ports, PoE) |
| [configs/CME-A.txt](configs/CME-A.txt) | Router A (subinterfaces, DHCP option 150, telephony-service, ephones, dial-peer) |
| [configs/SW-B.txt](configs/SW-B.txt) | Switch B (same build, Site B values) |
| [configs/CME-B.txt](configs/CME-B.txt) | Router B (same build, Site B values, subnets 10.20.x.x) |

Site B is the same build with different numbers (SW-B, CME-B): subnets 10.20.x.x, WAN 10.0.0.2/30, extensions 2001 and 2002, route `ip route 10.10.0.0 255.255.0.0 10.0.0.1`, and a dial-peer `1...` with `session target ipv4:10.0.0.1`.

## IMPORTANT: the MAC addresses are placeholders

The MACs in `CME-A.txt` (`0001.C7AA.0001` and `0001.C7AA.0002`) and in `CME-B.txt` (`0001.C7BB.0001` and `0001.C7BB.0002`) are **examples, not real values**. Your phones will have different MACs. If you paste the config as-is, the phones register without a line or a number. Replace them first (next section).

## Steps

Follow in order. Save the `.pkt` after each step that works.

1. **Open `ip-telephony-cme.pkt`, or create a new file and place devices.** To build from scratch: 2x 2811, 2x 3560-24PS, 4x 7960, 2x PC. Cable as in the table above.
2. **Switch A.** VLAN 10 (VOICE) and 20 (DATA), phone ports with voice VLAN and PoE, trunk on Fa0/24. See `configs/SW-A.txt`.
3. **Router A.** Subinterfaces Fa0/0.10 and Fa0/0.20 with dot1Q, WAN on Fa0/1, static route to Site B. See `configs/CME-A.txt`.
4. **DHCP with option 150.** Voice pool hands the phones the CME address. See `configs/CME-A.txt`.
5. **telephony-service.** `max-ephones 4`, `max-dn 4`, `ip source-address 10.10.10.1 port 2000`. See `configs/CME-A.txt`.
6. **Replace the MACs, then create ephone-dn and ephone.** See the next section.
7. **Watch a phone register.** Use Fast Forward Time. Expect `%IPPHONE-6-REGISTER ... has registered.`
8. **Build Site B.** Same commands with the Site B values from the tables above. See `configs/SW-B.txt` and `configs/CME-B.txt`.
9. **Check routing between sites.** `ping 10.0.0.2` and `ping 10.20.10.1` from CME-A must work before you add dial-peers.
10. **Dial-peers and first call.** CME-A: `dial-peer voice 2000 voip`, pattern `2...`, target `ipv4:10.0.0.2`. CME-B: `dial-peer voice 1000 voip`, pattern `1...`, target `ipv4:10.0.0.1`. Dial 2001 from phone 1001.

### Replace the MACs

Let the phones boot and get DHCP, then read each phone's MAC from the switch:

```
SW-A# show mac address-table interface FastEthernet0/1
SW-A# show mac address-table interface FastEthernet0/2
```

Each output shows one MAC like `0001.c7aa.0001`. Put them in the `mac-address` line under `ephone 1` and `ephone 2`, in `xxxx.xxxx.xxxx` format (dots, not colons). Do the same on SW-B / CME-B for Site B (`show mac address-table interface Fa0/1` and `Fa0/2`).

## Working call test

![Cross-site call: phone 1001 at Site A connected to phone 2001 at Site B](call-test.jpg)

This is my own screenshot from this lab, taken in Packet Tracer. Phone 1001 at Site A dialed 2001, and both phones show **Connected**. The call goes from the phone at Site A, through CME-A, across the WAN link, to CME-B and the phone at Site B. The dial-peers on both routers plus the static route in each direction are what make that work.

## Verification commands

| Command | Question | Healthy sign |
|---------|----------|--------------|
| `show ip dhcp binding` | Did the phones get addresses? | One line per phone in the voice subnet |
| `show ephone` | Are phones registered? | `REGISTERED`, phone IP, `button 1: dn 1 number 1001` |
| `show ephone-dn` | Do the lines exist? | One block per DN |
| `show telephony-service` | Is CME configured as intended? | Max phones 4, max DNs 4, source address 10.10.10.1 |
| `show dial-peer voice summary` | Is the cross-site rule up? | `2...` peer listed with `up` |
| `show interfaces trunk` (switch) | Is the uplink a trunk? | Fa0/24 trunking, VLANs 1,10,20 |
| `show interfaces Fa0/1 switchport` (switch) | Is the phone port on the voice VLAN? | Voice VLAN: 10 |
| `ping` and a test call | Does it work end to end? | Pings succeed, far phone rings, two-way audio |

## Troubleshooting

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Phone shows an IP but stays at "Configuring IP" or "Registering" | No option 150, or wrong address | `show run \| section dhcp`; `show ip dhcp binding` |
| Phone registers, no extension on screen | No ephone-dn, no button, max-dn too low, or wrong MAC | `show ephone`, look for `button 1: dn ...` |
| Phone is dark and never boots | No PoE on that port | Switch port LED; `show interfaces status`; or add the IP_PHONE_POWER_ADAPTER |
| Phone gets a data-subnet address | `switchport voice vlan 10` missing, or port not in access mode | `show interfaces Fa0/1 switchport` |
| Phone never appears in `show ephone` | max-ephones is 0, source address unreachable, or wrong MAC | `show telephony-service`; ping CME from the voice VLAN |
| Cross-site call: unknown number or no ring | Missing dial-peer, wrong session target, or no route | `show dial-peer voice summary`; ping the far router |
| Call rings but audio only one way | Route missing in one direction | Ping between both phone subnets; check both static routes |
| Worked, then a phone stopped registering | max-ephones lowered, or MAC entry changed | `show ephone`; `show run \| section telephony` |

Packet Tracer tips: there is no phone reset button, so unplug and replug the switch-side cable to force a fresh DHCP and registration. `show power inline` may not exist in your build; a booted phone is a powered phone.

## Author

Eng/Ahmed Atef
