# ccna-packet-tracer-labs

Cisco Packet Tracer labs for CCNA practice. Each lab lives in its own folder under `labs/` with a README, the Packet Tracer file, the device configs, and a topology diagram. More labs will be added over time.

## Labs

| Lab | Topic | Devices | Folder | Packet Tracer file |
|-----|-------|---------|--------|--------------------|
| IP Telephony with CME | Two sites, four IP phones, cross-site calls with dial-peers | 2x 2811, 2x 3560-24PS, 4x IP Phone 7960 | [labs/ip-telephony-cme](labs/ip-telephony-cme) | [ip-telephony-cme.pkt](labs/ip-telephony-cme/ip-telephony-cme.pkt) |

## How to open a lab in Packet Tracer

1. Install Cisco Packet Tracer (free with a Cisco Networking Academy account).
2. Download the lab's `.pkt` file (linked in the table above) and open it. Each lab README also lists the device configs, so you can rebuild the lab by hand instead.
3. In Packet Tracer, use **File > Open** and pick the `.pkt` file. Double-clicking the file also works if Packet Tracer is installed.
4. Click **Fast Forward Time** (the `>>` button at the bottom) to skip phone boot and DHCP waits.

## Packet Tracer version

Built and checked on Packet Tracer 8.2.2. The labs also run on 9.0.0, since the devices and commands used are unchanged there.

## Repo layout

```
labs/
  <lab-name>/
    README.md              what the lab builds, tables, steps, verification
    <lab-name>.pkt         the Packet Tracer file
    configs/               device configs as plain text
    diagram.png            topology diagram
    call-test.jpg          screenshot of the working lab (optional)
```

To add a lab, create a new folder under `labs/` with the same layout and add a row to the table above.

## Author

Eng/Ahmed Atef
