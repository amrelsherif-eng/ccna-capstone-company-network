# Build log: Phase 6

Dated 2026-12-26. What was built, on which file, and how it was checked.

## Phase 6: OSPF area 0, the static default route and NAT overload

Finished in `packet-tracer/Company-Phase6.pkt`, on Cairo-R1, Cairo-R2 and Alex-R1.

**Cairo-R1, the edge:**

- Static default route 0.0.0.0/0 to 192.168.250.10, the ISP.
- G0/1 marked `ip nat inside` and G0/0 marked `ip nat outside`.
- `access-list 1 permit 192.168.0.0 0.0.255.255`, and `ip nat inside source list 1 interface g0/0 overload`.
- OSPF process 1, router-id 192.168.255.1, advertising 192.168.250.0/30 and its loopback, the loopback set passive, and `default-information originate`.

**Cairo-R2:**

- OSPF process 1, router-id 192.168.255.2.
- Advertising both WAN links, 192.168.10.0/24, 192.168.20.0/24 and its loopback.
- The two VLAN subinterfaces and the loopback set passive.

**Alex-R1:**

- OSPF process 1, router-id 192.168.255.3.
- Advertising the WAN link, 192.168.110.0/24, 192.168.120.0/24 and its loopback.
- The two VLAN subinterfaces and the loopback set passive.

**Checked on the routers' own CLI:**

- Cairo-R2 shows two neighbours in FULL state, 192.168.255.1 and 192.168.255.3.
- Cairo-R2 learned the Alexandria networks through OSPF, and a default route marked O*E2 pointing at 192.168.250.1.
- Alex-R1 shows one neighbour in FULL, Cairo-R2 at 192.168.250.5 with router-id 192.168.255.2, learned the Cairo VLAN networks, and holds the same default route through 192.168.250.5.

The three loopbacks from Phase 5 are what the router-ids come from, so the OSPF identities are stable regardless of which interface is up.

## What this does not claim

The routing side is verified by the neighbour states and the routing table. NAT overload is configured and the interface roles are set, but no translated traffic has been seen yet: the PCs have no addresses until Phase 7, so the first proof that NAT works comes then, from a translation entry after a PC reaches the ISP loopback. Requirement 8 and requirement 9 are therefore in place on this file, with their boxes waiting for the appendix B check on the final file, the same way requirements 1 and 3 are. Requirements 4 to 7 and 10 are untouched. Nothing here was measured on hardware; this is the Packet Tracer build.
