# Scenario: Zabbix Monitoring

The branch office from the first scenario, three weeks after handover, when the customer asks the question every network engineer eventually hears: "how do you know it is up?"

**This one is not a Packet Tracer lab.** It runs outside Packet Tracer: a Linux VM running Zabbix, and the Cisco devices emulated in GNS3 or EVE-NG, or real gear on a desk. There is no `.pkt` file in this folder and there will not be one.

Scenario brief. The Zabbix side is written against Zabbix 7.0 LTS, which is a long-term support release; 8.0 LTS and 6.0 LTS use the same concepts with different package versions and a slightly different menu layout.

## The customer

The same logistics branch from the branch office scenario. The network works. The problem is that nobody can say whether it is working right now, and the last outage was reported by a driver who could not print a delivery note.

> Last time the internet died at nine in the morning and we found out at eleven. I want to see it before the staff do. And I want to be able to show my boss a graph that proves the link has been up all month.

The customer is a stand-in for a scenario, not a real engagement. The installation, the configuration and the alerts are real work.

## Why this is the strongest of the four

Of the four portfolio scenarios, this is the one to put at the top of a CV. The other three prove you can configure Cisco devices from a design. This one proves you can operate a network: install a server, turn on the management protocol on the devices, model the network in a monitoring system, decide what counts as a problem, and get told about it before the customer notices.

Configuration work is what a CCNA gets you. Operations work is what a job gets you, and most candidates at this level cannot show it. An interviewer who sees a dashboard with a real problem on it, and hears you explain why you chose that trigger threshold, learns more about how you will behave at 3 a.m. than from any list of protocols.

It also joins the two halves of the job you are going for: the Cisco side (SNMP on IOS) and the Linux side (a server, a database, a web frontend, a service that has to survive a reboot). That combination is exactly what "network engineer and system administrator" means in a small company.

## What this lab covers

Four Cisco devices and two Linux hosts, monitored from one Zabbix server: SNMP v2c enabled on the routers and switches with a read-only community restricted to the monitoring server's address, hosts added with the right templates, a handful of triggers that fire for real reasons, and one dashboard a manager can read in five seconds.

The point is not collecting data. Zabbix will collect thousands of items from a switch the moment you add it. The point is the decisions: which interfaces matter, what "down" means for a port that is supposed to be unused, how long a condition should hold before it is an incident, and who gets woken up.

There is also a section on what the monitoring does not cover, because a dashboard that shows green while a VLAN is broken is worse than no dashboard at all.

## Learning goals

- Install a Zabbix server and frontend on a Linux VM and keep it running after a reboot.
- Enable SNMP v2c on Cisco IOS, restricted so only the monitoring server can read it.
- Add hosts with SNMP and ICMP interfaces and the right templates, and explain what each template brings.
- Create triggers that fire for a real reason, and prove each one by breaking the thing it watches.
- Build a dashboard that answers "is the branch healthy?" without a single click.
- Say what the monitoring does not see, and why an SNMP check is not a service check.
- Know why v2c is what the customer asked for and why v3 with authPriv is what you would deploy today.

## Devices to place

| Role | Model | Qty | Notes |
|------|-------|-----|-------|
| Monitoring server | Ubuntu Server 24.04 LTS VM (2 vCPU, 4 GB RAM, 40 GB disk) | 1 | Zabbix server, frontend, MySQL or PostgreSQL, Apache. |
| Branch edge router | Router **2911** | 1 | In GNS3 or EVE-NG, or real hardware. SNMP v2c. |
| Head office router | Router **2911** | 1 | Monitored across the private circuit, to prove remote checks work. |
| Floor switch | Switch **2960-24TT** | 1 | SNMP v2c, with one port deliberately unused. |
| Server room switch | Switch **2960-24TT** | 1 | SNMP v2c. |
| Application host | Second VM, any small Linux | 1 | Runs the Zabbix agent, so the lab covers both SNMP and agent monitoring. |

The Cisco models are named because that is what the configs target. If you have real gear, a 2960X and a 2911 will both work; the commands are the same ones this repo uses everywhere else.

## Topology

```
   +-------------------------+          +---------------------------+
   |  Zabbix server VM       |          |  R-BR1 (branch edge)      |
   |  10.20.99.50            |          |  10.20.99.1               |
   |  SNMP polling + ICMP    |          |                           |
   +-------------------------+          +---------------------------+
              |  management VLAN 99
       +------+------+-----------------------+
       |             |                       |
   SW1 .21        SW2 .22              R-HQ 10.255.0.2
   (floor)        (server room)        (head office, over the
       |                                  private circuit)
   APP-VM .60 (Zabbix agent)
```

| From | To | What it is |
|------|----|------------|
| Zabbix VM | SW1, SW2 | SNMP UDP 161 and ICMP, management VLAN 99 |
| Zabbix VM | R-BR1 | SNMP UDP 161 and ICMP, management VLAN 99 |
| Zabbix VM | R-HQ | SNMP and ICMP across the private circuit to 10.255.0.2 |
| Zabbix VM | APP-VM | Zabbix agent, TCP 10050 |
| Zabbix VM | internet (optional) | Package installation, and email delivery for alerts |

There is no cabling table here because there is no cabling: this is a VM and emulated or real devices on one management segment. What replaces it is the firewall and routing question, which is the real work: the monitoring server must be able to reach UDP 161 on every device, and every device must be able to send SNMP traps back to it.

## Addressing plan

| Device | Address | Monitored by |
|--------|---------|--------------|
| Zabbix server VM | 10.20.99.50/24 | Itself, with the Zabbix agent |
| R-BR1 | 10.20.99.1/24 (G0/0.99) | SNMP v2c + ICMP |
| SW1 | 10.20.99.21/24 (Vlan99) | SNMP v2c + ICMP |
| SW2 | 10.20.99.22/24 (Vlan99) | SNMP v2c + ICMP |
| R-HQ | 10.255.0.2/30, plus 10.10.0.1/24 | SNMP v2c + ICMP over the private circuit |
| APP-VM | 10.20.99.60/24 | Zabbix agent |

| Setting | Value |
|---------|-------|
| SNMP version | v2c |
| Community | `RO-COMMUNITY` (a placeholder, see below) |
| Allowed source | 10.20.99.50 only |
| SNMP port | 161/UDP |
| Trap destination | 10.20.99.50, 162/UDP |
| Zabbix server name | `zbx-branch` |

`RO-COMMUNITY` is a placeholder and it stays one. On real gear the community is a long random string, it lives in the password manager rather than in a text file, and it never gets committed. The `snmp/` folder in this lab uses the same placeholder for exactly that reason: a public repo is the last place a working community string should appear.

## Key commands and concepts to practise

SNMP v2c on IOS, with an access list so only the monitoring server can read it:

```
R-BR1(config)# access-list 20 permit 10.20.99.50
R-BR1(config)# snmp-server community RO-COMMUNITY ro 20
R-BR1(config)# snmp-server location "Branch - server room rack 1"
R-BR1(config)# snmp-server contact "noc@example.com"
R-BR1(config)# snmp-server ifindex persist
R-BR1(config)# snmp-server enable traps snmp authentication linkdown linkup coldstart
R-BR1(config)# snmp-server host 10.20.99.50 version 2c RO-COMMUNITY
```

The access list on the community is the part people skip. Without it the community works from anywhere, which turns a read-only community into a read-only community for the whole internet the day the management VLAN is exposed. `snmp-server ifindex persist` is the other one worth knowing: without it, interface indexes change after a reload and your graphs quietly start showing the wrong port.

Verification from the Zabbix VM, before touching the frontend:

```
snmpwalk -v2c -c RO-COMMUNITY 10.20.99.1 1.3.6.1.2.1.1.1
snmpwalk -v2c -c RO-COMMUNITY 10.20.99.1 1.3.6.1.2.1.2.2.1.2
snmpget -v2c -c RO-COMMUNITY 10.20.99.1 1.3.6.1.2.1.1.3.0
```

If `snmpwalk` does not answer, the problem is on the device or the network, and no amount of frontend configuration will fix it. That order matters: prove SNMP with a command-line tool first, then add the host in Zabbix.

Zabbix server installation, in outline:

```
# on the VM, as root
# add the Zabbix repository package for your Ubuntu release (the exact file
# name for your release is on zabbix.com/download)
dpkg -i zabbix-release_*.deb
apt update
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf \
            zabbix-sql-scripts zabbix-agent
# create the database and load the schema, then set DBPassword in
# /etc/zabbix/zabbix_server.conf
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
```

The frontend is then at `http://10.20.99.50/zabbix`. The install wizard, the database schema import and the `DBPassword` line are the three places this goes wrong; the common-problems table covers each.

Hosts and templates, in the frontend:

- R-BR1, SW1, SW2: template **Cisco IOS by SNMP**, with an SNMP interface on 161 and an ICMP interface.
- R-HQ: same template, reached over the private circuit.
- APP-VM: template **Linux by Zabbix agent**.
- The SNMP templates read the community from a macro, so it is set once per host rather than edited into every item. Check the macro name in the template you linked and set it there.

Triggers that must actually fire, each with the test that proves it:

| Trigger | What it watches | How to make it fire |
|---------|-----------------|---------------------|
| Interface GigabitEthernet0/1 link down | The uplink that matters | `shutdown` the interface on the device |
| Unavailable by ICMP ping | The device being reachable at all | Shut the router's management subinterface |
| No SNMP data | SNMP polling failing while ICMP still answers | Remove the community, or block UDP 161 |
| High ICMP ping loss | A degrading circuit | On a lab link, add delay or drop with the emulator's link controls |
| Interface utilisation above 80% | A saturated uplink | Generate traffic across the link |
| No data for 10 minutes on a critical item | Silent collection failure | Stop the Zabbix server for 10 minutes, or disable the item |

The last one is the trigger most beginners leave out, and it is the one that catches the failure that matters: a monitoring system that stops collecting looks exactly like a network with nothing wrong.

Dashboard, one screen:

- **Problems** widget, showing current problems for the branch host group.
- **Graph** widget, interface traffic on the branch uplink for the last 24 hours.
- **Top hosts** widget, by CPU on the two routers.
- **Item value** widget, device uptime, so a reload is visible at a glance.

One screen, four widgets, and someone who has never seen Zabbix can answer "is the branch healthy?" in five seconds. That is the design goal, and it is worth saying out loud in an interview.

## Build steps

### 1. Build the VM

Install Ubuntu Server, give it a static address on the management VLAN, set the hostname to `zbx-branch`, and take a snapshot before installing anything. The snapshot is the difference between a bad afternoon and starting over.

### 2. Install the Zabbix server and frontend

Add the repository, install the server, frontend, Apache configuration and SQL scripts, create the database, import the schema, set `DBPassword`, and start the services. Then reboot the VM and confirm all three services come back by themselves. A monitoring server that needs a manual start after a power cut is not a monitoring server.

### 3. Enable SNMP on the devices

Apply the SNMP configuration to R-BR1, R-HQ, SW1 and SW2 with the access list in place. Prove each one from the VM with `snmpwalk` before going near the frontend. Record the sysObjectID and sysDescr of each device: they are what tells you the device is what you think it is.

### 4. Add the hosts

Add the four Cisco devices with SNMP and ICMP interfaces and the Cisco IOS template, and the application VM with the agent template. Set the community macro per host. Wait for the first collection cycle and confirm items are arriving with a recent "last check" time rather than "never".

### 5. Add the triggers

Work through the trigger table. For each one, break the thing it watches and confirm the problem appears in Monitoring, then restore it and confirm the problem resolves. A trigger you have not seen fire is a trigger you do not know works.

### 6. Notifications

Configure an email media type, attach it to a user, and create an action that sends on a problem and on a recovery. Then test it by shutting an interface. The recovery message matters as much as the alert: an alerting system that only tells you when things break trains people to ignore it.

### 7. The dashboard

Build the four-widget dashboard, set it as the default for the branch host group, and screenshot it while a problem is firing. A dashboard screenshot with nothing on it proves nothing.

### 8. Write down what it does not see

Add a short section to your notes: this monitoring proves the devices are reachable, the interfaces are up, and the counters are moving. It does not prove a user can log in, a DHCP pool has addresses left, or a VLAN is passing traffic. Those need service checks, log checks or a real user check. Knowing the boundary is the difference between monitoring and hoping.

## Verification

| Check | Command or screen | Healthy sign |
|-------|-------------------|--------------|
| SNMP answers from the device | `snmpwalk -v2c -c RO-COMMUNITY <device> 1.3.6.1.2.1.1` | System description and uptime returned |
| SNMP is restricted | `snmpwalk` from a host that is not 10.20.99.50 | Times out |
| Traps reach the server | `snmp-server host` configured, then shut a port | Trap arrives; interface problem appears in Zabbix |
| Hosts are collecting | Data collection > Hosts, "Last check" column | Recent times on every host |
| Triggers fire | Break the watched thing | Problem appears, then resolves on restore |
| Notifications arrive | Email inbox after a test failure | One problem mail and one recovery mail |
| Survives a reboot | `reboot` the VM, then check services | Server, agent and Apache all active |
| Dashboard reads at a glance | The dashboard screen | Four widgets, current state visible without clicking |

## Common problems

| Symptom | Usual cause | How to prove it |
|---------|-------------|-----------------|
| Frontend shows a database error | Schema not imported, or `DBPassword` wrong | `systemctl status zabbix-server`; check `zabbix_server.log` |
| Host added, items stay at "never" | SNMP blocked, wrong community, or wrong interface address | `snmpwalk` from the VM to that exact address |
| SNMP works by hand but not in Zabbix | The template macro still has the default community | Compare the macro value with what `snmpwalk` used |
| Interface graphs show the wrong port | `snmp-server ifindex persist` missing, and the device reloaded | Compare `snmpwalk ... 1.3.6.1.2.1.2.2.1.2` with the graph labels |
| Traps never arrive | No `snmp-server host`, UDP 162 blocked, or the trap source address is not routed back | `snmp-server host` config; check the device's trap counters |
| Every device shows as down | The server's own network or DNS is broken | Ping from the VM; check the server's default gateway |
| Alerts fire for ports that are meant to be unused | Trigger on the wrong interfaces | Set the trigger to the uplinks only, or add the unused ports to a maintenance window |
| No recovery email | Action configured for problems only | Add the recovery operation to the action |
| Server does not start after reboot | Services not enabled | `systemctl is-enabled zabbix-server zabbix-agent apache2` |

## Files

| File | What it is |
|------|------------|
| `zabbix-setup.md` | The VM specification, the exact package versions installed, the database name and the service list, written down so the build can be repeated. |
| `snmp/` | Device SNMP configuration as plain text (`R-BR1.txt`, `R-HQ.txt`, `SW1.txt`, `SW2.txt`), with the community left as the placeholder. |
| `dashboard-export.yaml` | The dashboard exported from the frontend (Dashboards > Export), so the layout can be imported into another Zabbix. |
| `triggers.md` | The trigger table filled in with your own tests: what you broke, what fired, how long it took, how it resolved. |
| `screenshot.png` | One screenshot of the dashboard with a real problem firing and the interface graph beside it. |
| `notes-limits.md` | What this monitoring does not cover, in your own words. |

There is no `.pkt` file in this folder, on purpose. The build is a VM plus emulated or real Cisco devices, and the deliverable is the running system and the evidence that it alerted, not a topology file.

## Author

Eng/Ahmed Atef
