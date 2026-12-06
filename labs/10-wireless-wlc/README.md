# Wireless with a WLC

A wireless LAN controller, two lightweight access points, one SSID with WPA2-PSK, and laptops that associate and pull an address from a VLAN on the wired side.

Planned lab, written for Packet Tracer 8.2.2 (also fine on 9.0.0). The `.pkt` file and the screenshot are added once the lab is built.

## What this lab covers

The split between the wired and wireless side of an enterprise WLAN. The controller holds the configuration: the management interface, a dynamic interface mapped to the client VLAN, and one WLAN with an SSID and WPA2-PSK security. The access points are lightweight, meaning they have no configuration of their own, they find the controller and download everything.

Two VLANs do the work: VLAN 10 for the controller and the APs, VLAN 20 for the wireless clients. The clients land in VLAN 20 even though they are associated to an AP that sits in VLAN 10, which is the whole point of a controller-based design.

## Learning goals

- Get the controller and the APs onto the network and see the APs register with the controller.
- Create a dynamic interface for the client VLAN and map a WLAN to it.
- Configure an SSID with WPA2-PSK and connect a wireless client with the right passphrase, then fail with a wrong one.
- Confirm that clients get addresses from the client VLAN's DHCP pool, not the AP's VLAN.
- Read the controller's client and AP lists and explain the difference between an AP that is registered and one that is not.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Wireless LAN controller | **WLC-3504** | 1 | Configured through its web GUI at its management address. |
| Lightweight access points | **AccessPoint-PT** | 2 | No local configuration; they join the controller. |
| Edge router | Router **2911** | 1 | DHCP for both VLANs, gateway for the wireless clients. |
| Access switch | Switch **2960-24TT** | 1 | Carries the controller, the APs and the router on one trunk. |
| Wireless clients | Laptop-PT | 2 | Add a wireless module if the laptop has none in its slot list. |

## Topology

```
  R1 G0/0 (trunk) --- SW1 Fa0/24
                        Fa0/1 --- WLC-3504 (management port)
                        Fa0/2 --- AP1
                        Fa0/3 --- AP2
                        (SSID CORP-WIFI, clients in VLAN 20)
```

| From | To | Cable | Port mode |
|------|----|-------|-----------|
| R1 G0/0 | SW1 Fa0/24 | Straight-through | Trunk, VLANs 10 and 20 |
| SW1 Fa0/1 | WLC-3504 management port | Straight-through | Access, VLAN 10 |
| SW1 Fa0/2 | AP1 | Straight-through | Access, VLAN 10 |
| SW1 Fa0/3 | AP2 | Straight-through | Access, VLAN 10 |

The APs and the controller share VLAN 10 on purpose: an AP finds its controller by broadcast on its local subnet, so no DHCP option 43 or DNS discovery is needed in this lab. On real hardware with APs on a different subnet, option 43 is how you tell them where the controller is.

## Addressing plan

| Device | Address | VLAN |
|--------|---------|------|
| R1 G0/0.10 | 192.168.10.1/24 | 10 |
| R1 G0/0.20 | 192.168.20.1/24 | 20 |
| WLC management | 192.168.10.10/24 | 10 |
| AP1, AP2 | DHCP from R1, 192.168.10.11 and .12 | 10 |
| WLAN clients | DHCP from R1, 192.168.20.0/24 | 20 |

DHCP pools on R1: one for 192.168.10.0/24 (exclude .1 to .20 so the controller and APs get predictable addresses) and one for 192.168.20.0/24 for the clients, both with DNS 192.168.10.10 and default router set to the matching subinterface.

## Key commands and concepts to practise

Router side, the trunk and the two pools:

```
R1(config)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config)# interface GigabitEthernet0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config)# ip dhcp pool AP-MGMT
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(config)# ip dhcp pool WIFI-CLIENTS
R1(dhcp-config)# network 192.168.20.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.20.1
```

Controller side, in its web GUI at `http://192.168.10.10` (default login `admin` / `admin` in Packet Tracer):

- **Controller > Interfaces**: management interface on 192.168.10.10/24 with gateway 192.168.10.1, then a new dynamic interface named `clients` on VLAN 20, address 192.168.20.2/24, gateway 192.168.20.1.
- **WLANs > Create New > Go**: profile name and SSID `CORP-WIFI`, then under Security set WPA2 Policy with PSK and a passphrase you will type on the laptops. Under Advanced, map the WLAN to the `clients` interface.
- **Wireless > Access Points**: both APs should appear here once they have an address and have joined.

Verification: the controller's Monitor pages for APs and clients, `show ip dhcp binding` on R1 to prove which pool a laptop landed in, and the laptop's own wireless status showing the SSID, the signal and its IPv4 address.

Concepts to be able to explain: a lightweight AP has no SSID of its own, so changing the WLAN on the controller changes every AP at once; the management interface is how you reach the controller and how the APs reach it, while the dynamic interface is where client traffic is bridged; WPA2-PSK uses the passphrase to derive a key, so every client shares one key, which is why enterprise networks use 802.1X instead; and CAPWAP is the tunnel between AP and controller, which is why the APs and controller must be able to reach each other.

## Steps

1. Cable and build the trunk and subinterfaces on R1, plus both DHCP pools. Leave the switch ports in their VLANs.
2. Let the APs boot. Give them a moment; they should get addresses from the AP-MGMT pool. Check `show ip dhcp binding` on R1.
3. Open the controller GUI from a PC on VLAN 10 (or from the controller's own GUI tab). Set the management interface address and gateway.
4. Create the dynamic interface `clients` on VLAN 20 with 192.168.20.2/24 and gateway 192.168.20.1.
5. Create the WLAN `CORP-WIFI`, set WPA2-PSK with a passphrase, and map it to the `clients` interface.
6. Check the AP list on the controller. Both APs must show as registered and joined. If one is missing, its address or the VLAN is the usual cause.
7. On each laptop, enable the wireless adapter, scan, join `CORP-WIFI` with the passphrase, and check its address. It must be in 192.168.20.0/24, and `show ip dhcp binding` on R1 must show it in the client pool.
8. Ping from a laptop to the gateway 192.168.20.1, then to 192.168.10.10 (the controller's management address).
9. Try to join with a wrong passphrase on the second laptop. It must fail. Then fix it and join.

## Verification

| Command / page | Question | Healthy sign |
|----------------|----------|--------------|
| Controller AP list | Are both APs registered? | Two APs, associated, with addresses in VLAN 10 |
| Controller client list | Are the laptops associated? | Each laptop listed with SSID, AP and its VLAN 20 address |
| `show ip dhcp binding` on R1 | Which pool did each device use? | APs in the .10 pool, laptops in the .20 pool |
| Laptop wireless status | Is it really on the SSID? | SSID `CORP-WIFI`, connected, with an IPv4 address |
| `ping 192.168.20.1` from a laptop | Does client traffic reach the gateway? | 5/5 replies |
| `show interfaces trunk` on SW1 | Is the uplink carrying both VLANs? | VLANs 10 and 20 allowed and active |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| AP never appears on the controller | AP has no address, or it is not in the controller's VLAN | `show ip dhcp binding`; switch port VLAN |
| AP appears but does not join | Controller address unreachable from the AP | Ping the AP from the router; check the management interface |
| Laptop sees the SSID but cannot join | Wrong passphrase, or WPA2 not selected | Controller WLAN security page; retype the key |
| Laptop joins but gets no address | Client VLAN has no pool, or the dynamic interface is on the wrong VLAN | `show ip dhcp binding`; controller interface page |
| Clients get addresses from the AP VLAN | WLAN not mapped to the `clients` interface | Controller WLAN advanced page |
| Laptop has no wireless adapter | The model has no wireless module | Add a wireless module in the laptop's physical tab |

## Files

| File | What it is |
|------|------------|
| `10-wireless-wlc.pkt` | The finished Packet Tracer file: controller with management and dynamic interfaces, `CORP-WIFI` WLAN, two joined APs, two associated laptops. |
| `screenshot.png` | One screenshot of the controller's client list with both laptops associated, plus one laptop's wireless status showing the SSID and its VLAN 20 address. |
| `configs/` | Device configs as plain text (`R1.txt`, `SW1.txt`) and a text copy of the controller's interface and WLAN settings. |

Both files are added to this folder once the lab is built. Until then the steps above are enough to build it from scratch.

## Author

Eng/Ahmed Atef
