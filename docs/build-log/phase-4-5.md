# Build log: Phase 4 and Phase 5

Dated 2026-12-26. What was built, on which file, and how it was checked.

## Phase 4: inter-VLAN routing on Cairo-R2 and Alex-R1

Finished in `packet-tracer/Company-Phase4.pkt`.

**Cairo-R2:**

| Interface | Encapsulation | Address | State |
|---|---|---|---|
| G0/0 | none, no address | the trunk to SW-C1 G0/1 | up/up |
| G0/0.10 | dot1q 10 | 192.168.10.1/24 | up/up, connected |
| G0/0.20 | dot1q 20 | 192.168.20.1/24 | up/up, connected |

**Alex-R1:**

| Interface | Encapsulation | Address | State |
|---|---|---|---|
| G0/0 | none, no address | the trunk to SW-A1 G0/1 | up/up |
| G0/0.10 | dot1q 10 | 192.168.110.1/24 | up/up, connected |
| G0/0.20 | dot1q 20 | 192.168.120.1/24 | up/up, connected |

**Checked on each router's own CLI:** `show ip interface brief` shows the physical interface up with no address and both subinterfaces up/up, and `show ip route connected` lists both VLAN networks on each router. This is the point where the trunk on SW-C1 G0/1 stops reading down, because Cairo-R2 G0/0 is no longer shut.

## Phase 5: WAN links and loopback interfaces

Finished in `packet-tracer/Company-Phase5.pkt`.

**The three point-to-point links:**

| Link | Addresses | Subnet |
|---|---|---|
| Cairo-R1 G0/1 to Cairo-R2 G0/1 | 192.168.250.1/30 and 192.168.250.2/30 | 192.168.250.0/30 |
| Cairo-R2 G0/2 to Alex-R1 G0/1 | 192.168.250.5/30 and 192.168.250.6/30 | 192.168.250.4/30 |
| Cairo-R1 G0/0 to ISP G0/0 | 192.168.250.9/30 and 192.168.250.10/30 | 192.168.250.8/30 |

**Loopbacks:**

| Device | Loopback 0 |
|---|---|
| Cairo-R1 | 192.168.255.1/32 |
| Cairo-R2 | 192.168.255.2/32 |
| Alex-R1 | 192.168.255.3/32 |
| ISP | 8.8.8.8/32 |

**Checked from each router's own CLI:** every link answers. Cairo-R1 pinged 192.168.250.2 and 192.168.250.10, Cairo-R2 pinged 192.168.250.1 and 192.168.250.6, Alex-R1 pinged 192.168.250.5, all successful.

**Management path checked too:** an SSH session from Cairo-R2 to SW-C1 at 192.168.10.11 with the `admin` account connected, and telnet to the same address was refused. That confirms the VTY lines are SSH only, as Phase 2 set them, and that the management VLAN is reachable from the router.

## A build-process note, not a configuration difference

The student hit the same practical snag more than once: the `@` character in the passwords is awkward to type on an Arabic keyboard layout, so a typed password came out wrong. The guidance is to paste the passwords from the design document rather than type them. The configuration itself is unaffected; this is about how the values get entered.

## What this does not claim

Phase 4 and Phase 5 finish the routing and WAN groundwork. Requirement 2 is not ticked yet: its subinterfaces and connected routes are in place, but the PCs only get addresses in Phase 7, and the requirement's check runs after that. Requirement 8's OSPF is Phase 6, so the loopbacks here are router-id material only, with no routing protocol running yet. Requirements 4 to 10 are otherwise untouched. Nothing here was measured on hardware; this is the Packet Tracer build.
