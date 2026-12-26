# Screenshots

One folder per phase, named after the phase it belongs to, and inside it one file per step that proves something:

```
screenshots/
  phase-03/
    3.4-etherchannel-po1-bundled.png
    3.9-portfast-on-sw-c2.png
  phase-07/
    7.12-dhcp-lease-on-pc-c4.png
```

Two rules:

- The name says what the picture proves, not when it was taken. A file named `3.4-etherchannel-po1-bundled.png` can be checked against step 3.4 in the build book without opening it.
- A picture is the command output or the screen the step says you should see. Nothing else, and no picture of a step that has not passed.

The build book marks each step that deserves a picture. What is here:

| File | What it proves |
|---|---|
| `phase-01/topology-complete.jpg` | The whole topology of Phase 1: 34 devices placed and named, with all 30 copper cables in place |
| `phase-07/7.13-dhcp-address-on-pc-c3.jpg` | PC-C3 holding 192.168.10.106 from DHCP, with gateway 192.168.10.1 and DNS 192.168.10.10 |
| `phase-07/7.14-dhcp-address-on-pc-a1.jpg` | PC-A1 holding 192.168.110.101 from DHCP, with gateway 192.168.110.1 and DNS 192.168.10.10 |
| `phase-07/7.14-dhcp-address-on-pc-a2.jpg` | PC-A2 holding 192.168.110.102 from DHCP, same gateway and DNS |
| `phase-07/7.15-site-by-name-on-pc-c1.jpg` | The company site open by name, `http://www.company.com`, in PC-C1's browser |
| `phase-07/7.15-site-by-name-on-pc-a3.jpg` | The same page open by name from PC-A3 in Alexandria |
| `phase-08/8.20-four-aps-registered-on-wlc-cairo.jpg` | WLC-Cairo listing AP-C1 to AP-C4 |
| `phase-08/8.21-two-aps-registered-on-wlc-alex.jpg` | WLC-Alex listing AP-A1 and AP-A2 |
| `phase-08/8.28-topology-each-laptop-on-its-own-ap.jpg` | The finished topology, each laptop linked to its own AP |
| `phase-08/site-by-name-on-pc-c1.jpg` | The company site open by name on PC-C1, taken on the Phase 8 file |
| `phase-11/11.1-inter-vlan-ping-from-pc-c1.jpg` | PC-C1 in VLAN 10 reaching 192.168.20.103 in VLAN 20 |
| `phase-11/11.2-and-11.10-ipv6-and-ipv4-ping-cairo-to-alexandria.jpg` | PC-C1 reaching PC-A1 over IPv6 and over IPv4 |
| `phase-11/11.3-tracert-and-internet-ping-from-pc-a1.jpg` | The path Alex-R1, Cairo-R2, PC-C1, then 8.8.8.8 answering |
| `phase-11/11.4-nat-translations-on-cairo-r1.jpg` | PC-C1's address translated to 192.168.250.9 |
| `phase-11/11.5-site-by-name-on-pc-a1.jpg` | The company site open by name in Alexandria |
| `phase-11/11.6-lap-c1-address-and-ping.jpg`, `11.6-lap-a1-address-and-ping.jpg` | A laptop in each branch on VLAN 20, reaching the site by name |
| `phase-11/11.7-ospf-neighbours-and-routes-on-cairo-r2.jpg`, `11.7-ospfv3-neighbours-on-cairo-r2.jpg` | Two FULL neighbours on Cairo-R2, for IPv4 and for IPv6 |
| `phase-11/11.8-etherchannel-and-trunks-on-sw-c1.jpg`, `11.8-etherchannel-and-portfast-on-sw-a1.jpg` | Po1, Po2 and Po3 up with two members each, PortFast on a PC port |
| `phase-11/11.9-port-security-on-sw-c2.jpg`, `11.9-unused-ports-disabled-on-sw-c1.jpg` | Fa0/8 Secure-up with one sticky address, unused ports disabled |
| `phase-11/11.11-ssh-works-telnet-refused.jpg` | SSH accepted and Telnet closed on SW-C1 and Cairo-R2 |
| `phase-11/final-topology.png` | The final canvas: both branches, VLAN groups, Wi-Fi zones and addressing notes |
