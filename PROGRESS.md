# Progress

The build runs in twelve phases, in the order of the build book in `docs/build-book/`. A box is ticked when that phase is finished on the Packet Tracer file and its verification passes. Phases 1 to 7 are done as of 2026-12-26; the logs are `docs/build-log/phase-1-2.md`, `docs/build-log/phase-3.md`, `docs/build-log/phase-4-5.md`, `docs/build-log/phase-6.md` and `docs/build-log/phase-7.md`.

## Phases

- [x] Phase 1: workspace, devices, modules, power and cabling
- [x] Phase 2: basic settings on all nine network devices
- [x] Phase 3: VLANs, EtherChannels, trunks, access ports, PortFast and switch management
- [x] Phase 4: inter-VLAN routing on Cairo-R2 and Alex-R1 (router-on-a-stick)
- [x] Phase 5: WAN point-to-point links and loopback interfaces
- [x] Phase 6: OSPF area 0, the default route and NAT overload
- [x] Phase 7: the central server, DHCP, DNS, HTTP, the relays and the wired PCs
- [ ] Phase 8: the two wireless controllers, the six access points and the six laptops
- [ ] Phase 9: IPv6 on VLAN 10, OSPFv3 and SLAAC
- [ ] Phase 10: port security on one PC port, and every unused port shut
- [ ] Phase 11: the final acceptance test
- [ ] Phase 12: optional fault drill on a copy

## The ten requirements

- [ ] 1. Basic settings on all routers and switches (the settings are in place as of the Phase 2 file; the box waits for the appendix B check on the final file)
- [ ] 2. VLAN 10 and VLAN 20 in the main branch, trunk to the router, inter-VLAN routing, three PCs in each VLAN (the VLANs, trunk, access ports and both routers' subinterfaces are in place as of the Phase 4 file, and as of the Phase 7 file the PCs hold addresses and a Cairo PC in VLAN 10 reaches a Cairo PC in VLAN 20; the check runs on the final file)
- [ ] 3. EtherChannel between the main-branch switches, PortFast on the PC ports (in place as of the Phase 3 file; the box waits for the appendix B check on the final file)
- [ ] 4. DHCP for PCs and laptops (the ten wired PCs hold correct leases as of the Phase 7 file; the laptops wait for Phase 8, and the box waits for the appendix B check)
- [ ] 5. DNS and HTTP on the server, the site opens by name (in place as of the Phase 7 file, opened by name from both branches; the box waits for the appendix B check)
- [ ] 6. A WLC per branch with every AP joined, WPA2 SSID, one laptop per AP
- [ ] 7. IPv6 on VLAN 10 with SLAAC and a ping that proves it
- [ ] 8. OSPF between the three routers with loopback router-ids (in place as of the Phase 6 file; the box waits for the appendix B check on the final file)
- [ ] 9. Default route on the edge router, carried to the others by OSPF (in place as of the Phase 6 file, and a PC reached 8.8.8.8 through NAT overload in Phase 7; the box waits for the appendix B check)
- [ ] 10. Port security on one PC port, every unused port shut

## How a box gets ticked

A phase is ticked when its last step in the build book passes on the file that gets committed for it, and the file is in `packet-tracer/`. A requirement is ticked when the check listed for it in the build book's appendix B passes on the final file, with a screenshot in `screenshots/` named after the requirement it proves.
