# Build log: Phase 8, the wireless network

Finished 2026-12-27 on Packet Tracer 9.0.1. File: `packet-tracer/Company-Phase8.pkt`.

## The problem

LAP-C1 joined Company-WiFi but took 192.168.10.111, a VLAN 10 address, instead of one from 192.168.20.0/24. The dynamic interface, the trunk, the native VLAN and the controller port were all correct.

## The cause

The WLAN used central switching. In Packet Tracer the WLC-2504 sends that client traffic out of its port untagged, so the switch puts it in the trunk's native VLAN, 10. The server then answers from the VLAN 10 pool. Cisco's own sample files that use a DHCP server behind a router all use FlexConnect local switching with the APs on trunk ports.

## The fix

1. On both controllers, WLANs > Company-WiFi > Advanced: FlexConnect Local Switching and FlexConnect Local Auth enabled.
2. The six AP switch ports became trunks, native VLAN 10, allowed 10 and 20: Fa0/21-22 on SW-C1 and SW-C3, Fa0/21 on SW-A1 and SW-A2.
3. Cairo-R2 G0/0.20 kept its `ip helper-address 192.168.10.10`. The temporary DHCP pool that had been tried on the router was removed.

This is a change to the first design, which had access ports and central switching. The APs still get their configuration from, and stay registered on, their branch controller, so requirement 6 holds.

## Two smaller faults found on the way

- AP-C2, AP-A1 and AP-A2 were saved with their power off.
- All six APs stood in one rack in the Physical view with a 250 m range, so a laptop could join any of them. Each AP now stands about 5 m from its own laptop with a 12 m range.

## Checks

| Check | Result |
|---|---|
| WLC-Cairo, All APs | AP-C1, AP-C2, AP-C3, AP-C4 |
| WLC-Alex, All APs | AP-A1, AP-A2 |
| Wireless links on the canvas | Each of the six laptops on its own AP |
| Laptop addresses | Four in 192.168.20.0/24, two in 192.168.120.0/24 |
| Site by name from PC-C1 | Opens |

MONITOR > Clients is not supported in Packet Tracer, so the pairing is proved by the links on the canvas.
