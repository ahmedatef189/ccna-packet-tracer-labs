# Automation and REST APIs (design exercise)

How a network gets configured by a program instead of by hand: controllers, northbound and southbound APIs, RESTCONF and NETCONF with YANG models, and the Python and Ansible tooling that sits on top.

**This lab is a design-and-notes exercise, not a build.** Packet Tracer has no RESTCONF or NETCONF server, no Python runtime on its devices, and no usable programmable interface on its switches and routers. You cannot complete this lab by clicking in Packet Tracer. You complete it by writing the API calls, the script and the playbook that would do the job on real hardware, and by documenting what you would run where.

That is deliberate. The CCNA blueprint expects you to understand how automation works and how to read an API, not to run one inside a simulator. Doing the design work here is what makes the difference when you meet a real controller.

Planned lab. The Packet Tracer parts are written for 8.2.2 (also fine on 9.0.0); everything else runs on real gear or a Linux box. The files are added once the lab is written up.

## What this lab covers

The shift from per-device CLI to a controller that owns the configuration, and from a human typing commands to a script calling an API. It covers the terms you will be asked about (controller-based networking, northbound and southbound APIs, data and control plane separation, declarative versus imperative configuration), the two main model-driven interfaces (RESTCONF and NETCONF over YANG models), and the tools that sit on top (Python with `requests`, `netmiko`, `ncclient`, Ansible, Jinja2 templates).

The output is a written lab: an API exercise, a Python script, an Ansible playbook and a short comparison, all saved in this folder.

## Learning goals

- Explain, in plain terms, what a controller does that per-device CLI does not.
- Tell northbound from southbound APIs, and give one example of each.
- Read a YANG model well enough to know which path a value lives at.
- Write a RESTCONF GET and a PATCH against a documented path, and say what the response codes mean.
- Write a small Python script that reads interface state from a device and prints a summary, and an Ansible playbook that pushes a VLAN.
- Say clearly what Packet Tracer can and cannot show you here.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Simulated topology | Router **2911** | 2 | Place them to draw the network your automation would target. They are the diagram, not the target. |
| Simulated topology | Switch **2960-24TT** | 1 | Same purpose. |
| Documentation host | PC-PT | 1 | Represents the machine that would run your scripts. It cannot run them in Packet Tracer. |

If your Packet Tracer version has a controller device in its device list, place it and record what it actually does. Do not expect it to speak NETCONF or RESTCONF; note what you found.

## Topology

Any small topology works, because the point is the design, not the cabling. Use the one from the VLAN lab so the configuration you automate is one you have already built by hand:

```
  PC-A --- SW1 --- R1 --- R2
```

The address plan is the same as `01-vlans-trunking`: VLAN 10 on 192.168.10.0/24, VLAN 20 on 192.168.20.0/24, gateway on R1.

## Key commands and concepts to practise

These are not Packet Tracer commands. They are what you write in the lab document.

A RESTCONF read of interface state, the kind of call a script makes:

```
GET https://198.51.100.10/restconf/data/ietf-interfaces:interfaces
Accept: application/yang-data+json
Authorization: Basic <base64 user:pass>
```

A NETCONF session in Python, the model-driven alternative:

```
from ncclient import manager

with manager.connect(host="198.51.100.10", port=830, username="admin",
                     password="...", hostkey_verify=False) as m:
    print(m.get_config(source="running").xml)
```

A small `requests` script that checks every switch for interfaces that are disabled:

```
import requests

devices = ["198.51.100.11", "198.51.100.12"]
for host in devices:
    url = "https://%s/restconf/data/ietf-interfaces:interfaces" % host
    r = requests.get(url, auth=("admin", "secret"),
                     headers={"Accept": "application/yang-data+json"}, timeout=10)
    r.raise_for_status()
    for intf in r.json()["ietf-interfaces:interfaces"]["interface"]:
        if not intf.get("enabled", True):
            print(host, intf["name"], "disabled")
```

An Ansible task that pushes a VLAN, declarative rather than step by step:

```
- name: VLANs on the access switches
  cisco.ios.ios_vlans:
    config:
      - vlan_id: 10
        name: USERS
      - vlan_id: 20
        name: SERVERS
    state: merged
```

Concepts to be able to explain: a northbound API faces the operator or script and is usually REST or NETCONF; a southbound API faces the devices and may be NETCONF, gNMI, SNMP, OpenFlow or plain CLI over SSH; imperative means "do these steps", declarative means "this is the end state, get there"; YANG is the data model, not a transport; RESTCONF is YANG over HTTP, NETCONF is YANG over SSH; idempotency is why a declarative tool can run twice and change nothing the second time.

## Steps

1. Write the network down first: devices, addresses, management access, and the exact configuration you want on each device. Automating an unclear design just makes mistakes faster.
2. Pick one device type and find its YANG model. For IOS-XE interfaces the path is `ietf-interfaces:interfaces`. Write the JSON body you would PATCH to set an interface description.
3. Write the RESTCONF calls by hand: a GET for interface state, a PATCH for one interface description, and a DELETE to remove it. For each, note the method, the path, the headers, the body and the expected status code (200, 201, 204, 400, 401, 404).
4. Write the Python script above, adapted to your own addresses, and run it against a real device, a lab VM, or a sandbox if you have access. If you have nothing to run it against, say so in the lab document and keep the script as written code.
5. Write the Ansible inventory and playbook, with a Jinja2 template for the interface config. Run it in check mode if you can.
6. Write a short comparison table: CLI by hand, CLI scripted over SSH, NETCONF, RESTCONF, Ansible. For each, say what it is good at, what it needs on the device, and what can go wrong.
7. Record what Packet Tracer could and could not do for this lab, in your own words, at the top of the document. That paragraph is the honest part and the most useful part.

## Verification

There is nothing to ping here. The check is whether the written work is complete and correct:

| Item | Question | Done looks like |
|------|----------|-----------------|
| Design document | Is the target configuration unambiguous? | Device list, addresses, and exact intended config |
| RESTCONF calls | Are the method, path, headers and body all there? | Four calls with expected status codes |
| Python script | Would it run, and does it handle errors? | Uses `raise_for_status`, timeouts, no hardcoded secrets |
| Ansible playbook | Is it idempotent and templated? | Inventory plus playbook plus Jinja2 template |
| Comparison table | Can you defend each row? | Five approaches, with trade-offs and requirements |
| Packet Tracer note | Is the limitation stated plainly? | One paragraph saying what it cannot do, and what you did instead |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| A script cannot reach a device | No management route, or HTTPS/SSH not enabled on the device | Ping the management address from the host; check the device's HTTP secure server setting |
| 401 from RESTCONF | Wrong credentials or missing Authorization header | Print the response body, not just the code |
| 404 from RESTCONF | Wrong YANG path, often a missing module prefix | Check the model for the exact container names |
| Ansible task reports changed every run | Task is not idempotent, or it uses raw CLI commands for configuration | Switch to a declarative module like `ios_vlans` |
| Secrets in the script | Credentials typed into the file | Use environment variables or Ansible Vault |
| Nothing works in Packet Tracer | Expected: PT has no programmable interface | Say so in the document and use a real device or VM |

## Files

| File | What it is |
|------|------------|
| `12-automation-rest.pkt` | The topology file for the design: the network your automation would target. This is a diagram, not a working programmable lab. |
| `screenshot.png` | One screenshot of the Python script's output (or the Ansible run) from whatever environment you ran it in, clearly labelled with where it ran. |
| `configs/` | The written work: `design.md`, `restconf-calls.md`, `check_interfaces.py`, `playbook.yml`, `inventory.ini`, `vlan.j2`. |

Both files are added to this folder once the lab is written up. Until then the steps above are enough to produce it.

## Author

Eng/Ahmed Atef
