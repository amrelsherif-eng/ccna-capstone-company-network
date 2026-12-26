# Build log: Phase 11, the acceptance test

Run 2026-12-27 on Packet Tracer 9.0.1, on the finished network. File: `packet-tracer/Company-CCNA-Final.pkt`. Pictures: `screenshots/phase-11/` and `screenshots/phase-08/`.

| # | Requirement | What was run | Result |
|---|---|---|---|
| 1 | Basic settings | SSH and Telnet from PC-C1 to SW-C1 and Cairo-R2; the saved configuration of all nine devices read for secret, user, banner, domain and SSH-only VTY | SSH logs in, Telnet is closed, settings present on all nine |
| 2 | Inter-VLAN routing | PC-C1 pings 192.168.20.103 | 3 of 4, the first lost to ARP |
| 3 | EtherChannel, PortFast | `show etherchannel summary` on SW-C1, SW-C2, SW-A1 | Po1, Po2, Po3 SU, two members each |
| 4 | DHCP | Addresses on PCs, laptops and APs | Each in its own pool |
| 5 | DNS and HTTP | Browser on PC-A1 (final file) and PC-C1 (Phase 8 file), ping by name from both branches | Page opens, name resolves to 192.168.10.10 |
| 6 | Wireless | All APs on both controllers, LAP-C1, LAP-A1 and LAP-A2 ping the site by name | 4 and 2 APs, 4 of 4 replies |
| 7 | IPv6 | PC-C1 pings PC-A1 over IPv6 | 4 of 4 |
| 8 | OSPF | `show ip ospf neighbor` on Cairo-R1 and Cairo-R2 | One and two neighbours, all FULL |
| 9 | Internet and NAT | PC-A1 pings 8.8.8.8, `show ip nat translations` | 4 of 4, translated to 192.168.250.9 |
| 10 | Port security | `show port-security interface fa0/8`, `show interfaces status` | Secure-up, unused ports disabled |

The table was run just before two last changes to the file: the startup configurations were added and IPv6 was turned off on the laptops. The running configuration of all nine routers and switches is identical before and after them.

## Power cycle

Every router and switch now carries a startup configuration. After **Save Configuration** on both controllers, all devices were power cycled: the whole network came back, and LAP-A2 reached 8.8.8.8 and the site by name. Without that save the controllers return to factory settings.

## Canvas

The final file has a designed background with the branch, VLAN, Wi-Fi and addressing notes, and some devices were moved on the canvas to fit it. No device setting changed. After reopening it, every link came up and all six laptops joined their own access point.

## Not covered

Phase 12, the fault drill, has not been run. The MONITOR > Clients page of the controller does not exist in Packet Tracer.
