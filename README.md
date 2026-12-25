# Company network: a two-branch enterprise build in Cisco Packet Tracer

Company is a two-branch business network built from scratch in Cisco Packet Tracer: a main branch in Cairo, a second branch in Alexandria, three routers tying the two together, and one simulated internet connection hanging off the Cairo edge. This repository is the working record of that build. The network is being configured right now, phase by phase, so the requirements table below says what the design proves and where each item stands today, not a finished result.

The design is fixed before the first cable is placed: addresses, VLANs, ports and passwords all come from one written specification, and the build follows a numbered book of steps that anyone can repeat on their own Packet Tracer. Both documents are in this repository.

## What it demonstrates

- **VLANs and trunking** on five switches: VLAN 10 Management and VLAN 20 Employees, with 802.1Q trunks to the routers.
- **EtherChannel** between switches, LACP, with matching channel groups on both ends.
- **Router-on-a-stick** inter-VLAN routing on two branch routers.
- **DHCP with relay** from one central server for four subnets across both branches.
- **DNS and HTTP** on that server, so the company site opens by name, never by address.
- **Wireless with a controller**: two WLCs, six lightweight access points, one SSID with WPA2, each laptop on a different AP.
- **IPv6** on the management VLAN with SLAAC and OSPFv3.
- **OSPF** area 0 between the three branch routers, router-ids taken from loopbacks.
- **NAT overload** to a simulated internet, with the default route carried by OSPF.
- **Port security** on an employee port, and every unused port administratively shut.

## Device inventory

| Device | Packet Tracer model | Count | Role |
|---|---|---|---|
| Cairo-R1 | 2911 | 1 | Cairo edge router: the only internet link, NAT, default route |
| Cairo-R2 | 2911 | 1 | Cairo branch router: inter-VLAN routing for both Cairo VLANs |
| Alex-R1 | 2911 | 1 | Alexandria branch router: inter-VLAN routing for both Alexandria VLANs |
| ISP | 2911 | 1 | Simulated internet, loopback 8.8.8.8/32 |
| SW-C1, SW-C2, SW-C3 | 2960-24TT | 3 | Cairo distribution and two access switches |
| SW-A1, SW-A2 | 2960-24TT | 2 | Alexandria distribution and access switch |
| WLC-Cairo, WLC-Alex | WLC 2504 | 2 | One wireless controller per branch |
| AP-C1 to AP-C4, AP-A1, AP-A2 | LAP-PT | 6 | Lightweight access points, four in Cairo, two in Alexandria |
| Server | Server-PT | 1 | DHCP, DNS and HTTP for the whole company |
| PC-C1 to PC-C6, PC-A1 to PC-A4 | PC-PT | 10 | Wired PCs: three per VLAN in Cairo, two per VLAN in Alexandria |
| LAP-C1 to LAP-C4, LAP-A1, LAP-A2 | Laptop-PT | 6 | Wireless laptops, one per access point |

Totals: 4 routers, 5 switches, 2 controllers, 6 access points, 1 server, 10 PCs, 6 laptops.

## Topology

The three branch routers form a chain, **Cairo-R1 — Cairo-R2 — Alex-R1**, over /30 point-to-point links. Cairo-R1 is the only door out, to an ISP router that stands in for the internet with a loopback of 8.8.8.8/32.

Each branch has its own router, its own switches, its own controller and its own access points. The whole company fits inside 192.168.0.0/16: the third octet carries the site and the VLAN (Cairo 10 and 20, Alexandria 110 and 120), the WAN links live in 192.168.250.0/24, and the loopbacks in 192.168.255.0/24. VLAN segments are /24, point-to-point links /30, loopbacks /32.

Cairo VLAN 10 is 192.168.10.0/24 and VLAN 20 is 192.168.20.0/24; Alexandria VLAN 10 is 192.168.110.0/24 and VLAN 20 is 192.168.120.0/24. The server, both controllers, both switches per branch and the access points sit on VLAN 10; employee PCs and every laptop sit on VLAN 20. IPv6 is on VLAN 10 only, 2001:db8:10::/64 in Cairo and 2001:db8:110::/64 in Alexandria.

## The ten requirements

| # | Requirement | Status |
|---|---|---|
| 1 | Basic settings on all routers and switches: hostnames, enable secret, console password, banner, SSH only on VTY, local user, domain name and RSA key | in progress |
| 2 | VLAN 10 and VLAN 20 in the main branch, trunk to the router, inter-VLAN routing, three PCs in each VLAN | in progress |
| 3 | Switches in the main branch joined by EtherChannel, PortFast on the PC ports | in progress |
| 4 | PCs and laptops get their addresses automatically by DHCP | in progress |
| 5 | DNS and HTTP on the server; the website opens by name, not by address | in progress |
| 6 | A WLC in each branch, every AP joined to it, the SSID with WPA2, one laptop per AP, APs working from the controller and not standalone | in progress |
| 7 | IPv6 on VLAN 10: router subinterface, IPv6 routing, PCs by SLAAC, proved with ping | in progress |
| 8 | OSPF between the three routers, loopback as router-id | in progress |
| 9 | One main-branch router connects to the internet, carries the default route, and passes it to the other routers through OSPF | in progress |
| 10 | Port security on one PC port, and every unused port shut down | in progress |

Every row reads *in progress* because that is where the build is. Each one moves to *done* only when its own verification passes on the finished file, and the evidence for it is a screenshot in `screenshots/`.

## Repository layout

| Path | What is in it |
|---|---|
| `README.md` | This page |
| `PROGRESS.md` | The twelve build phases and the ten requirements as a checklist |
| `docs/design/` | The design specification, English and Arabic, and the project description the design is built from |
| `docs/build-book/` | The numbered build book, 208 steps over 12 phases, English and Arabic, with its markdown sources |
| `packet-tracer/` | The Packet Tracer files, one per phase, named by the phase they finish |
| `screenshots/` | The proof for each requirement, one folder per phase |

## The two documents

`docs/design/` holds the design: what the network must contain, every address, every port, every password, and the ten graded requirements with what counts as finished for each one.

`docs/build-book/` holds the build itself: 208 numbered steps, numbered Phase.Step so a step can be quoted as "3.4" and found again, each with the device, the exact commands or GUI path, and what you should see afterwards. A step that deserves a picture is marked for a screenshot. Three appendices sit at the end: a full per-device configuration block for all nine network devices, a ten-requirement checklist, and a troubleshooting table.

The English and Arabic editions carry the same content; the Arabic edition is right to left and keeps every technical term in Latin script.

## Opening the Packet Tracer file

You need **Cisco Packet Tracer 8.x**. Open the newest `packet-tracer/Company-Phase*.pkt`, or `Company-CCNA-Final.pkt` when the build is complete.

The `.pkt` files are not in the repository yet. The build is in progress and each file is committed when its phase is finished, so the folder holds the naming convention and nothing else for now.

## What is not here yet

This is a build in progress, and the repository says so rather than pretending otherwise:

- No `.pkt` file is committed yet, so nothing here can be opened and run today.
- No screenshot is committed yet, so no requirement is claimed as done.
- The requirement table, the checklist in `PROGRESS.md` and the phase list are the record of what has been verified, not a plan of what will be claimed later.
