# Build log: Phase 7

Dated 2026-12-26. What was built, on which file, and how it was checked.

## Phase 7: the server, DHCP, DNS, HTTP, the relays and the wired PCs

Finished in `packet-tracer/Company-Phase7.pkt`.

**The server:** static address 192.168.10.10 on VLAN 10, with three services running.

| Service | What is set |
|---|---|
| DHCP | Four scopes, Cairo-VLAN10, Cairo-VLAN20, Alex-VLAN10 and Alex-VLAN20, each with its gateway, its DNS server and its start address. The default serverPool was edited to 192.168.10.101, gateway 192.168.10.1, DNS 192.168.10.10, 100 users |
| DNS | company.com and www.company.com both resolve to 192.168.10.10 |
| HTTP | On, serving the Company page |

**The relays:** `ip helper-address 192.168.10.10` on Cairo-R2 G0/0.20, and on Alex-R1 G0/0.10 and G0/0.20. Cairo VLAN 10 needs none, because the server sits in that VLAN.

**Addresses the ten PCs actually received:**

| PC | Address | PC | Address |
|---|---|---|---|
| PC-C1 | 192.168.10.104 | PC-C4 | 192.168.20.101 |
| PC-C2 | 192.168.10.105 | PC-C5 | 192.168.20.102 |
| PC-C3 | 192.168.10.106 | PC-C6 | 192.168.20.103 |
| PC-A1 | 192.168.110.101 | PC-A3 | 192.168.120.101 |
| PC-A2 | 192.168.110.102 | PC-A4 | 192.168.120.102 |

Every one of the ten came up on the right subnet for its VLAN, which is the proof that the scopes, the relays and the trunking all line up.

**Checked from the PCs themselves:**

- From PC-C1: ping 192.168.20.101 (a PC in the other Cairo VLAN) succeeded, so inter-VLAN routing works with real hosts.
- From PC-C1: ping 192.168.10.10 succeeded, so the server is reachable.
- From PC-C1: ping 8.8.8.8 succeeded. That is the first end-to-end proof through the edge: the packet left on the default route and came back through NAT overload, which until now was only configured, never exercised.
- The company page opened by name, not by address, from PC-C1 and from PC-A3, so DNS and HTTP work in both branches.

**Pictures**, in `screenshots/phase-07/`, named after the step each one proves:

| File | What it shows |
|---|---|
| `7.13-dhcp-address-on-pc-c3.jpg` | PC-C3 with 192.168.10.106, gateway 192.168.10.1, DNS 192.168.10.10, and "DHCP request successful" |
| `7.14-dhcp-address-on-pc-a1.jpg` | PC-A1 with 192.168.110.101 |
| `7.14-dhcp-address-on-pc-a2.jpg` | PC-A2 with 192.168.110.102 |
| `7.15-site-by-name-on-pc-c1.jpg` | The Company page open at `http://www.company.com` from PC-C1 |
| `7.15-site-by-name-on-pc-a3.jpg` | The same page from PC-A3 |

## The VLAN 10 DHCP problem, and what was done about it

Both WLC-2504 controllers sit on trunks whose native VLAN is 10, and they were answering DHCP broadcasts in VLAN 10 with 192.168.1.x addresses. A client that heard the controller first took a wrong address, which is what broke VLAN 10.

The temporary fix: SW-C1 Fa0/11 and SW-A1 Fa0/11 were shut down, which silences both controllers. They are being brought back one at a time in Phase 8, as each controller is configured properly. Until then the two controller ports are administratively down on this file and on every later file until Phase 8 restores them, so anyone reading `show interfaces status` should expect those two ports to read disabled.

## What this does not claim

Phase 7 puts requirements 4 and 5 in place: DHCP for every PC, and DNS with HTTP on the server. Their boxes still wait for the appendix B check on the final file, like requirements 1, 3, 8 and 9. Requirement 2 now has real hosts on both Cairo VLANs and a successful cross-VLAN ping, but it stays open until its own check runs on the finished file. The wireless side is untouched: no access point has joined a controller yet, and the two controller ports are shut, so requirement 6 waits for Phase 8. Requirement 10 is untouched. Nothing here was measured on hardware; this is the Packet Tracer build.
