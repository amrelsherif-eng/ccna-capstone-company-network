# CCNA Project - Idea 1 "Company"
## Complete project description for producing the build plan in Cisco Packet Tracer

**What this document is.** A complete, self-contained description of one network that has to be built in Cisco Packet Tracer: the scenario, every device, every cable, every address, every password, the ten graded requirements, and what counts as finished for each one. It contains no build order and no step numbering for the build itself.

**What this document is not.** It is not the execution plan. Producing that plan is the job of the reader (section 10 says exactly what to produce and in what shape).

**Reader assumption.** Zero prior context. Nothing outside this document is needed, and nothing outside it may be assumed. Every name, address, password and port number used in the plan must come from here.

---

## 1. Environment and fixed constraints

The build target is **Cisco Packet Tracer** (built and tested on 9.0.1). The following behaviours are known and the plan must respect them:

1. **Access points must be the lightweight model.** The device to place is **LAP-PT**. The ordinary Access-Point-PT device never joins a controller, so it cannot satisfy the wireless requirement.
2. **A lightweight AP has no configuration of its own.** It gets its address by DHCP from the management VLAN pool, then finds the controller by broadcast discovery on that same subnet. The controller's management address therefore has to sit inside the branch management VLAN.
3. **The Packet Tracer DHCP server has no per-MAC reservation.** On a Server-PT the DHCP service offers a pool name, a default gateway, a DNS server, a start address, a mask and a maximum user count only. Addresses must be kept apart by choosing pool ranges that exclude every fixed address.
4. **The wireless controller is configured through its GUI**, in a browser, not by CLI: management interface, dynamic interfaces, WLANs, access-point association, and a clients page that shows which client is on which AP.
5. **Router model is 2911** with interfaces G0/0, G0/1, G0/2. **Switch model is 2960-24TT** with Fa0/1 to Fa0/24 plus G0/1 and G0/2.
6. **`show interfaces status` exists on the switches but not on the 2911 routers.** On routers the port-state check is `show ip interface brief`.
7. **A laptop joins the AP with the strongest signal**, and the distance is measured in the Physical view. Where the icon sits on the logical canvas does not matter.
8. **There is no real Internet.** The Internet is simulated by one extra router running a loopback of 8.8.8.8/32.
9. **Anything version-dependent is an assumption, not a fact.** If the user's Packet Tracer labels a controller port or a controller menu differently from the wording in this document, the plan must say so explicitly and give the equivalent, instead of inventing a value. Known version-sensitive points: the physical port name on the WLC 2504, the exact tab names inside the WLC GUI, and whether the switch model available is the 2960 or a 3560.

**Hard scope rules.** No extra devices, no extra VLANs, no extra subnets, no changed addresses, no Telnet anywhere, no IPv6 on VLAN 20, no IPv6 on the loopbacks, and no routing protocol on the ISP link.

---

## 2. The project in one paragraph

A company called **Company** has two branches: **Cairo** (main) and **Alexandria** (second). Each branch has its own router, its own switches, its own wireless controller and its own access points. The three branch routers are connected to each other, and one of the Cairo routers is the only door to the Internet. Inside each branch there are two VLANs: **VLAN 10 Management** (server, controllers, access points, switch management, management PCs) and **VLAN 20 Employees** (employee PCs and all wireless laptops). Wireless clients use the SSID **Company-WiFi** with WPA2, and the company website is reached by the name **www.company.com**, never by address. The whole design must fit inside **192.168.0.0/16**, which the builder subdivides.

---

## 3. The ten requirements (verbatim from the brief)

These ten items are the graded list. Every one of them must work at the end.

1. Basic settings on all routers and switches: hostname, enable secret, line console 0 password + login, banner, SSH only on VTY (no Telnet), username/password for SSH, domain name + crypto key.
2. VLAN 10 and VLAN 20 in the main branch, trunk to the router, inter-VLAN routing, 3 PCs in each VLAN.
3. Switches in the main branch connected with EtherChannel, PortFast on PC ports.
4. PCs and laptops get IP automatically via DHCP.
5. DNS and HTTP on the server, website opens by name not IP.
6. WLC in each branch, all APs connected to it, SSID from the idea with WPA2 password, each laptop on a different AP, APs must work from the controller not standalone.
7. IPv6 on VLAN 10: router subinterface, ipv6 routing, PCs get IPv6 by SLAAC, test with ping.
8. OSPF between the 3 routers, loopback as router-id.
9. One router in the main branch connects to the Internet, default route on it, sent to the other routers via OSPF.
10. Port security on one PC port, shutdown all unused ports.

---

## 4. Devices and topology

### 4.1 Device inventory

| Device | Packet Tracer model | Count | Role |
|---|---|---|---|
| Cairo-R1 | 2911 | 1 | Cairo edge router; the only Internet link; NAT; default route |
| Cairo-R2 | 2911 | 1 | Cairo branch router; inter-VLAN routing for both Cairo VLANs |
| Alex-R1 | 2911 | 1 | Alexandria branch router; inter-VLAN routing for both Alexandria VLANs |
| ISP | 2911 | 1 | Simulated Internet: one link to Cairo-R1, one loopback 8.8.8.8/32 |
| SW-C1 | 2960-24TT | 1 | Cairo distribution switch: router uplink, server, WLC, two access switches |
| SW-C2 | 2960-24TT | 1 | Cairo access switch for the employee PCs |
| SW-C3 | 2960-24TT | 1 | Cairo access switch for the management PCs and two APs |
| SW-A1 | 2960-24TT | 1 | Alexandria distribution switch: router uplink, WLC, one access switch |
| SW-A2 | 2960-24TT | 1 | Alexandria access switch |
| WLC-Cairo | WLC 2504 | 1 | Cairo wireless controller |
| WLC-Alex | WLC 2504 | 1 | Alexandria wireless controller |
| AP-C1 .. AP-C4 | LAP-PT | 4 | Cairo access points |
| AP-A1, AP-A2 | LAP-PT | 2 | Alexandria access points |
| Server | Server-PT | 1 | DHCP, DNS and HTTP for the whole company, in Cairo |
| PC-C1 .. PC-C6 | PC-PT | 6 | Cairo wired PCs: C1-C3 in VLAN 10, C4-C6 in VLAN 20 |
| PC-A1 .. PC-A4 | PC-PT | 4 | Alexandria wired PCs: A1-A2 in VLAN 10, A3-A4 in VLAN 20 |
| LAP-C1 .. LAP-C4 | Laptop-PT + wireless module | 4 | Cairo wireless laptops, one per Cairo AP |
| LAP-A1, LAP-A2 | Laptop-PT + wireless module | 2 | Alexandria wireless laptops, one per Alexandria AP |

Totals: 4 routers, 5 switches, 2 controllers, 6 access points, 1 server, 10 PCs, 6 laptops.

### 4.2 Cabling, link by link

| # | End A | End B | Cable / role |
|---|---|---|---|
| 1 | Cairo-R1 G0/0 | ISP G0/0 | routed link, 192.168.250.8/30 |
| 2 | Cairo-R1 G0/1 | Cairo-R2 G0/1 | routed link, 192.168.250.0/30 |
| 3 | Cairo-R2 G0/2 | Alex-R1 G0/1 | routed link, 192.168.250.4/30 (Cairo-Alex WAN) |
| 4 | Cairo-R2 G0/0 | SW-C1 G0/1 | trunk (router-on-a-stick) |
| 5 | Alex-R1 G0/0 | SW-A1 G0/1 | trunk (router-on-a-stick) |
| 6 | SW-C1 Fa0/1-2 | SW-C2 Fa0/1-2 | EtherChannel Po1, trunk |
| 7 | SW-C1 Fa0/3-4 | SW-C3 Fa0/1-2 | EtherChannel Po2, trunk |
| 8 | SW-A1 Fa0/1-2 | SW-A2 Fa0/1-2 | EtherChannel Po3, trunk |
| 9 | SW-C1 Fa0/10 | Server Fa0 | access, VLAN 10 |
| 10 | SW-C1 Fa0/11 | WLC-Cairo management port | trunk, native VLAN 10, allowed 10 and 20 |
| 11 | SW-A1 Fa0/11 | WLC-Alex management port | trunk, native VLAN 10, allowed 10 and 20 |
| 12 | SW-C1 Fa0/21, Fa0/22 | AP-C1, AP-C2 | trunk, native VLAN 10, allowed 10,20 |
| 13 | SW-C3 Fa0/21, Fa0/22 | AP-C3, AP-C4 | trunk, native VLAN 10, allowed 10,20 |
| 14 | SW-A1 Fa0/21 | AP-A1 | trunk, native VLAN 10, allowed 10,20 |
| 15 | SW-A2 Fa0/21 | AP-A2 | trunk, native VLAN 10, allowed 10,20 |
| 16 | SW-C3 Fa0/6, 7, 8 | PC-C1, PC-C2, PC-C3 | access, VLAN 10, PortFast |
| 17 | SW-C2 Fa0/6, 7, 8 | PC-C4, PC-C5, PC-C6 | access, VLAN 20, PortFast (Fa0/8 also port security) |
| 18 | SW-A1 Fa0/6, 7 | PC-A1, PC-A2 | access, VLAN 10, PortFast |
| 19 | SW-A2 Fa0/6, 7 | PC-A3, PC-A4 | access, VLAN 20, PortFast |
| 20 | Laptops | wireless | no cable; association to an AP over the SSID |

The three branch routers form a chain: **Cairo-R1 - Cairo-R2 - Alex-R1**. The ISP router hangs off Cairo-R1 and is the only device outside the company routing domain.

---

## 5. Addressing scheme (fixed; the plan must not change a single value)

### 5.1 IPv4 subnets

| # | Segment | Network | Prefix | Mask | First usable | Last usable | Gateway |
|---|---|---|---|---|---|---|---|
| 1 | Cairo VLAN 10 Management | 192.168.10.0 | /24 | 255.255.255.0 | 192.168.10.1 | 192.168.10.254 | 192.168.10.1 on Cairo-R2 G0/0.10 |
| 2 | Cairo VLAN 20 Employees | 192.168.20.0 | /24 | 255.255.255.0 | 192.168.20.1 | 192.168.20.254 | 192.168.20.1 on Cairo-R2 G0/0.20 |
| 3 | Alexandria VLAN 10 Management | 192.168.110.0 | /24 | 255.255.255.0 | 192.168.110.1 | 192.168.110.254 | 192.168.110.1 on Alex-R1 G0/0.10 |
| 4 | Alexandria VLAN 20 Employees | 192.168.120.0 | /24 | 255.255.255.0 | 192.168.120.1 | 192.168.120.254 | 192.168.120.1 on Alex-R1 G0/0.20 |
| 5 | Cairo-R1 to Cairo-R2 | 192.168.250.0 | /30 | 255.255.255.252 | 192.168.250.1 | 192.168.250.2 | point-to-point: R1 .1, R2 .2 |
| 6 | Cairo-R2 to Alex-R1 | 192.168.250.4 | /30 | 255.255.255.252 | 192.168.250.5 | 192.168.250.6 | point-to-point: R2 .5, Alex-R1 .6 |
| 7 | Cairo-R1 to ISP | 192.168.250.8 | /30 | 255.255.255.252 | 192.168.250.9 | 192.168.250.10 | point-to-point: R1 .9, ISP .10 |
| 8 | Loopback Cairo-R1 | 192.168.255.1 | /32 | 255.255.255.255 | - | - | host route, OSPF router-id |
| 9 | Loopback Cairo-R2 | 192.168.255.2 | /32 | 255.255.255.255 | - | - | host route, OSPF router-id |
| 10 | Loopback Alex-R1 | 192.168.255.3 | /32 | 255.255.255.255 | - | - | host route, OSPF router-id |

Subdivision logic, so the plan can explain it: the third octet carries both the site and the VLAN (Cairo 10 and 20, Alexandria 110 and 120), the WAN links live in 192.168.250.x, the loopbacks in 192.168.255.x. VLAN segments are /24, point-to-point links /30, loopbacks /32.

### 5.2 IPv6 (VLAN 10 only, plus the three router-to-router links)

| Segment | Prefix | Interface | Address |
|---|---|---|---|
| Cairo VLAN 10 | 2001:db8:10::/64 | Cairo-R2 G0/0.10 | 2001:db8:10::1 |
| Alexandria VLAN 10 | 2001:db8:110::/64 | Alex-R1 G0/0.10 | 2001:db8:110::1 |
| Cairo-R1 to Cairo-R2 | 2001:db8:250:1::/64 | G0/1 on both | R1 ::1, R2 ::2 |
| Cairo-R2 to Alex-R1 | 2001:db8:250:2::/64 | Cairo-R2 G0/2, Alex-R1 G0/1 | R2 ::1, Alex-R1 ::2 |
| Cairo-R1 to ISP | 2001:db8:250:3::/64 | Cairo-R1 G0/0, ISP G0/0 | R1 ::1, ISP ::2 |

VLAN 20 has no IPv6. The loopbacks have no IPv6. The ISP link carries an IPv6 address but no IPv6 routing protocol.

### 5.3 Fixed addresses

| Device | Address | Where |
|---|---|---|
| Server | 192.168.10.10/24, gateway 192.168.10.1, DNS 192.168.10.10 | SW-C1 Fa0/10, VLAN 10 |
| SW-C1 management SVI | 192.168.10.11/24, gateway 192.168.10.1 | VLAN 10 |
| SW-C2 management SVI | 192.168.10.12/24, gateway 192.168.10.1 | VLAN 10 |
| SW-C3 management SVI | 192.168.10.13/24, gateway 192.168.10.1 | VLAN 10 |
| WLC-Cairo management | 192.168.10.20/24, gateway 192.168.10.1 | VLAN 10 |
| WLC-Cairo dynamic interface "employees" | 192.168.20.2/24, gateway 192.168.20.1 | VLAN 20 |
| SW-A1 management SVI | 192.168.110.11/24, gateway 192.168.110.1 | VLAN 10 |
| SW-A2 management SVI | 192.168.110.12/24, gateway 192.168.110.1 | VLAN 10 |
| WLC-Alex management | 192.168.110.20/24, gateway 192.168.110.1 | VLAN 10 |
| WLC-Alex dynamic interface "employees" | 192.168.120.2/24, gateway 192.168.120.1 | VLAN 20 |
| Cairo-R1 loopback 0 | 192.168.255.1/32 | - |
| Cairo-R2 loopback 0 | 192.168.255.2/32 | - |
| Alex-R1 loopback 0 | 192.168.255.3/32 | - |
| ISP loopback 0 | 8.8.8.8/32 | stand-in for the Internet |

Every PC, every laptop and all six access points take their address from DHCP. No PC, laptop or AP has a fixed address.

### 5.4 DHCP scopes (on the Cairo server)

| Scope | Range | Gateway | DNS | Max users |
|---|---|---|---|---|
| Cairo-VLAN10 | 192.168.10.101 - 192.168.10.200 | 192.168.10.1 | 192.168.10.10 | 100 |
| Cairo-VLAN20 | 192.168.20.101 - 192.168.20.200 | 192.168.20.1 | 192.168.10.10 | 100 |
| Alex-VLAN10 | 192.168.110.101 - 192.168.110.200 | 192.168.110.1 | 192.168.10.10 | 100 |
| Alex-VLAN20 | 192.168.120.101 - 192.168.120.200 | 192.168.120.1 | 192.168.10.10 | 100 |

Domain name for every scope: **company.com**. Every scope starts at .101, above every fixed address in section 5.3.

---

## 6. What must exist on each device (values, not order)

This section states the end state. It is not a build order; the plan decides the order, subject to the rule in section 10 that every phase's verification must be able to pass with only what has been configured up to that point.

### 6.1 Basic settings on the four routers and the five switches

| Item | Value |
|---|---|
| Hostnames | Cairo-R1, Cairo-R2, Alex-R1, ISP, SW-C1, SW-C2, SW-C3, SW-A1, SW-A2 |
| Enable secret | Class@123 |
| Console line password | Console@123, with `login` |
| Banner | Authorized access only. Company network. |
| SSH user | username admin privilege 15 secret Admin@123 |
| Domain name | company.com |
| RSA key | 1024-bit, generated after the domain name exists |
| SSH version | 2 |
| VTY lines | `line vty 0 4` on the four routers, `line vty 0 15` on the five switches, `login local`, `transport input ssh` |
| Other | `service password-encryption`, `logging synchronous` on the console |

Telnet must be impossible after this: a Telnet attempt to any device is refused, SSH with the admin account works.

### 6.2 VLANs, access ports and trunks

VLAN 10 is named Management, VLAN 20 is named Employees, both exist on all five switches. VLAN 1 stays the native VLAN on the router trunks and on the three EtherChannels and carries no hosts. The two controller ports are trunk with **native VLAN 10**, allowed 10 and 20, because the management VLAN must reach the controller untagged.

Access ports, each `switchport mode access` with its VLAN, and `spanning-tree portfast` on the PC ports only (never on the server port and never on an AP port):

| Switch | Ports | VLAN | Device |
|---|---|---|---|
| SW-C1 | Fa0/10 | 10 | Server |
| SW-C1 | Fa0/21, Fa0/22 | trunk, native 10 | AP-C1, AP-C2 |
| SW-C2 | Fa0/6, Fa0/7, Fa0/8 | 20 | PC-C4, PC-C5, PC-C6 |
| SW-C3 | Fa0/6, Fa0/7, Fa0/8 | 10 | PC-C1, PC-C2, PC-C3 |
| SW-C3 | Fa0/21, Fa0/22 | trunk, native 10 | AP-C3, AP-C4 |
| SW-A1 | Fa0/6, Fa0/7 | 10 | PC-A1, PC-A2 |
| SW-A1 | Fa0/21 | trunk, native 10 | AP-A1 |
| SW-A2 | Fa0/6, Fa0/7 | 20 | PC-A3, PC-A4 |
| SW-A2 | Fa0/21 | trunk, native 10 | AP-A2 |

Trunks: SW-C1 G0/1 and SW-A1 G0/1 (to the routers, native VLAN 1, allowed 10 and 20), the two controller ports (native VLAN 10, allowed 10 and 20), and the three EtherChannels (native VLAN 1, allowed 10 and 20).

### 6.3 EtherChannel

| Channel | Switches and ports | Protocol | Mode | Allowed VLANs | Native VLAN |
|---|---|---|---|---|---|
| Po1 | SW-C1 Fa0/1-2 and SW-C2 Fa0/1-2 | LACP | active / active | 10, 20 | 1 |
| Po2 | SW-C1 Fa0/3-4 and SW-C3 Fa0/1-2 | LACP | active / active | 10, 20 | 1 |
| Po3 | SW-A1 Fa0/1-2 and SW-A2 Fa0/1-2 | LACP | active / active | 10, 20 | 1 |

### 6.4 Inter-VLAN routing (router-on-a-stick)

| Router | Physical port | Subinterface | Encapsulation | Address |
|---|---|---|---|---|
| Cairo-R2 | G0/0 (no address) | G0/0.10 | dot1q 10 | 192.168.10.1/24 and 2001:db8:10::1/64 |
| Cairo-R2 | G0/0 | G0/0.20 | dot1q 20 | 192.168.20.1/24 |
| Alex-R1 | G0/0 (no address) | G0/0.10 | dot1q 10 | 192.168.110.1/24 and 2001:db8:110::1/64 |
| Alex-R1 | G0/0 | G0/0.20 | dot1q 20 | 192.168.120.1/24 |

### 6.5 WAN addressing and loopbacks

| Router | Interface | Address |
|---|---|---|
| Cairo-R1 | G0/0 | 192.168.250.9/30, 2001:db8:250:3::1/64, NAT outside |
| Cairo-R1 | G0/1 | 192.168.250.1/30, 2001:db8:250:1::1/64, NAT inside |
| Cairo-R1 | loopback 0 | 192.168.255.1/32 |
| Cairo-R2 | G0/1 | 192.168.250.2/30, 2001:db8:250:1::2/64 |
| Cairo-R2 | G0/2 | 192.168.250.5/30, 2001:db8:250:2::1/64 |
| Cairo-R2 | loopback 0 | 192.168.255.2/32 |
| Alex-R1 | G0/1 | 192.168.250.6/30, 2001:db8:250:2::2/64 |
| Alex-R1 | loopback 0 | 192.168.255.3/32 |
| ISP | G0/0 | 192.168.250.10/30, 2001:db8:250:3::2/64 |
| ISP | loopback 0 | 8.8.8.8/32 |

Every physical interface used here must be brought up with `no shutdown`. Every unused physical interface on all four routers and all five switches must be shut down (section 6.10 lists the ranges).

### 6.6 OSPF

One process, **process 1, area 0**, on Cairo-R1, Cairo-R2 and Alex-R1. The ISP is not in OSPF.

| Router | Router-id | Networks advertised |
|---|---|---|
| Cairo-R1 | 192.168.255.1 | 192.168.250.0 0.0.0.3, 192.168.255.1 0.0.0.0 |
| Cairo-R2 | 192.168.255.2 | 192.168.250.0 0.0.0.3, 192.168.250.4 0.0.0.3, 192.168.10.0 0.0.0.255, 192.168.20.0 0.0.0.255, 192.168.255.2 0.0.0.0 |
| Alex-R1 | 192.168.255.3 | 192.168.250.4 0.0.0.3, 192.168.110.0 0.0.0.255, 192.168.120.0 0.0.0.255, 192.168.255.3 0.0.0.0 |

Passive interfaces: every VLAN subinterface and the loopback, on each router. The ISP link on Cairo-R1 is not part of OSPF at all, so it is not made passive either.

### 6.7 Default route, NAT and the Internet

- Cairo-R1 holds `ip route 0.0.0.0 0.0.0.0 192.168.250.10` and advertises it with `default-information originate` inside the OSPF process (no `always`).
- NAT overload on Cairo-R1: G0/1 is `ip nat inside`, G0/0 is `ip nat outside`, access list 1 permits `192.168.0.0 0.0.255.255`, and `ip nat inside source list 1 interface g0/0 overload` translates everything.
- The ISP router has **no static route back** to 192.168.0.0/16. The translated source address 192.168.250.9 sits inside the /30 the ISP is directly connected to, so replies come straight back. Adding a return route would let the Internet test pass even with NAT broken.

### 6.8 Server: DHCP, DNS, HTTP

- DHCP: the four scopes of section 5.4, service on.
- DNS: zone company.com, service on, with two A records, both pointing at 192.168.10.10: **www.company.com** and **company.com**. No forwarders.
- HTTP: service on, index.html replaced by a short page that names the company and both branches.
- Relay: `ip helper-address 192.168.10.10` on **Cairo-R2 G0/0.20**, and on **Alex-R1 G0/0.10 and G0/0.20**. Cairo-R2 G0/0.10 deliberately has no helper: the server is inside that same subnet.

### 6.9 Wireless controllers

| Setting | WLC-Cairo | WLC-Alex |
|---|---|---|
| Management interface | 192.168.10.20/24, gateway 192.168.10.1, VLAN 10 | 192.168.110.20/24, gateway 192.168.110.1, VLAN 10 |
| Dynamic interface name | employees | employees |
| Dynamic interface VLAN | 20 | 20 |
| Dynamic interface address | 192.168.20.2/24, gateway 192.168.20.1 | 192.168.120.2/24, gateway 192.168.120.1 |
| Primary DHCP server on the dynamic interface | 192.168.10.10 | 192.168.10.10 |
| WLAN profile and SSID | Company-WiFi | Company-WiFi |
| Security | WPA2 policy, PSK, passphrase Company@12345 | WPA2 policy, PSK, passphrase Company@12345 |
| Interface bound to the WLAN | employees | employees |
| Switching mode of the WLAN | FlexConnect local switching, local authentication | FlexConnect local switching, local authentication |
| APs that must associate | AP-C1, AP-C2, AP-C3, AP-C4 | AP-A1, AP-A2 |

Laptop-to-AP pairing that must hold at the end: LAP-C1 on AP-C1, LAP-C2 on AP-C2, LAP-C3 on AP-C3, LAP-C4 on AP-C4, LAP-A1 on AP-A1, LAP-A2 on AP-A2. The WLAN uses FlexConnect local switching and local authentication: the controller manages the APs, and each AP puts its clients straight into VLAN 20 on a trunk port. A laptop's DHCP request therefore reaches the branch router like a wired PC's and is relayed by the helper on G0/0.20.

> Changed on 2026-12-27. The first design used central switching with access ports for the APs. In Packet Tracer 9.0.1 the WLC-2504 sends centrally switched client traffic out untagged, so the laptops landed in native VLAN 10. The evidence is in `docs/build-log/phase-8.md`.

### 6.10 IPv6 and OSPFv3

- `ipv6 unicast-routing` on Cairo-R1, Cairo-R2 and Alex-R1.
- IPv6 addresses exactly as in sections 5.2 and 6.5.
- OSPFv3 (`ipv6 router ospf 1`, router-id equal to the IPv4 loopback) on the three routers, with `ipv6 ospf 1 area 0` on: Cairo-R2 G0/0.10, Alex-R1 G0/0.10, Cairo-R1 G0/1, Cairo-R2 G0/1, Cairo-R2 G0/2, Alex-R1 G0/1. The VLAN 10 subinterfaces are passive in OSPFv3. The ISP link carries an IPv6 address but no OSPFv3.
- VLAN 10 PCs take IPv6 by SLAAC (address configuration set to automatic), and a Cairo VLAN 10 PC must be able to ping an Alexandria VLAN 10 PC over IPv6.

### 6.11 Port security and unused ports

- Port security on **SW-C2 Fa0/8** (the port of PC-C6): access mode, port-security on, maximum 1, sticky MAC learning, violation shutdown. The port must come up Secure-up with one sticky address.
- Unused ports shut down:
  - SW-C1: Fa0/5-9, Fa0/12-20, Fa0/23-24, G0/2
  - SW-C2: Fa0/3-5, Fa0/9-24, G0/1-2
  - SW-C3: Fa0/3-5, Fa0/9-20, Fa0/23-24, G0/1-2
  - SW-A1: Fa0/3-5, Fa0/8-10, Fa0/12-20, Fa0/22-24, G0/2
  - SW-A2: Fa0/3-5, Fa0/8-20, Fa0/22-24, G0/1-2
  - Cairo-R1: G0/2; Alex-R1: G0/2; ISP: G0/1 and G0/2

---

## 7. Definition of done, per requirement

| Requirement | What must be true | How it is verified | Expected result |
|---|---|---|---|
| 1 Basic settings | Every one of the four routers and five switches has hostname, enable secret, console password with login, banner, SSH-only VTY, a local admin user, domain name, RSA key | From a PC: Telnet to a switch is refused, SSH with admin succeeds; `show run` shows the settings; `show crypto key mypubkey rsa` shows a key | Telnet refused, SSH logged in, key present on all nine devices |
| 2 VLANs and inter-VLAN routing | VLAN 10 and 20 exist and carry the right ports in Cairo; the router trunk has both subinterfaces; 3 PCs in each VLAN | `show vlan brief`; `show interfaces trunk`; ping from a VLAN 10 PC to a VLAN 20 PC | Both VLANs populated, trunk carrying 10 and 20, cross-VLAN ping answers |
| 3 EtherChannel and PortFast | Po1, Po2, Po3 up with two bundled members each; PortFast on PC ports only | `show etherchannel summary`; `show spanning-tree interface fa0/6 detail` | All channels SU with 2 members; PortFast enabled on PC ports |
| 4 DHCP | Every PC, laptop and AP has an address from the correct scope, with the DNS server 192.168.10.10 | `ipconfig` on a PC in each VLAN; the server's DHCP address table | Address inside the right range, correct gateway and DNS |
| 5 DNS and HTTP | The site opens by name from both branches | Browser to http://www.company.com from a Cairo PC and an Alexandria PC; `ping www.company.com` | Page loads by name; ping answers 192.168.10.10 |
| 6 Wireless | 4 APs associated in Cairo, 2 in Alexandria; laptops on Company-WiFi with WPA2; each laptop on its own AP | Controller access-point page; controller clients page; laptop `ipconfig` | All APs associated; each laptop listed under its own AP; laptop address in the VLAN 20 range |
| 7 IPv6 on VLAN 10 | Router subinterfaces have IPv6, PCs build addresses by SLAAC, ping works | `ipconfig /all` on a VLAN 10 PC; `ping` the gateway and another VLAN 10 PC; `show ipv6 interface g0/0.10` | Address inside the branch /64, gateway reachable, ping answers |
| 8 OSPF | Three routers fully adjacent, router-id from the loopback, all LAN prefixes advertised | `show ip ospf neighbor`; `show ip protocols`; `show ip route ospf` | Two neighbors on Cairo-R2, one on each edge router, all FULL; Router ID 192.168.255.x; far prefixes present |
| 9 Default route to the Internet | Cairo-R1 has the static default and advertises it; the other routers hold it as external | `show ip route ospf` on Cairo-R2 and Alex-R1; `ping 8.8.8.8` from a PC; `show ip nat translations` on Cairo-R1 | O*E2 0.0.0.0/0 present on both; ping answers; translation entry visible |
| 10 Port security and unused ports | One PC port secured, every unused port shut | `show port-security interface fa0/8`; `show ip interface brief` on routers and switches; `show interfaces status` on the switches | Secure-up with one sticky MAC; unused ports administratively down / disabled |

---

## 8. Optional extra layer (beyond the ten requirements)

If the plan includes it, it comes after everything above works, and it uses a **copy** of the finished file so the clean version stays intact. Three faults, each recorded as: layer, symptom a user would report, the command that proves it, the fix, the proof it is back.

1. **Both EtherChannel members shut down (Layer 2).** Shut SW-C2 Fa0/1 and Fa0/2. Symptom: PC-C4 to PC-C6 lose the network while SW-C3 is fine. Proof: `show etherchannel summary` shows Po1 as SD with both members flagged D, and `show interfaces fa0/1` shows them administratively down. Fix: `no shutdown` on both. Proof of recovery: Po1 back to SU with two bundled members, and a ping from PC-C4 to 192.168.20.1 answers.
2. **One OSPF network statement removed (Layer 3).** On Alex-R1 remove the 192.168.110.0 statement. Symptom: Cairo cannot reach the Alexandria management VLAN or the Alexandria controller. Proof: no O route for 192.168.110.0 on Cairo-R2 and `show ip ospf database router 192.168.255.3` no longer lists that link. Fix: re-enter the statement. Proof of recovery: the O route returns and a ping to 192.168.110.20 answers.
3. **DHCP relay missing on one subinterface (Services).** On Alex-R1 remove the helper under G0/0.20. Symptom: PC-A3 and PC-A4 get 169.254.x.x; the Alexandria management PCs still work and the Alexandria laptops fail the same way at their next renewal, because their traffic is switched locally into VLAN 20. Proof: `show running-config interface g0/0.20` has no helper, the PC shows an APIPA address, and the server has no lease in that range. Fix: restore the helper and renew. Proof of recovery: the PC gets an address in the Alexandria employee range and `ping www.company.com` answers.

---

## 9. Constraints the plan must obey

1. Use exactly the names, addresses, VLAN numbers, ports, passwords and passphrase in this document. Change nothing.
2. No device, VLAN, subnet or route may be added beyond what is described.
3. SSH only; Telnet must not be usable anywhere.
4. Every phase must end with a verification gate that can actually pass with only the configuration completed up to that point. A check that depends on a later phase must be moved, not left failing.
5. Anything that depends on the Packet Tracer version (controller port labels, controller menu wording, available switch model) must be stated as an assumption with a fallback, never invented.
6. Every command must be shown in full, with the exact prompt or the exact GUI path, and the value typed.
7. Nothing may be left to the reader's judgment: no "configure OSPF as needed", no "assign appropriate addresses".

---

## 10. What you must produce

Produce **one complete execution plan**, in English, that a person who has never seen this project can follow from an empty Packet Tracer workspace to a finished, verified network without making a single decision of their own.

**Shape of the output.**

1. **Numbered phases**, in an order you choose, subject to the rule that each phase's verification can pass using only what has been built so far. Between them, the phases must cover at least: building and cabling the topology; the basic settings on all nine network devices; VLANs, access ports, trunks and EtherChannel; the router-on-a-stick gateways; the WAN links and loopbacks; OSPF, the default route and NAT; DHCP, DNS and HTTP; the two wireless controllers, the six access points and the six laptops; IPv6 and OSPFv3; port security and shutting unused ports; the final acceptance test. If you include the optional fault layer of section 8, it is a separate phase after all of the above.
2. **Numbered steps inside every phase.** Each step must state: the exact device, the exact interface or GUI path, the exact commands or values to enter, and the expected output or the verification command with its expected result. Include the save point at the end of each phase (file name and what state it captures).
3. **A copy-paste block per device** as an appendix: the full configuration of that device in order, exactly as it would be typed, ready to paste.
4. **A verification checklist** that maps each of the ten requirements to its proof step, so the person can tick them off one by one.
5. **A troubleshooting table**: symptom, most likely cause, command that confirms it, fix. At minimum cover: a PC with a 169.254 address, an AP that will not associate, a laptop on the wrong AP, an EtherChannel member not bundled, a VLAN not reaching the router, a missing OSPF neighbor, the website failing by name but working by address, and an err-disabled port.
6. **An explicit statement at the top of the plan** of the assumptions you had to make (if any) and of anything the plan cannot determine from this description, phrased as a question to the person, not as a silent choice.

The plan is complete only when every one of the ten requirements has a phase that builds it, a step that verifies it, and a line in the checklist that proves it. Nothing in it may depend on a document other than this description.
