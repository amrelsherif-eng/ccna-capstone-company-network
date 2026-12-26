# Packet Tracer files

One file per finished phase, saved from Cisco Packet Tracer 8.x. The name says which phase the file ends with:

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
