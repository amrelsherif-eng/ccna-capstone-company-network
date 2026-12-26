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
| 1 | Basic settings on all routers and switches: hostnames, enable secret, console password, banner, SSH only on VTY, local user, domain name and RSA key | settings in place, check pending |
| 2 | VLAN 10 and VLAN 20 in the main branch, trunk to the router, inter-VLAN routing, three PCs in each VLAN | in place: three PCs per Cairo VLAN on DHCP leases, and a VLAN 10 PC reaches a VLAN 20 PC; check pending |
| 3 | Switches in the main branch joined by EtherChannel, PortFast on the PC ports | in place, check pending |
| 4 | PCs and laptops get their addresses automatically by DHCP | all ten wired PCs on correct leases; the laptops wait for Phase 8 |
| 5 | DNS and HTTP on the server; the website opens by name, not by address | in place, opened by name from both branches; check pending |
| 6 | A WLC in each branch, every AP joined to it, the SSID with WPA2, one laptop per AP, APs working from the controller and not standalone | in progress |
| 7 | IPv6 on VLAN 10: router subinterface, IPv6 routing, PCs by SLAAC, proved with ping | in progress |
| 8 | OSPF between the three routers, loopback as router-id | in place, check pending |
| 9 | One main-branch router connects to the internet, carries the default route, and passes it to the other routers through OSPF | in place, and a PC reached 8.8.8.8 through NAT overload; check pending |
| 10 | Port security on one PC port, and every unused port shut down | in progress |

Every row is still open because that is where the build is. Requirement 1's settings are in place on the Phase 2 file, requirement 3's EtherChannel and PortFast on the Phase 3 file, requirements 8 and 9's routing on the Phase 6 file, and requirements 2, 4 and 5's services on the Phase 7 file, where the PCs took DHCP leases and NAT carried a ping to 8.8.8.8. Each row moves to *done* when its own check passes on the final file. Each row moves to *done* only when its own verification passes on the finished file, and the evidence for it is a screenshot in `screenshots/`.

## Repository layout

| Path | What is in it |
|---|---|
| `README.md` | This page |
| `PROGRESS.md` | The twelve build phases and the ten requirements as a checklist |
| `docs/design/` | The design specification, English and Arabic, and the project description the design is built from |
| `docs/build-book/` | The numbered build book, 208 steps over 12 phases, English and Arabic, with its markdown sources |
| `packet-tracer/` | The Packet Tracer files, one per phase, named by the phase they finish |
| `screenshots/` | The proof for each requirement, one folder per phase |
| `docs/build-log/` | What was built in each phase, with the checks that were run |

## The two documents

`docs/design/` holds the design: what the network must contain, every address, every port, every password, and the ten graded requirements with what counts as finished for each one.

`docs/build-book/` holds the build itself: 208 numbered steps, numbered Phase.Step so a step can be quoted as "3.4" and found again, each with the device, the exact commands or GUI path, and what you should see afterwards. A step that deserves a picture is marked for a screenshot. Three appendices sit at the end: a full per-device configuration block for all nine network devices, a ten-requirement checklist, and a troubleshooting table.

The English and Arabic editions carry the same content; the Arabic edition is right to left and keeps every technical term in Latin script.

## Opening the Packet Tracer file

You need **Cisco Packet Tracer 8.x**. Open the newest `packet-tracer/Company-Phase*.pkt`, or `Company-CCNA-Final.pkt` when the build is complete.

The newest file today is `packet-tracer/Company-Phase7.pkt`: everything through OSPF and NAT, plus the server with DHCP, DNS and HTTP, the two relays, and all ten wired PCs holding leases. Each earlier file ends one phase sooner, so `Company-Phase1.pkt` holds the cabling alone and `Company-Phase6.pkt` everything except the server and the PCs. On this file the two controller ports are shut, for the reason in the troubleshooting notes below. What each file ends with, and how it was checked, is in `docs/build-log/`.

## Where the build stands

This is a build in progress, and the repository says so rather than pretending otherwise:

- Seven Packet Tracer files are committed, one per finished phase: `Company-Phase1.pkt` (cabling), `Company-Phase2.pkt` (base settings), `Company-Phase3.pkt` (the switching layer), `Company-Phase4.pkt` (router-on-a-stick), `Company-Phase5.pkt` (the WAN links and loopbacks), `Company-Phase6.pkt` (OSPF, the default route and NAT overload) and `Company-Phase7.pkt` (the server, DHCP, DNS, HTTP and the wired PCs). Open the seventh one.
- Six screenshots are committed: `screenshots/phase-01/topology-complete.jpg` for the finished cabling of Phase 1, and five in `screenshots/phase-07/` for the DHCP leases on three PCs and the site open by name from both branches.
- Phases 1 to 7 are ticked in `PROGRESS.md`, with the logs in `docs/build-log/phase-1-2.md`, `docs/build-log/phase-3.md`, `docs/build-log/phase-4-5.md`, `docs/build-log/phase-6.md` and `docs/build-log/phase-7.md`. The ten requirements stay unticked until each one's check passes on the final file; requirement 1's settings are in place on the Phase 2 file, requirement 3's on the Phase 3 file, requirements 8 and 9's on the Phase 6 file, and requirements 2, 4 and 5's services on the Phase 7 file.
- The requirement table, the checklist in `PROGRESS.md` and the phase list are the record of what has been verified, not a plan of what will be claimed later.

## Troubleshooting notes

**Both WLC-2504 controllers answered DHCP in VLAN 10.** Each controller sits on a trunk whose native VLAN is 10, and both were replying to DHCP broadcasts in VLAN 10 with 192.168.1.x addresses. A client that heard a controller before it heard the server took the wrong address, which is what broke VLAN 10 during Phase 7. The temporary fix is to shut the two controller ports, SW-C1 Fa0/11 and SW-A1 Fa0/11, and bring them back one at a time in Phase 8 as each controller is configured properly. On every file from Phase 7 until then, those two ports read disabled in `show interfaces status`; that is deliberate, not a broken link.

**The `@` character in the passwords.** On an Arabic keyboard layout the `@` is easy to mistype, and a mistyped password fails at the login rather than at the command that set it. Paste the passwords from the design document instead of typing them.
