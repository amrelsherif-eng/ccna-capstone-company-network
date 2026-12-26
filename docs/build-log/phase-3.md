# Build log: Phase 3

Dated 2026-12-26. What was built, on which file, and how it was checked.

## Phase 3: VLANs, EtherChannels, trunks, access ports, PortFast and switch management

Finished in `packet-tracer/Company-Phase3.pkt`, on SW-C1, SW-C2, SW-C3, SW-A1 and SW-A2.

**VLANs:** VLAN 10 Management and VLAN 20 Employees exist and are active on all five switches.

**EtherChannels, all up:**

| Channel | Ends | Member ports | State |
|---|---|---|---|
| Po1 | SW-C1 to SW-C2 | Fa0/1-2 | (SU), both members (P) |
| Po2 | SW-C1 to SW-C3 | Fa0/1-2 | (SU), both members (P) |
| Po3 | SW-A1 to SW-A2 | Fa0/1-2 | (SU), both members (P) |

**Trunks:**

| Port | Toward | Native VLAN | Allowed |
|---|---|---|---|
| SW-C1 G0/1 | Cairo-R2 G0/0 | 1 | 10, 20 |
| SW-A1 G0/1 | Alex-R1 G0/0 | 1 | 10, 20 |
| SW-C1 Fa0/11 | WLC-Cairo | 10 | all |
| SW-A1 Fa0/11 | WLC-Alex | 10 | all |

**Access ports:**

| Switch | Ports | VLAN | What sits on them | PortFast |
|---|---|---|---|---|
| SW-C1 | Fa0/10 | 10 | Server | no |
| SW-C1 | Fa0/21-22 | 10 | AP-C1, AP-C2 | no |
| SW-C2 | Fa0/6-8 | 20 | PC-C4, PC-C5, PC-C6 | yes |
| SW-C3 | Fa0/6-8 | 10 | PC-C1, PC-C2, PC-C3 | yes |
| SW-C3 | Fa0/21-22 | 10 | AP-C3, AP-C4 | no |
| SW-A1 | Fa0/6-7 | 10 | PC-A1, PC-A2 | yes |
| SW-A1 | Fa0/21 | 10 | AP-A1 | no |
| SW-A2 | Fa0/6-7 | 20 | PC-A3, PC-A4 | yes |
| SW-A2 | Fa0/21 | 10 | AP-A2 | no |

**Management SVIs:**

| Switch | Address | Default gateway |
|---|---|---|
| SW-C1 | 192.168.10.11/24 | 192.168.10.1 |
| SW-C2 | 192.168.10.12/24 | 192.168.10.1 |
| SW-C3 | 192.168.10.13/24 | 192.168.10.1 |
| SW-A1 | 192.168.110.11/24 | 192.168.110.1 |
| SW-A2 | 192.168.110.12/24 | 192.168.110.1 |

**Checked on each switch's own CLI:** `show vlan brief` lists both VLANs as active, `show etherchannel summary` shows Po1, Po2 and Po3 in use with both members bundled, `show interfaces trunk` lists the four trunks above with their native VLAN and allowed list, and `show ip interface brief` shows all five management SVIs up with the addresses above.

**One link reads down, on purpose:** SW-C1 G0/1 shows Operational Mode down because Cairo-R2 G0/0 is still administratively shut. The trunk is configured on the switch side and nothing is broken; Phase 4 brings the router side up.

## What this does not claim

Phase 3 finishes the switching half of requirement 2 and the whole of requirement 3's configuration. Requirement 2 stays open because inter-VLAN routing is Phase 4 and the PCs only get addresses in Phase 7. Requirement 3's EtherChannel and PortFast are in place on this file, and its box waits for the appendix B check on the final file, the same way requirement 1's does. Requirements 4 to 10 are untouched. Nothing here was measured on hardware; this is the Packet Tracer build.
