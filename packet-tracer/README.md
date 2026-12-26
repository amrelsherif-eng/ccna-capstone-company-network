# Packet Tracer files

One file per finished phase, saved from Cisco Packet Tracer 9.0.1. The name says which phase the file ends with:

| File | What it holds |
|---|---|
| `Company-Phase1.pkt` | Through Phase 1 |
| `Company-Phase2.pkt` | Through Phase 2 |
| ... | ... |
| `Company-Phase10.pkt` | Through Phase 10 |
| `Company-CCNA-Final.pkt` | The finished network, after the acceptance test |

The rule: the file named after a phase is committed only when that phase's last step passes. No file here is a work in progress, and the newest file is the one to open.

Committed so far:

| File | Ends with | Log |
|---|---|---|
| `Company-Phase1.pkt` | 34 devices placed and named, 30 copper cables, every link up | `docs/build-log/phase-1-2.md` |
| `Company-Phase2.pkt` | The same, plus the base settings on all nine network devices | `docs/build-log/phase-1-2.md` |
| `Company-Phase3.pkt` | The same, plus VLAN 10 and 20, the three EtherChannels, the trunks, the access ports, PortFast and the five management SVIs | `docs/build-log/phase-3.md` |
| `Company-Phase4.pkt` | The same, plus router-on-a-stick on Cairo-R2 and Alex-R1: four VLAN subinterfaces, both VLAN networks connected on each router | `docs/build-log/phase-4-5.md` |
| `Company-Phase5.pkt` | The same, plus the three /30 WAN links and the four loopbacks, every link answering a ping | `docs/build-log/phase-4-5.md` |
| `Company-Phase6.pkt` | The same, plus OSPF area 0 on all three routers, the static default route on Cairo-R1 and NAT overload | `docs/build-log/phase-6.md` |
| `Company-Phase7.pkt` | The same, plus the server with DHCP, DNS and HTTP, the two relays, and all ten wired PCs on their leases. The two controller ports are shut on this file | `docs/build-log/phase-7.md` |
| `Company-Phase8.pkt` | The same, plus both controllers, all six APs registered and the six laptops on VLAN 20, each on its own AP | `docs/build-log/phase-8.md` |
| `Company-Phase9.pkt` | The same, plus IPv6 on VLAN 10 with SLAAC and OSPFv3 between the routers | `docs/build-log/phase-9-10.md` |
| `Company-Phase10.pkt` | The same, plus port security on SW-C2 Fa0/8 and every unused port shut | `docs/build-log/phase-9-10.md` |
| `Company-CCNA-Final.pkt` | The finished network. Same content as Phase 10; this is the file the acceptance test ran on | `docs/build-log/phase-11.md` |
