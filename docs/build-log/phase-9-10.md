# Build log: Phases 9 and 10, IPv6 and port hardening

Finished 2026-12-27. Files: `Company-Phase9.pkt` and `Company-Phase10.pkt`.

## Phase 9

IPv6 routing, the VLAN 10 and WAN addresses, OSPFv3 and SLAAC, as in steps 9.1 to 9.16 of the build book.

| Check | Result |
|---|---|
| PC-C1, PC-C2, PC-C3 | A 2001:db8:10::/64 address built from the MAC |
| PC-A1, PC-A2 | A 2001:db8:110::/64 address built from the MAC |
| OSPFv3 on Cairo-R2 | FULL with 192.168.255.1 and 192.168.255.3 |

The first attempt gave the PCs no address, because the file held the routers' advertisements switched off. Entering `ipv6 unicast-routing` again in the CLI turned them on. A PC can wait up to ten simulated minutes for its address.

## Phase 10

| Check | Result |
|---|---|
| SW-C2 Fa0/8 | Secure-up, maximum 1, violation shutdown, one sticky address: 0090.213B.441C, which is PC-C6 |
| Unused ports | Shut on all five switches, Cairo-R1, Alex-R1 and the ISP. Checked in the saved configuration of each device |
| PortFast | Only on the ten PC ports |

`Company-Phase10.pkt` and `Company-CCNA-Final.pkt` hold the same network, because phase 11 only tests it.

## How it was entered

The configuration for phases 8 to 10 was written into the files with a script and then opened and tested in Packet Tracer. The commands are the ones in the build book.
