# Build log: Phase 1 and Phase 2

Dated 2026-12-26. What was built, on which file, and how it was checked.

## Phase 1: workspace, devices, modules, power and cabling

Finished in `packet-tracer/Company-Phase1.pkt`.

**34 devices placed and named:**

| Device | Model | Count |
|---|---|---|
| Cairo-R1, Cairo-R2, Alex-R1, ISP | 2911 | 4 |
| SW-C1, SW-C2, SW-C3, SW-A1, SW-A2 | 2960-24TT | 5 |
| WLC-Cairo, WLC-Alex | WLC 2504 | 2 |
| AP-C1 to AP-C4, AP-A1, AP-A2 | LAP-PT | 6 |
| Server | Server-PT | 1 |
| PC-C1 to PC-C6, PC-A1 to PC-A4 | PC-PT | 10 |
| LAP-C1 to LAP-C4, LAP-A1, LAP-A2 | Laptop-PT with wireless module | 6 |

**30 copper cables, by kind:**

| Kind | Count | Where |
|---|---|---|
| Cross-Over, router to router | 3 | Cairo-R1 to ISP, Cairo-R1 to Cairo-R2, Cairo-R2 to Alex-R1 |
| Straight-Through, router to switch | 2 | Cairo-R2 G0/0 to SW-C1 G0/1, Alex-R1 G0/0 to SW-A1 G0/1 |
| Straight-Through, EtherChannel | 6 | SW-C1 to SW-C2 (2), SW-C1 to SW-C3 (2), SW-A1 to SW-A2 (2) |
| Straight-Through, switch to server | 1 | SW-C1 Fa0/10 to Server |
| Straight-Through, switch to controller | 2 | SW-C1 Fa0/11 to WLC-Cairo, SW-A1 Fa0/11 to WLC-Alex |
| Straight-Through, switch to access point | 6 | SW-C1 Fa0/21-22, SW-C3 Fa0/21-22, SW-A1 Fa0/21, SW-A2 Fa0/21 |
| Straight-Through, switch to PC | 10 | SW-C3 Fa0/6-8, SW-C2 Fa0/6-8, SW-A1 Fa0/6-7, SW-A2 Fa0/6-7 |

The six laptops have no cable; they join an access point over the SSID.

**Checked:** every device is placed with the name the design uses, every cable is the type the design asks for on the ports it names, and every link shows up. The red triangles on the router and switch ports are the shutdown state, which is expected until Phase 2 brings the interfaces up.

The picture of the finished cabling is `screenshots/phase-01/topology-complete.jpg`.

## Phase 2: basic settings on all nine network devices

Finished in `packet-tracer/Company-Phase2.pkt`, on Cairo-R1, Cairo-R2, Alex-R1, ISP, SW-C1, SW-C2, SW-C3, SW-A1 and SW-A2.

Every one of the nine got the same block, with only the hostname changed:

```
hostname <device name>
enable secret Class@123
service password-encryption
banner motd #Authorized access only. Company network.#
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
 1024
ip ssh version 2
line console 0
 password Console@123
 login
 logging synchronous
line vty 0 4            ! 0 15 on the five switches
 login local
 transport input ssh
```

**Values:** enable secret `Class@123`, console password `Console@123`, SSH user `admin` / `Admin@123` at privilege 15, domain `company.com`, RSA key 1024 bits generated after the domain name exists, SSH version 2 only, and no Telnet on any VTY line.

**Checked on each device's own CLI:** the hostname is set, the enable secret is in place, the banner shows at login, the local user exists at privilege 15, the domain name and the RSA key are there, `ip ssh version 2` is set, the console asks for `Console@123`, and the VTY lines accept SSH only with `login local`.

## What this does not claim

Phase 2 covers requirement 1 of the ten: the basic settings on all routers and switches. The other nine requirements are untouched so far, because their phases have not run. Nothing here was measured on hardware; this is the Packet Tracer build.
