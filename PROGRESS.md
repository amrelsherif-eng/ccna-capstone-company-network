# Progress

The build runs in twelve phases, in the order of the build book in `docs/build-book/`. A box is ticked when that phase is finished on the Packet Tracer file and its verification passes. Phases 1 to 7 were done on 2026-12-26 and phases 8 to 11 on 2026-12-27. Phase 12 is optional and has not been run; the logs are `docs/build-log/phase-1-2.md`, `docs/build-log/phase-3.md`, `docs/build-log/phase-4-5.md`, `docs/build-log/phase-6.md`, `docs/build-log/phase-7.md`, `docs/build-log/phase-8.md`, `docs/build-log/phase-9-10.md` and `docs/build-log/phase-11.md`.

## Phases

- [x] Phase 1: workspace, devices, modules, power and cabling
- [x] Phase 2: basic settings on all nine network devices
- [x] Phase 3: VLANs, EtherChannels, trunks, access ports, PortFast and switch management
- [x] Phase 4: inter-VLAN routing on Cairo-R2 and Alex-R1 (router-on-a-stick)
- [x] Phase 5: WAN point-to-point links and loopback interfaces
- [x] Phase 6: OSPF area 0, the default route and NAT overload
- [x] Phase 7: the central server, DHCP, DNS, HTTP, the relays and the wired PCs
- [x] Phase 8: the two wireless controllers, the six access points and the six laptops
- [x] Phase 9: IPv6 on VLAN 10, OSPFv3 and SLAAC
- [x] Phase 10: port security on one PC port, and every unused port shut
- [x] Phase 11: the final acceptance test
- [ ] Phase 12: optional fault drill on a copy

## The ten requirements

- [x] 1. Basic settings on all routers and switches ([proof](screenshots/phase-11/11.11-ssh-works-telnet-refused.jpg))
- [x] 2. VLAN 10 and VLAN 20 in the main branch, trunk to the router, inter-VLAN routing, three PCs in each VLAN ([proof](screenshots/phase-11/11.1-inter-vlan-ping-from-pc-c1.jpg))
- [x] 3. EtherChannel between the main-branch switches, PortFast on the PC ports ([proof](screenshots/phase-11/11.8-etherchannel-and-trunks-on-sw-c1.jpg))
- [x] 4. DHCP for PCs and laptops ([proof](screenshots/phase-11/11.6-lap-c1-address-and-ping.jpg))
- [x] 5. DNS and HTTP on the server, the site opens by name ([proof](screenshots/phase-11/11.5-site-by-name-on-pc-a1.jpg))
- [x] 6. A WLC per branch with every AP joined, WPA2 SSID, one laptop per AP ([proof](screenshots/phase-08/8.20-four-aps-registered-on-wlc-cairo.jpg))
- [x] 7. IPv6 on VLAN 10 with SLAAC and a ping that proves it ([proof](screenshots/phase-11/11.2-and-11.10-ipv6-and-ipv4-ping-cairo-to-alexandria.jpg))
- [x] 8. OSPF between the three routers with loopback router-ids ([proof](screenshots/phase-11/11.7-ospf-neighbours-and-routes-on-cairo-r2.jpg))
- [x] 9. Default route on the edge router, carried to the others by OSPF ([proof](screenshots/phase-11/11.4-nat-translations-on-cairo-r1.jpg))
- [x] 10. Port security on one PC port, every unused port shut ([proof](screenshots/phase-11/11.9-port-security-on-sw-c2.jpg))

The checks and their results are in `docs/build-log/phase-8.md`, `docs/build-log/phase-9-10.md` and `docs/build-log/phase-11.md`.

## How a box gets ticked

A phase is ticked when its last step in the build book passes on the file that gets committed for it, and the file is in `packet-tracer/`. A requirement is ticked when the check listed for it in the build book's appendix B passes on the final file, with a screenshot in `screenshots/` named after the step it proves.
