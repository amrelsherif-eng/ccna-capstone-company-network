# CCNA Project - Idea 1 Company: the build book

This is the build book for the CCNA project: Idea 1, Company, with a Cairo main branch and an Alexandria second branch. It walks the whole Packet Tracer build from an empty workspace to a tested network, one small step at a time. Every step has a number you and I can quote at each other in chat: **3.4** means Phase 3, Step 4, and there is only ever one step with that number.

**How to work through it.** Do the steps in order and do not skip ahead: each phase ends with a verification gate that must pass before the next phase means anything. After each step, read the line marked *You should see* and compare it with your screen. Where a step says *Screenshot*, take one and keep it - the screenshots are the evidence you show at the end.

**What you need.** Cisco Packet Tracer 9.0.1 (the version this build was made and tested on; the labels are close in 8.x) on a machine that can open a 34-device project, an empty workspace, and this book. The whole build is roughly three to four hours of clicking and typing, spread over 12 phases.

**Two decisions already made, applied throughout.** First: the WLC management interface uses **Management VLAN Identifier 0**, because its switch port is untagged on native VLAN 10; setting it to 10 would tag the management frames and the controller would disappear. Second: if Packet Tracer rejects `passive-interface` inside `ipv6 router ospf`, drop that one line and carry on - there is no OSPFv3 neighbour on VLAN 10, so nothing on the wire changes.

**Assumptions the book states rather than hides.** The laptops use the **WPC300N** wireless module, because the older PT-LAPTOP-NM-1W does not do WPA2-PSK in Packet Tracer. The LAP-PT access points ship unpowered, so Phase 1 physically plugs their power adapter in. The switches are 2960-24TT; if your build only offers a 3560, add `switchport trunk encapsulation dot1q` immediately before every `switchport trunk` line that sets the mode. The controller web GUI login is **admin / Admin@123** on both controllers: the design document does not fix it, so this book states it as an assumption. Interface names are written short (`g0/0`, `fa0/8`), which Packet Tracer accepts.

**Values.** Every hostname, address, mask, prefix, VLAN, password, SSID, DHCP pool and access-list line comes from the project description, and was checked against the final build plan line by line: **no value differs**. The only differences are formatting - the plan writes interface names in full (`GigabitEthernet0/0`) and ends each step with `copy running-config startup-config`, which saving the .pkt file replaces as long as nobody power cycles the devices.

> Before you ever click Power Cycle Devices, run `copy running-config startup-config` on all nine routers and switches, and click **Save Configuration** in both controllers. Without that, a power cycle erases them.

**Total: 208 numbered steps** across 12 phases, then three appendices: the full configuration of each device, the ten-requirement checklist, and the troubleshooting table.

## Phase 1 - Workspace, devices, modules, power and cabling

Goal: build the physical network. Place all 34 devices, install a wireless module in the six laptops, power the six access points, lay out the workspace so each laptop is nearest its own AP, and cable 30 copper links. Nothing is configured in this phase - only hardware and cables.

### Step 1.1 - Packet Tracer - Options

Open Packet Tracer on an empty workspace. Go to Options > Preferences > Interface and tick **Always Show Port Labels in Logical Workspace**, then OK. This single setting is what lets you read every port name on the canvas for the rest of the build.

**You should see:** The workspace is empty and the port labels toggle is ticked in Preferences.

**Screenshot:** take one here and keep it.

### Step 1.2 - 4 Routers (2911)

From the bottom-left Device-Type box choose Network Devices > Routers and drag four **2911** routers onto the canvas. Click each label under the icon and rename them exactly: `Cairo-R1`, `Cairo-R2`, `Alex-R1`, `ISP`.

**You should see:** Four 2911 routers on the canvas with those four names, in that order left to right.

**Screenshot:** take one here and keep it.

### Step 1.3 - 5 Switches (2960-24TT)

Place five **2960-24TT** switches (Network Devices > Switches) and rename them exactly: `SW-C1`, `SW-C2`, `SW-C3`, `SW-A1`, `SW-A2`.

**You should see:** Five switches named SW-C1, SW-C2, SW-C3 on the Cairo side and SW-A1, SW-A2 on the Alexandria side.

### Step 1.4 - 2 Wireless LAN Controllers (WLC-2504)

Place two **WLC-2504** controllers (Network Devices > Wireless Devices) and rename them `WLC-Cairo` and `WLC-Alex`.

**You should see:** Two WLC-2504 icons named WLC-Cairo and WLC-Alex.

### Step 1.5 - 6 Access Points (LAP-PT)

Place six **LAP-PT** access points (Network Devices > Wireless Devices) and rename them `AP-C1`, `AP-C2`, `AP-C3`, `AP-C4`, `AP-A1`, `AP-A2`. Do not use Access-Point-PT anywhere: that model never joins a controller.

**You should see:** Six LAP-PT icons with those names. The icon shows a small antenna, not a standalone AP box.

> If you accidentally placed Access-Point-PT, delete it now and place LAP-PT instead.

### Step 1.6 - Server and 10 PCs

Place one **Server-PT** and ten **PC-PT** (End Devices > End Devices). Rename the server `Server` and the PCs exactly: `PC-C1`, `PC-C2`, `PC-C3`, `PC-C4`, `PC-C5`, `PC-C6`, `PC-A1`, `PC-A2`, `PC-A3`, `PC-A4`.

**You should see:** Eleven end devices: one Server and ten PCs, all named.

### Step 1.7 - 6 Laptops

Place six **Laptop-PT** (End Devices) and rename them `LAP-C1`, `LAP-C2`, `LAP-C3`, `LAP-C4`, `LAP-A1`, `LAP-A2`. Total on the canvas must now be 34 devices: 4 routers, 5 switches, 2 controllers, 6 APs, 1 server, 10 PCs, 6 laptops.

**You should see:** 34 devices on the canvas. Count them before you continue.

**Screenshot:** take one here and keep it.

### Step 1.8 - Workspace layout - Cairo cluster

Arrange the Cairo devices in one clear block on the left half: Cairo-R1 and Cairo-R2 at the top, SW-C1 under them, SW-C2 and SW-C3 below that, then the Server, WLC-Cairo, AP-C1..AP-C4, PC-C1..PC-C6. Keep at least three icon widths between AP-C1, AP-C2, AP-C3 and AP-C4, and place each laptop directly beside its own AP: LAP-C1 next to AP-C1, LAP-C2 next to AP-C2, LAP-C3 next to AP-C3, LAP-C4 next to AP-C4.

**You should see:** Each of the four Cairo laptops is visibly closer to its own AP than to any other AP.

> Packet Tracer pairs a laptop with the AP that has the strongest signal, and it measures that in the **Physical** view, not on the logical canvas. In the Physical view move each AP next to its own laptop and away from the others, and in the AP's Config > Port 1 lower Coverage Range from 250 m so that no other laptop is inside it. The committed files use 12 m.

### Step 1.9 - Workspace layout - Alexandria cluster

Arrange the Alexandria devices in a separate block on the right half: Alex-R1, SW-A1, SW-A2, WLC-Alex, AP-A1, AP-A2, PC-A1..PC-A4. Put LAP-A1 beside AP-A1 and LAP-A2 beside AP-A2, and keep both Alexandria APs far from the Cairo APs.

**You should see:** Two visually separate branches, and each Alexandria laptop sits beside its own AP.

**Screenshot:** take one here and keep it.

### Step 1.10 - Laptops LAP-C1 to LAP-C4 - install the WPC300N module

Do this on each of the four Cairo laptops: click the laptop > **Physical** tab > click the power button on the chassis so the green LED goes off > drag the installed Ethernet module out to the MODULES list > click **WPC300N** in the list > drag it into the empty slot > click the power button again so the LED comes back on > close the window.

**You should see:** On each laptop, Config tab shows **Wireless0** under INTERFACE and no FastEthernet0.

> The older PT-LAPTOP-NM-1W module does not support WPA2-PSK in Packet Tracer. Use WPC300N only.

### Step 1.11 - Laptops LAP-A1 and LAP-A2 - install the WPC300N module

Repeat the same seven actions on LAP-A1 and LAP-A2: power off, swap the Ethernet module for **WPC300N**, power on.

**You should see:** Both Alexandria laptops show Wireless0 and no FastEthernet0.

### Step 1.12 - Access points AP-C1 to AP-C4 - connect the power adapter

On each of the four Cairo APs: click the AP > **Physical** tab > drag the **AC Power Adapter** from the bottom-right pane into the round power port on the AP chassis > close the window.

**You should see:** Open each AP > Config > Global > Settings: the pane is active and does not say Device must be powered on.

### Step 1.13 - Access points AP-A1 and AP-A2 - connect the power adapter

Same action on AP-A1 and AP-A2: Physical tab, drag the AC Power Adapter into the power port.

**You should see:** Both Alexandria APs are powered: their Config panes are active.

### Step 1.14 - Cable 1 - Cairo-R1 to ISP

Pick the **Copper Cross-Over** cable (Connections, the lightning bolt) and click `Cairo-R1` then `GigabitEthernet0/0`, then `ISP` then `GigabitEthernet0/0`. Router-to-router links use cross-over cable.

**You should see:** The link comes up green within a few seconds (the addresses are not configured yet, so green means the cable is right).

### Step 1.15 - Cable 2 - Cairo-R1 to Cairo-R2

Copper Cross-Over: `Cairo-R1` `GigabitEthernet0/1` to `Cairo-R2` `GigabitEthernet0/1`.

**You should see:** Link light green on both ends.

### Step 1.16 - Cable 3 - Cairo-R2 to Alex-R1 (the Cairo-Alex WAN)

Copper Cross-Over: `Cairo-R2` `GigabitEthernet0/2` to `Alex-R1` `GigabitEthernet0/1`.

**You should see:** Link light green on both ends.

### Step 1.17 - Cable 4 - Cairo-R2 to SW-C1

Switch to **Copper Straight-Through**: `Cairo-R2` `GigabitEthernet0/0` to `SW-C1` `GigabitEthernet0/1`. This is the router-on-a-stick trunk.

**You should see:** Link light green on both ends.

### Step 1.18 - Cable 5 - Alex-R1 to SW-A1

Copper Straight-Through: `Alex-R1` `GigabitEthernet0/0` to `SW-A1` `GigabitEthernet0/1`.

**You should see:** Link light green on both ends.

### Step 1.19 - Cables 6 and 7 - EtherChannel Po1 (SW-C1 to SW-C2)

Two **Copper Cross-Over** cables, switch to switch: `SW-C1` `FastEthernet0/1` to `SW-C2` `FastEthernet0/1`, and `SW-C1` `FastEthernet0/2` to `SW-C2` `FastEthernet0/2`. Both links belong to channel Po1.

**You should see:** Both links green. They may stay orange until STP converges after the switch configuration.

### Step 1.20 - Cables 8 and 9 - EtherChannel Po2 (SW-C1 to SW-C3)

Two **Copper Cross-Over** cables: `SW-C1` `FastEthernet0/3` to `SW-C3` `FastEthernet0/1`, and `SW-C1` `FastEthernet0/4` to `SW-C3` `FastEthernet0/2`. Channel Po2.

**You should see:** Both links green.

### Step 1.21 - Cables 10 and 11 - EtherChannel Po3 (SW-A1 to SW-A2)

Two **Copper Cross-Over** cables: `SW-A1` `FastEthernet0/1` to `SW-A2` `FastEthernet0/1`, and `SW-A1` `FastEthernet0/2` to `SW-A2` `FastEthernet0/2`. Channel Po3.

**You should see:** Both links green.

### Step 1.22 - Cable 12 - Server to SW-C1

Copper Straight-Through: `Server` `FastEthernet0` to `SW-C1` `FastEthernet0/10`.

**You should see:** Link light green on both ends.

### Step 1.23 - Cable 13 - WLC-Cairo to SW-C1

Copper Straight-Through: `WLC-Cairo` port `GigabitEthernet1` (shown as Gig1 or Port 1 depending on your build) to `SW-C1` `FastEthernet0/11`.

**You should see:** Link light green. If it stays red, replace the cable with Copper Cross-Over - some builds need that on the controller.

### Step 1.24 - Cable 14 - WLC-Alex to SW-A1

Copper Straight-Through: `WLC-Alex` port `GigabitEthernet1` to `SW-A1` `FastEthernet0/11`.

**You should see:** Link light green.

### Step 1.25 - Cables 15-18 - the four Cairo access points

Four **Copper Straight-Through** cables: `AP-C1` to `SW-C1` `FastEthernet0/21`, `AP-C2` to `SW-C1` `FastEthernet0/22`, `AP-C3` to `SW-C3` `FastEthernet0/21`, `AP-C4` to `SW-C3` `FastEthernet0/22`. The AP has one Ethernet port, labelled Port 1.

**You should see:** Four green links, one per AP.

### Step 1.26 - Cables 19 and 20 - the two Alexandria access points

Two **Copper Straight-Through** cables: `AP-A1` to `SW-A1` `FastEthernet0/21`, and `AP-A2` to `SW-A2` `FastEthernet0/21`.

**You should see:** Two green links.

### Step 1.27 - Cable - PC-C1 to SW-C3

Copper Straight-Through: `PC-C1` `FastEthernet0` to `SW-C3` `FastEthernet0/6`.

**You should see:** Link light green on both ends.

### Step 1.28 - Cable - PC-C2 to SW-C3

Copper Straight-Through: `PC-C2` `FastEthernet0` to `SW-C3` `FastEthernet0/7`.

**You should see:** Link light green on both ends.

### Step 1.29 - Cable - PC-C3 to SW-C3

Copper Straight-Through: `PC-C3` `FastEthernet0` to `SW-C3` `FastEthernet0/8`.

**You should see:** Link light green on both ends.

### Step 1.30 - Cable - PC-C4 to SW-C2

Copper Straight-Through: `PC-C4` `FastEthernet0` to `SW-C2` `FastEthernet0/6`.

**You should see:** Link light green on both ends.

### Step 1.31 - Cable - PC-C5 to SW-C2

Copper Straight-Through: `PC-C5` `FastEthernet0` to `SW-C2` `FastEthernet0/7`.

**You should see:** Link light green on both ends.

### Step 1.32 - Cable - PC-C6 to SW-C2

Copper Straight-Through: `PC-C6` `FastEthernet0` to `SW-C2` `FastEthernet0/8`.

**You should see:** Link light green on both ends.

### Step 1.33 - Cable - PC-A1 to SW-A1

Copper Straight-Through: `PC-A1` `FastEthernet0` to `SW-A1` `FastEthernet0/6`.

**You should see:** Link light green on both ends.

### Step 1.34 - Cable - PC-A2 to SW-A1

Copper Straight-Through: `PC-A2` `FastEthernet0` to `SW-A1` `FastEthernet0/7`.

**You should see:** Link light green on both ends.

### Step 1.35 - Cable - PC-A3 to SW-A2

Copper Straight-Through: `PC-A3` `FastEthernet0` to `SW-A2` `FastEthernet0/6`.

**You should see:** Link light green on both ends.

### Step 1.36 - Cable - PC-A4 to SW-A2

Copper Straight-Through: `PC-A4` `FastEthernet0` to `SW-A2` `FastEthernet0/7`.

**You should see:** Link light green on both ends.

### Step 1.37 - Phase 1 verification gate

Before going on, verify the physical build. Count 34 devices. Count the wired links: 3 router-to-router WAN links, 2 router-to-switch links, 6 EtherChannel cables, 1 server link, 2 controller links, 6 access-point links and 10 PC links - 30 copper cables in total, plus 6 wireless associations that have no cable. Then hover over every link: all must be green except the switch-to-switch links that may still be orange until STP converges.

**You should see:** 34 devices, 30 copper cables, every link green or orange-for-now, and no red link anywhere.

**Screenshot:** take one here and keep it.

### Step 1.38 - Phase 1 save point

Save the file as `Company-Phase1.pkt` (File > Save As). Use this naming for every phase: `Company-Phase2.pkt`, `Company-Phase3.pkt`, and so on, so you can always go back one phase without losing the work.

**You should see:** The file Company-Phase1.pkt exists and reopens with all 34 devices in place.

## Phase 2 - Basic settings on all nine network devices

Goal: requirement 1. On the four routers and the five switches set the hostname, enable secret, console password with login, banner, a local admin user, domain name, an RSA key and SSH-only VTY lines. No VLANs and no addresses yet.

### Step 2.1 - Cairo-R1

Click `Cairo-R1` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname Cairo-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `Cairo-R1(config)#` and then `Cairo-R1#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

> If the key command complains that the domain name is missing, the ip domain-name line did not land: re-paste it, then run the key command again.

**Screenshot:** take one here and keep it.

### Step 2.2 - Cairo-R2

Click `Cairo-R2` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname Cairo-R2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `Cairo-R2(config)#` and then `Cairo-R2#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

> If the key command complains that the domain name is missing, the ip domain-name line did not land: re-paste it, then run the key command again.

### Step 2.3 - Alex-R1

Click `Alex-R1` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname Alex-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `Alex-R1(config)#` and then `Alex-R1#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

> If the key command complains that the domain name is missing, the ip domain-name line did not land: re-paste it, then run the key command again.

### Step 2.4 - ISP

Click `ISP` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname ISP
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `ISP(config)#` and then `ISP#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

> If the key command complains that the domain name is missing, the ip domain-name line did not land: re-paste it, then run the key command again.

### Step 2.5 - SW-C1

Click `SW-C1` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname SW-C1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `SW-C1(config)#` and then `SW-C1#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

### Step 2.6 - SW-C2

Click `SW-C2` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname SW-C2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `SW-C2(config)#` and then `SW-C2#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

### Step 2.7 - SW-C3

Click `SW-C3` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname SW-C3
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `SW-C3(config)#` and then `SW-C3#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

### Step 2.8 - SW-A1

Click `SW-A1` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname SW-A1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `SW-A1(config)#` and then `SW-A1#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

### Step 2.9 - SW-A2

Click `SW-A2` > **CLI** tab. If the prompt shows a configuration dialog, type `no` and press Enter. Paste the whole block below. The `crypto key generate rsa` command asks for a modulus, and the block already answers `1024` on the next line, so paste it as one piece.

```
enable
configure terminal
hostname SW-A2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**You should see:** The prompt ends with `SW-A2(config)#` and then `SW-A2#` after `end`. Run `show crypto key mypubkey rsa` and you see a key of 1024 bits.

### Step 2.10 - Phase 2 verification gate

On each of the nine devices run `show run | include hostname|enable secret|domain` and `show crypto key mypubkey rsa`. Then, on Cairo-R1 only, prove Telnet is gone: from the CLI type `telnet 192.168.250.2`. It must fail, because the VTY lines accept SSH only.

**You should see:** Nine devices with the right hostname, enable secret and domain; a 1024-bit key on each; the Telnet attempt refused.

> The full SSH login test needs an IP address on the device, so it happens in Phase 5 step 5.12, from Cairo-R2 to a switch management address.

**Screenshot:** take one here and keep it.

### Step 2.11 - Phase 2 save point

Save as `Company-Phase2.pkt`.

**You should see:** File saved. Reopening it shows the same hostnames in every CLI.

## Phase 3 - VLANs, EtherChannels, trunks, access ports, PortFast and switch management

Goal: requirements 2, 3 and part of 10. On the three Cairo switches and the two Alexandria switches create VLAN 10 and 20, build the three LACP EtherChannels, trunk the router and controller uplinks, put every device port in its VLAN, enable PortFast on PC ports only, and give each switch its management address and default gateway.

### Step 3.1 - SW-C1 - create VLAN 10 and VLAN 20

On the `SW-C1` CLI, create both VLANs with their names.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**You should see:** `show vlan brief` lists VLAN 10 Management and VLAN 20 Employees as active.

### Step 3.2 - SW-C1 - EtherChannel Po1 towards SW-C2

Configure Fa0/1 and Fa0/2 as a trunk EtherChannel in LACP active mode.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
```

**You should see:** `show etherchannel summary` shows Po1(SU) with two bundled ports (flag P).

> The other end (SW-C2) is not configured yet, so Po1 may show as down until step 3.8. That is expected.

### Step 3.3 - SW-C1 - EtherChannel Po2 towards SW-C3

Configure Fa0/3 and Fa0/4 as the second LACP trunk channel.

```
configure terminal
interface range fa0/3-4
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
```

**You should see:** `show etherchannel summary` shows Po2(SU) with two bundled ports.

### Step 3.4 - SW-C1 - trunk to the router on G0/1

Make the uplink to Cairo-R2 a trunk carrying VLAN 10 and 20, native VLAN 1.

```
configure terminal
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
```

**You should see:** `show interfaces trunk` lists GigabitEthernet0/1 with VLANs 10 and 20 allowed and forwarding.

### Step 3.5 - SW-C1 - access ports for the server and AP-C1, AP-C2

Put Fa0/10 (server), Fa0/21 (AP-C1) and Fa0/22 (AP-C2) in VLAN 10. No PortFast here: these are infrastructure ports, not PC ports. The two AP ports become trunks in step 8.9.

```
configure terminal
interface range fa0/10, fa0/21-22
switchport mode access
switchport access vlan 10
exit
```

**You should see:** `show vlan brief` puts Fa0/10, Fa0/21 and Fa0/22 under VLAN 10.

### Step 3.6 - SW-C1 - management address and default gateway

Give the switch its management address on VLAN 10 and point it at the Cairo gateway.

```
configure terminal
interface vlan 10
ip address 192.168.10.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**You should see:** `show ip interface brief` shows Vlan10 up/up with 192.168.10.11.

**Screenshot:** take one here and keep it.

### Step 3.7 - SW-C2 - create VLAN 10 and VLAN 20

Same VLAN creation on the Cairo employee switch.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**You should see:** Both VLANs active in `show vlan brief`.

### Step 3.8 - SW-C2 - EtherChannel Po1 towards SW-C1

Configure the other end of Po1 with the same channel number and the same LACP mode.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
```

**You should see:** On both SW-C1 and SW-C2, `show etherchannel summary` now shows Po1(SU) with two bundled members.

### Step 3.9 - SW-C2 - access ports for PC-C4, PC-C5, PC-C6

Put Fa0/6, Fa0/7 and Fa0/8 in VLAN 20 with PortFast, because these are the three employee PC ports.

```
configure terminal
interface range fa0/6-8
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
```

**You should see:** `show vlan brief` puts the three ports under VLAN 20, and `show spanning-tree interface fa0/6 detail` shows PortFast enabled.

### Step 3.10 - SW-C2 - management address and default gateway

Management address 192.168.10.12 on VLAN 10, gateway 192.168.10.1.

```
configure terminal
interface vlan 10
ip address 192.168.10.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**You should see:** Vlan10 up/up with 192.168.10.12.

### Step 3.11 - SW-C3 - create VLAN 10 and VLAN 20

Same VLAN creation on the Cairo management switch.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**You should see:** Both VLANs active.

### Step 3.12 - SW-C3 - EtherChannel Po2 towards SW-C1

Channel number 2, LACP active, same as the other end.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
```

**You should see:** Po2(SU) with two bundled members on both SW-C1 and SW-C3.

### Step 3.13 - SW-C3 - access ports for PC-C1, PC-C2, PC-C3

Fa0/6, Fa0/7 and Fa0/8 go into VLAN 10 with PortFast: these are the three management PCs.

```
configure terminal
interface range fa0/6-8
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
```

**You should see:** Three ports under VLAN 10 with PortFast enabled.

### Step 3.14 - SW-C3 - access ports for AP-C3 and AP-C4

Fa0/21 and Fa0/22 into VLAN 10, no PortFast. They become trunks in step 8.9.

```
configure terminal
interface range fa0/21-22
switchport mode access
switchport access vlan 10
exit
```

**You should see:** Both AP ports in VLAN 10.

### Step 3.15 - SW-C3 - management address and default gateway

Management address 192.168.10.13 on VLAN 10, gateway 192.168.10.1.

```
configure terminal
interface vlan 10
ip address 192.168.10.13 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**You should see:** Vlan10 up/up with 192.168.10.13.

### Step 3.16 - SW-C1 - trunk to WLC-Cairo on Fa0/11

The controller port must be a trunk with **native VLAN 10**, because the controller's management traffic is untagged and its wireless clients are tagged VLAN 20.

```
configure terminal
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**You should see:** `show interfaces trunk` lists Fa0/11 with native VLAN 10 and VLANs 10 and 20 allowed.

### Step 3.17 - SW-A1 - create VLAN 10 and VLAN 20

Same VLAN creation on the Alexandria distribution switch.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**You should see:** Both VLANs active.

### Step 3.18 - SW-A1 - EtherChannel Po3 towards SW-A2

Channel number 3, LACP active.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
```

**You should see:** Po3(SU) appears; it may stay down until step 3.24.

### Step 3.19 - SW-A1 - trunk to Alex-R1 on G0/1

Trunk carrying VLAN 10 and 20, native VLAN 1.

```
configure terminal
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
```

**You should see:** `show interfaces trunk` lists GigabitEthernet0/1 with VLANs 10 and 20.

### Step 3.20 - SW-A1 - trunk to WLC-Alex on Fa0/11

Trunk with native VLAN 10 and both VLANs allowed, exactly like the Cairo controller port.

```
configure terminal
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**You should see:** Fa0/11 trunk with native VLAN 10.

### Step 3.21 - SW-A1 - access ports for PC-A1 and PC-A2

Fa0/6 and Fa0/7 into VLAN 10 with PortFast: the two Alexandria management PCs.

```
configure terminal
interface range fa0/6-7
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
```

**You should see:** Both ports under VLAN 10 with PortFast enabled.

### Step 3.22 - SW-A1 - access port for AP-A1 on Fa0/21

Fa0/21 into VLAN 10, no PortFast. It becomes a trunk in step 8.18.

```
configure terminal
interface range fa0/21
switchport mode access
switchport access vlan 10
exit
```

**You should see:** Fa0/21 in VLAN 10.

### Step 3.23 - SW-A1 - management address and default gateway

Management address 192.168.110.11 on VLAN 10, gateway 192.168.110.1.

```
configure terminal
interface vlan 10
ip address 192.168.110.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
end
```

**You should see:** Vlan10 up/up with 192.168.110.11.

### Step 3.24 - SW-A2 - create VLANs and EtherChannel Po3

Create both VLANs on SW-A2, then configure the second end of channel Po3 on Fa0/1-2.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
```

**You should see:** Po3(SU) with two bundled members on both SW-A1 and SW-A2.

### Step 3.25 - SW-A2 - access ports for PC-A3 and PC-A4

Fa0/6 and Fa0/7 into VLAN 20 with PortFast: the two Alexandria employee PCs.

```
configure terminal
interface range fa0/6-7
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
```

**You should see:** Both ports under VLAN 20 with PortFast enabled.

### Step 3.26 - SW-A2 - access port for AP-A2 on Fa0/21

Fa0/21 into VLAN 10, no PortFast. It becomes a trunk in step 8.18.

```
configure terminal
interface range fa0/21
switchport mode access
switchport access vlan 10
exit
```

**You should see:** Fa0/21 in VLAN 10.

### Step 3.27 - SW-A2 - management address and default gateway

Management address 192.168.110.12 on VLAN 10, gateway 192.168.110.1.

```
configure terminal
interface vlan 10
ip address 192.168.110.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
end
```

**You should see:** Vlan10 up/up with 192.168.110.12.

### Step 3.28 - Phase 3 verification gate

Run these five commands on every switch: `show vlan brief`, `show etherchannel summary`, `show interfaces trunk`, `show ip interface brief`, and `show spanning-tree interface fa0/6 detail` on the switches that have PCs. Then click Fast Forward Time (the >> button, or Alt+D) two or three times so STP and LACP settle before you judge anything.

**You should see:** VLAN 10 and 20 on all five switches; Po1, Po2 and Po3 each SU with two members; trunks showing VLANs 10 and 20 (and Fa0/11 native 10 on the controller ports); all five SVIs up with their management address; PortFast only on PC ports.

**Screenshot:** take one here and keep it.

### Step 3.29 - Phase 3 save point

Save as `Company-Phase3.pkt`.

**You should see:** Saved. Nothing on the canvas changed - only the switch configuration.

## Phase 4 - Inter-VLAN routing on Cairo-R2 and Alex-R1 (router-on-a-stick)

Goal: requirement 2. Turn the two branch routers into dot1q gateways, one subinterface per VLAN, so VLAN 10 and VLAN 20 can reach each other inside a branch and reach the router.

### Step 4.1 - Cairo-R2 - bring up the trunk interface G0/0

The physical interface must be up before its subinterfaces matter. It gets no IP address itself.

```
configure terminal
interface g0/0
no ip address
no shutdown
exit
```

**You should see:** `show ip interface brief` shows GigabitEthernet0/0 as up/up with no IP address (unassigned).

### Step 4.2 - Cairo-R2 - VLAN 10 gateway on G0/0.10

Create the dot1q subinterface for VLAN 10 with the Cairo management gateway address.

```
configure terminal
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

**You should see:** `show ip interface brief` shows GigabitEthernet0/0.10 up/up with 192.168.10.1.

**Screenshot:** take one here and keep it.

### Step 4.3 - Cairo-R2 - VLAN 20 gateway on G0/0.20

The second subinterface carries the employee VLAN.

```
configure terminal
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
```

**You should see:** GigabitEthernet0/0.20 up/up with 192.168.20.1, and `show ip route` now lists 192.168.10.0/24 and 192.168.20.0/24 as connected.

### Step 4.4 - Alex-R1 - bring up the trunk interface G0/0

Same pattern on the Alexandria router.

```
configure terminal
interface g0/0
no ip address
no shutdown
exit
```

**You should see:** GigabitEthernet0/0 up/up with no address.

### Step 4.5 - Alex-R1 - VLAN 10 gateway on G0/0.10

Alexandria management gateway.

```
configure terminal
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.110.1 255.255.255.0
no shutdown
exit
```

**You should see:** GigabitEthernet0/0.10 up/up with 192.168.110.1.

### Step 4.6 - Alex-R1 - VLAN 20 gateway on G0/0.20

Alexandria employee gateway.

```
configure terminal
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.120.1 255.255.255.0
no shutdown
exit
```

**You should see:** GigabitEthernet0/0.20 up/up with 192.168.120.1.

### Step 4.7 - Phase 4 verification gate

On Cairo-R2 and Alex-R1 run `show ip interface brief` and `show ip route`. Four subinterfaces must be up/up across the two routers, and each router must show its two VLAN subnets as connected routes.

**You should see:** Four subinterfaces up with their gateway addresses, four connected /24 routes, and no IP address on either physical G0/0.

> The cross-VLAN ping needs the PCs to have addresses, so it comes after DHCP in Phase 7.

**Screenshot:** take one here and keep it.

### Step 4.8 - Phase 4 save point

Save as `Company-Phase4.pkt`.

**You should see:** Saved.

## Phase 5 - WAN point-to-point links and loopback interfaces

Goal: give the three router-to-router links and the Internet link their /30 addresses, add a /32 loopback to each router for the OSPF router-id, and prove every link answers. Requirement 8 depends on this phase.

### Step 5.1 - Cairo-R1 - Internet-facing interface G0/0

Address the link towards the ISP router. This interface will also become the NAT outside interface in Phase 6.

```
configure terminal
interface g0/0
ip address 192.168.250.9 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/0 up/up with 192.168.250.9/30.

### Step 5.2 - Cairo-R1 - link to Cairo-R2 on G0/1

The internal transit link to the branch router.

```
configure terminal
interface g0/1
ip address 192.168.250.1 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/1 up/up with 192.168.250.1/30.

### Step 5.3 - Cairo-R1 - loopback 0

The loopback is the OSPF router-id. It must be a /32 and it must exist before OSPF is configured.

```
configure terminal
interface loopback 0
ip address 192.168.255.1 255.255.255.255
exit
```

**You should see:** `show ip interface brief` shows Loopback0 up/up with 192.168.255.1.

### Step 5.4 - Cairo-R2 - link to Cairo-R1 on G0/1

The other end of the internal transit link.

```
configure terminal
interface g0/1
ip address 192.168.250.2 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/1 up/up with 192.168.250.2/30.

### Step 5.5 - Cairo-R2 - Cairo-Alex WAN on G0/2

The link that connects the main branch to Alexandria.

```
configure terminal
interface g0/2
ip address 192.168.250.5 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/2 up/up with 192.168.250.5/30.

### Step 5.6 - Cairo-R2 - loopback 0

Second router-id, same pattern.

```
configure terminal
interface loopback 0
ip address 192.168.255.2 255.255.255.255
exit
```

**You should see:** Loopback0 up/up with 192.168.255.2.

### Step 5.7 - Alex-R1 - Cairo-Alex WAN on G0/1

The Alexandria end of the WAN link.

```
configure terminal
interface g0/1
ip address 192.168.250.6 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/1 up/up with 192.168.250.6/30.

### Step 5.8 - Alex-R1 - loopback 0

Third router-id.

```
configure terminal
interface loopback 0
ip address 192.168.255.3 255.255.255.255
exit
```

**You should see:** Loopback0 up/up with 192.168.255.3.

### Step 5.9 - ISP - interface G0/0

The simulated Internet router takes the other end of the Cairo-R1 link.

```
configure terminal
interface g0/0
ip address 192.168.250.10 255.255.255.252
no shutdown
exit
```

**You should see:** GigabitEthernet0/0 up/up with 192.168.250.10/30.

### Step 5.10 - ISP - loopback 0 as 8.8.8.8

This loopback stands in for a server on the Internet. It is what the Internet test pings later.

```
configure terminal
interface loopback 0
ip address 8.8.8.8 255.255.255.255
exit
```

**You should see:** Loopback0 up/up with 8.8.8.8/32.

### Step 5.11 - Phase 5 verification gate - the links answer each other

Run these pings from the router CLIs, in this order: on Cairo-R1 `ping 192.168.250.2` and `ping 192.168.250.10`; on Cairo-R2 `ping 192.168.250.1` and `ping 192.168.250.6`; on Alex-R1 `ping 192.168.250.5`.

**You should see:** All five pings succeed with 5/5 replies. A failure here means a wrong address or an interface still shut down, and it must be fixed before OSPF.

**Screenshot:** take one here and keep it.

### Step 5.12 - SSH login test from Cairo-R2 to SW-C1

From the Cairo-R2 CLI, try `ssh -l admin 192.168.10.11` and enter `Admin@123`. Then try `telnet 192.168.10.11` and watch it fail.

**You should see:** SSH asks for the password and lands on `SW-C1#`; the Telnet attempt is refused. That proves requirement 1's SSH-only rule and proves the switch management addresses from Phase 3 work.

> If SSH is refused, the switch has no route back to 192.168.250.2: check `ip default-gateway` on SW-C1 and the Cairo-R2 subinterface addresses.

**Screenshot:** take one here and keep it.

### Step 5.13 - Phase 5 save point

Save as `Company-Phase5.pkt`.

**You should see:** Saved.

## Phase 6 - OSPF area 0, the default route and NAT overload

Goal: requirements 8 and 9. Build one OSPF process in area 0 across the three routers with the loopbacks as router-ids, put the static default route on Cairo-R1, advertise it into OSPF, and translate the company addresses with NAT overload on the way out.

### Step 6.1 - Cairo-R1 - the static default route

Point the edge router at the ISP address. Without this line there is no Internet path at all.

```
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.250.10
end
```

**You should see:** `show ip route` shows `S* 0.0.0.0/0 [1/0] via 192.168.250.10`.

### Step 6.2 - Cairo-R1 - mark G0/1 as NAT inside

The inside interface is the one facing the company network.

```
configure terminal
interface g0/1
ip nat inside
exit
```

**You should see:** `show run interface g0/1` contains `ip nat inside`.

### Step 6.3 - Cairo-R1 - mark G0/0 as NAT outside

The outside interface is the one facing the ISP.

```
configure terminal
interface g0/0
ip nat outside
exit
```

**You should see:** `show run interface g0/0` contains `ip nat outside`.

### Step 6.4 - Cairo-R1 - the access list that defines what gets translated

One line permits the whole 192.168.0.0/16 company block.

```
configure terminal
access-list 1 permit 192.168.0.0 0.0.255.255
exit
```

**You should see:** `show access-lists` shows `permit 192.168.0.0, wildcard bits 0.0.255.255`.

### Step 6.5 - Cairo-R1 - NAT overload on the outside interface

Translate every permitted source to the single outside address 192.168.250.9.

```
configure terminal
ip nat inside source list 1 interface g0/0 overload
end
```

**You should see:** `show ip nat translations` is empty until traffic flows - that is normal. The command is accepted with no error.

### Step 6.6 - Cairo-R1 - the OSPF process

Router-id from the loopback, the transit network, the loopback network, and the loopback made passive.

```
configure terminal
router ospf 1
router-id 192.168.255.1
network 192.168.250.0 0.0.0.3 area 0
network 192.168.255.1 0.0.0.0 area 0
passive-interface loopback 0
exit
```

**You should see:** `show ip protocols` shows Router ID 192.168.255.1 and OSPF process 1.

### Step 6.7 - Cairo-R1 - advertise the default route into OSPF

This is what puts the default route inside the other two routers. No `always` keyword: the static route already exists.

```
configure terminal
router ospf 1
default-information originate
exit
```

**You should see:** No error. On Cairo-R2 later, `show ip route ospf` will show `O*E2 0.0.0.0/0`.

### Step 6.8 - Cairo-R2 - the OSPF process

Both transit links, both VLAN subnets, the loopback, and passives on the LAN side.

```
configure terminal
router ospf 1
router-id 192.168.255.2
network 192.168.250.0 0.0.0.3 area 0
network 192.168.250.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.255.2 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
```

**You should see:** `show ip ospf neighbor` shows Cairo-R1 (192.168.255.1) and Alex-R1 (192.168.255.3) in state FULL.

**Screenshot:** take one here and keep it.

### Step 6.9 - Alex-R1 - the OSPF process

Same pattern for the second branch.

```
configure terminal
router ospf 1
router-id 192.168.255.3
network 192.168.250.4 0.0.0.3 area 0
network 192.168.110.0 0.0.0.255 area 0
network 192.168.120.0 0.0.0.255 area 0
network 192.168.255.3 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
```

**You should see:** `show ip ospf neighbor` on Alex-R1 shows Cairo-R2 (192.168.255.2) FULL.

### Step 6.10 - Phase 6 verification gate

Check the routing and the Internet path: on Cairo-R2 `show ip ospf neighbor`, `show ip route ospf` and `show ip route 0.0.0.0`; on Alex-R1 the same three; then from Cairo-R1 `ping 8.8.8.8`.

**You should see:** Two neighbours FULL on Cairo-R2 and one on Alex-R1; O routes for the far branch; an `O*E2 0.0.0.0/0` entry on both; and the ping to 8.8.8.8 answers 5/5.

> The ping from Cairo-R1 itself does not prove NAT. NAT is proven later from a PC, because only traffic crossing the router is translated.

**Screenshot:** take one here and keep it.

### Step 6.11 - Phase 6 save point

Save as `Company-Phase6.pkt`.

**You should see:** Saved.

## Phase 7 - The central server: DHCP, DNS, HTTP, the relays and the wired PCs

Goal: requirements 4 and 5, plus the first end-to-end proof of requirements 1, 2 and 9. Address the server, build the four DHCP scopes, add the two DNS records, publish the web page, relay DHCP from the three remote subinterfaces, and put all ten wired PCs on DHCP.

### Step 7.1 - Server - static IPv4 settings

Click `Server` > **Desktop** > **IP Configuration** > select **Static** and fill in the four fields.

```
IPv4 Address:     192.168.10.10
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.10.1
DNS Server:       192.168.10.10
```

**You should see:** The IP Configuration window shows the address and the word Static; nothing is left on DHCP.

**Screenshot:** take one here and keep it.

### Step 7.2 - Server - switch the DHCP service on and neutralise the default pool

Click `Server` > **Services** > **DHCP**. Set the service to **On**, then open the built-in pool named serverPool, set its Maximum Number of Users to 0 and click Save. That stops an unconfigured pool from handing out addresses you did not plan.

**You should see:** The DHCP service shows On and serverPool shows 0 users.

### Step 7.3 - Server - DHCP scope Cairo-VLAN10

Still in Services > DHCP, fill the pool form and press **Add**.

```
Pool Name: Cairo-VLAN10
Default Gateway: 192.168.10.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.10.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**You should see:** Cairo-VLAN10 appears in the pool list with start address 192.168.10.101.

### Step 7.4 - Server - DHCP scope Cairo-VLAN20

Second pool for the Cairo employee VLAN.

```
Pool Name: Cairo-VLAN20
Default Gateway: 192.168.20.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.20.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**You should see:** Cairo-VLAN20 in the list.

### Step 7.5 - Server - DHCP scope Alex-VLAN10

Alexandria management pool.

```
Pool Name: Alex-VLAN10
Default Gateway: 192.168.110.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.110.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**You should see:** Alex-VLAN10 in the list.

### Step 7.6 - Server - DHCP scope Alex-VLAN20

Alexandria employee pool.

```
Pool Name: Alex-VLAN20
Default Gateway: 192.168.120.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.120.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**You should see:** Four pools now: Cairo-VLAN10, Cairo-VLAN20, Alex-VLAN10, Alex-VLAN20, all with DNS 192.168.10.10 and 100 users.

**Screenshot:** take one here and keep it.

### Step 7.7 - Server - DNS service and the www record

Click `Server` > **Services** > **DNS**. Set DNS Service to **On**, then add the first A record with the full name.

```
Name:     www.company.com
Type:     A Record
Address:  192.168.10.10
then click Add
```

**You should see:** The record list shows www.company.com pointing to 192.168.10.10.

**Screenshot:** take one here and keep it.

### Step 7.8 - Server - DNS record for the bare domain

Add the second record so a user who types only the domain also lands on the page.

```
Name:     company.com
Type:     A Record
Address:  192.168.10.10
then click Add
```

**You should see:** Two A records: www.company.com and company.com, both to 192.168.10.10.

### Step 7.9 - Server - the website itself

Click `Server` > **Services** > **HTTP**. Keep HTTP **On**, click **(edit)** next to index.html, delete everything in the editor and paste this page, then Save.

```
<html><body>
<h1>Company</h1>
<p>Cairo branch - main office</p>
<p>Alexandria branch - second office</p>
<p>www.company.com</p>
</body></html>
```

**You should see:** The file manager shows index.html with your text, and from any PC the browser shows this page at http://192.168.10.10.

**Screenshot:** take one here and keep it.

### Step 7.10 - Cairo-R2 - DHCP relay for the employee VLAN

The server is in VLAN 10, so only the VLAN 20 subinterface needs a relay inside Cairo.

```
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
```

**You should see:** `show run interface g0/0.20` contains the helper line.

### Step 7.11 - Alex-R1 - DHCP relay for the Alexandria management VLAN

Alexandria is a different subnet from the server, so both subinterfaces relay.

```
configure terminal
interface g0/0.10
ip helper-address 192.168.10.10
exit
```

**You should see:** The helper is on g0/0.10.

### Step 7.12 - Alex-R1 - DHCP relay for the Alexandria employee VLAN

Second helper on the same router.

```
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
```

**You should see:** Both Alexandria subinterfaces carry the helper; `show ip route` shows a route to 192.168.10.0/24 learned by OSPF.

**Screenshot:** take one here and keep it.

### Step 7.13 - Cairo PCs - switch the six PCs to DHCP

On each of `PC-C1`, `PC-C2`, `PC-C3`, `PC-C4`, `PC-C5`, `PC-C6`: open Desktop > IP Configuration and select **DHCP**. Wait for the address, then check it.

**You should see:** PC-C1..PC-C3 take 192.168.10.x, PC-C4..PC-C6 take 192.168.20.x, all with gateway of their VLAN and DNS 192.168.10.10.

> If a PC shows 169.254.x.x, its VLAN has no working relay: re-check steps 7.10 to 7.12 and that OSPF is up.

**Screenshot:** take one here and keep it.

### Step 7.14 - Alexandria PCs - switch the four PCs to DHCP

On each of `PC-A1`, `PC-A2`, `PC-A3`, `PC-A4`: Desktop > IP Configuration > **DHCP**.

**You should see:** PC-A1 and PC-A2 take 192.168.110.x, PC-A3 and PC-A4 take 192.168.120.x.

### Step 7.15 - Phase 7 verification gate - the first real end-to-end tests

From `PC-C1` (VLAN 10 in Cairo) run four commands: `ping 192.168.20.101` (the employee VLAN in the same branch), `ping 192.168.10.10` (the server), `ping 8.8.8.8` (the Internet through NAT) and then open the browser to `http://www.company.com`. Then from `PC-A3` run `ping 192.168.10.10` and open the same address in the browser.

**You should see:** All pings answer, the page opens by name from both branches, and `show ip nat translations` on Cairo-R1 shows the translated entries while the pings run.

**Screenshot:** take one here and keep it.

### Step 7.16 - Phase 7 save point

Save as `Company-Phase7.pkt`.

**You should see:** Saved.

## Phase 8 - The two wireless controllers, the six access points and the six laptops

Goal: requirement 6. Bring both controllers up with a management address, create the VLAN 20 employees dynamic interface on each, publish Company-WiFi with WPA2-PSK, get all six lightweight APs registered, and join the six laptops so each one sits on its own AP with an address from the VLAN 20 pool.

### Step 8.1 - WLC-Cairo - bootstrap management address

Click `WLC-Cairo` > **Config** tab > **INTERFACE** > **Management** and fill the four fields. The controller needs an address before its web GUI can be opened.

```
IP Address:       192.168.10.20
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.10.1
DNS Server:       192.168.10.10
```

**You should see:** From PC-C1: Desktop > Command Prompt, `ping 192.168.10.20` answers.

**Screenshot:** take one here and keep it.

### Step 8.2 - WLC-Cairo - first web login and admin account

On `PC-C1`: Desktop > **Web Browser**, go to `https://192.168.10.20` (if it will not load, try `http://192.168.10.20`). The first visit asks you to create the admin account.

```
Username:          admin
Password:          Admin@123
Confirm Password:  Admin@123
then click Start
```

**You should see:** The setup wizard opens with System Info as the first page.

> The design document does not fix the WLC GUI password, so this is a stated assumption: admin / Admin@123 on both controllers.

### Step 8.3 - WLC-Cairo - wizard page 1, system name

Type the controller name and press Next.

```
System Name: WLC-Cairo
```

**You should see:** The next page asks for the management interface details.

### Step 8.4 - WLC-Cairo - wizard page 2, management interface

Keep the management address and set **Management VLAN ID to 0**. Zero means the controller sends management traffic untagged, which matches the switch port we built with native VLAN 10.

```
IP Address:            192.168.10.20
Subnet Mask:           255.255.255.0
Default Gateway:       192.168.10.1
Management VLAN ID:    0
then click Next
```

**You should see:** The wizard moves to the wireless network page.

> Setting this field to 10 would tag the management frames and the controller would become unreachable. Keep it 0.

### Step 8.5 - WLC-Cairo - wizard page 3, the SSID and WPA2

Create the wireless network with the name and the WPA2 passphrase from the design.

```
Network Name (SSID):  Company-WiFi
Security:             WPA2 Personal
Passphrase:           Company@12345
Confirm Passphrase:   Company@12345
then Next > Next > Apply > OK
```

**You should see:** The controller applies the settings and restarts.

**Screenshot:** take one here and keep it.

### Step 8.6 - WLC-Cairo - log back in and open the advanced view

Click Fast Forward Time (>>) twice, then in PC-C1's browser open `https://192.168.10.20` again, log in, and click **Advanced** in the top right to get the full menu.

```
Username: admin
Password: Admin@123
then click Login, then Advanced
```

**You should see:** The full menu bar appears: MONITOR, WLANs, CONTROLLER, WIRELESS, MANAGEMENT, COMMANDS.

### Step 8.7 - WLC-Cairo - create the dynamic interface employees

In the controller GUI go to **CONTROLLER > Interfaces > New** and create the interface that will carry wireless clients into VLAN 20.

```
Interface Name:     employees
VLAN Identifier:    20
then click Apply
```

**You should see:** The Edit page for employees opens, asking for port, address, mask, gateway and DHCP server.

### Step 8.8 - WLC-Cairo - address the employees interface

Fill the dynamic interface fields exactly as below, then Apply and OK on the warning.

```
Port Number:           1
IP Address:            192.168.20.2
Netmask:               255.255.255.0
Gateway:               192.168.20.1
Primary DHCP Server:   192.168.10.10
then Apply, then OK
```

**You should see:** CONTROLLER > Interfaces lists management (192.168.10.20) and employees (192.168.20.2, VLAN 20).

**Screenshot:** take one here and keep it.

### Step 8.9 - WLC-Cairo - bind the WLAN to the employees interface

Open **WLANs**, click the WLAN ID of Company-WiFi, and on the **General** tab make sure it is enabled and points at employees. Then, on the **Advanced** tab, tick FlexConnect Local Switching and Local Auth, and turn the AP switch ports into trunks.

```
Profile Name:                  Company-WiFi
SSID:                          Company-WiFi
Status:                        Enabled (ticked)
Interface/Interface Group(G):  employees
then open the Advanced tab:
FlexConnect Local Switching:   Enabled (ticked)
FlexConnect Local Auth:        Enabled (ticked)
then click Apply

On SW-C1 and again on SW-C3:
configure terminal
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**You should see:** The WLAN page saves without a red error banner, and `show interfaces trunk` on SW-C1 and SW-C3 lists Fa0/21 and Fa0/22 with native VLAN 10.

> Why: with central switching, Packet Tracer sends the client traffic out of the WLC-2504 untagged, so it lands in native VLAN 10 and the laptops take 192.168.10.x addresses. With local switching the AP itself tags the clients into VLAN 20, which is why its port has to be a trunk. The APs are still registered on, and configured by, the controller.

### Step 8.10 - WLC-Cairo - WPA2-PSK security on the WLAN

On the same WLAN open the **Security** tab > **Layer 2** and set WPA2 with a preshared key.

```
Layer 2 Security:   WPA+WPA2
WPA2 Policy:        ticked
AES:                ticked
Auth Key Mgmt:      PSK ticked
PSK Format:         ASCII
PSK:                Company@12345
then click Apply
```

**You should see:** The WLAN list shows the security policy as [WPA2][Auth(PSK)].

**Screenshot:** take one here and keep it.

### Step 8.11 - WLC-Cairo - save the configuration

Click **Save Configuration** in the top right of the controller GUI and confirm OK. Without this the settings disappear on the next restart.

**You should see:** A confirmation message appears and the page reloads with the settings kept.

### Step 8.12 - WLC-Alex - bootstrap management address

Same as the Cairo controller, with the Alexandria numbers.

```
IP Address:       192.168.110.20
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.110.1
DNS Server:       192.168.10.10
```

**You should see:** From PC-A1: `ping 192.168.110.20` answers.

### Step 8.13 - WLC-Alex - first login, admin account and system name

On `PC-A1` open the browser to `https://192.168.110.20`, create the admin account, and set the system name.

```
Username: admin
Password: Admin@123
Confirm:  Admin@123
then Start
System Name: WLC-Alex
then Next
```

**You should see:** The wizard reaches the management interface page.

### Step 8.14 - WLC-Alex - management interface with VLAN ID 0

Same rule as Cairo: VLAN ID 0 because the port is untagged on native VLAN 10.

```
IP Address:            192.168.110.20
Subnet Mask:           255.255.255.0
Default Gateway:       192.168.110.1
Management VLAN ID:    0
then Next
```

**You should see:** The wizard moves on to the SSID page.

### Step 8.15 - WLC-Alex - SSID and WPA2 in the wizard

Same SSID and the same passphrase as Cairo, so a laptop that moves between branches reconnects without changes.

```
Network Name (SSID):  Company-WiFi
Security:             WPA2 Personal
Passphrase:           Company@12345
Confirm Passphrase:   Company@12345
then Next > Next > Apply > OK
```

**You should see:** The controller restarts.

### Step 8.16 - WLC-Alex - log back in

Fast Forward Time twice, reopen the browser, log in and click Advanced.

```
Username: admin
Password: Admin@123
```

**You should see:** The full controller menu appears.

### Step 8.17 - WLC-Alex - the employees dynamic interface

CONTROLLER > Interfaces > New, then fill the fields with the Alexandria VLAN 20 numbers.

```
Interface Name:        employees
VLAN Identifier:       20
then Apply
Port Number:           1
IP Address:            192.168.120.2
Netmask:               255.255.255.0
Gateway:               192.168.120.1
Primary DHCP Server:   192.168.10.10
then Apply, then OK
```

**You should see:** Interfaces lists management 192.168.110.20 and employees 192.168.120.2.

### Step 8.18 - WLC-Alex - bind the WLAN and set WPA2

Open WLANs > the Company-WiFi WLAN and set the interface to employees, then the Layer 2 security.

```
General tab:  Interface = employees, Status = Enabled
Advanced tab: FlexConnect Local Switching and FlexConnect Local Auth ticked
Security > Layer 2:
  Layer 2 Security: WPA+WPA2
  WPA2 Policy and AES: ticked
  PSK: ticked, ASCII, Company@12345
then Apply

On SW-A1 and again on SW-A2:
configure terminal
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**You should see:** The WLAN shows [WPA2][Auth(PSK)] and is bound to employees.

### Step 8.19 - WLC-Alex - save the configuration

Save Configuration in the top right, confirm OK.

**You should see:** Settings persist after a restart.

### Step 8.20 - Both controllers - the access points must register

The APs were powered in Phase 1 before any DHCP existed, so wake them up: click Fast Forward Time three times. Then hover over `AP-C1`, `AP-C2`, `AP-C3`, `AP-C4` and check the tooltip shows an address in 192.168.10.101-200 and a CAPWAP connection to 192.168.10.20.

**You should see:** In the WLC-Cairo GUI, WIRELESS > Access Points > All APs lists four APs in Registered state with addresses in 192.168.10.x.

> If an AP shows no address, unplug its power adapter in the Physical tab and plug it back in, then Fast Forward twice.

**Screenshot:** take one here and keep it.

### Step 8.21 - Both controllers - the Alexandria APs

Same check for `AP-A1` and `AP-A2`: tooltip address in 192.168.110.101-200, CAPWAP to 192.168.110.20.

**You should see:** WLC-Alex WIRELESS > Access Points shows two APs Registered.

### Step 8.22 - LAP-C1 - join Company-WiFi

On `LAP-C1`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-C1`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.20.101-200 with gateway 192.168.20.1.

**Screenshot:** take one here and keep it.

### Step 8.23 - LAP-C2 - join Company-WiFi

On `LAP-C2`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-C2`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.20.101-200 with gateway 192.168.20.1.

### Step 8.24 - LAP-C3 - join Company-WiFi

On `LAP-C3`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-C3`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.20.101-200 with gateway 192.168.20.1.

### Step 8.25 - LAP-C4 - join Company-WiFi

On `LAP-C4`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-C4`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.20.101-200 with gateway 192.168.20.1.

### Step 8.26 - LAP-A1 - join Company-WiFi

On `LAP-A1`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-A1`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.120.101-200 with gateway 192.168.120.1.

### Step 8.27 - LAP-A2 - join Company-WiFi

On `LAP-A2`: Desktop > **PC Wireless** > **Connect** tab > Refresh, select **Company-WiFi**, click Connect, and type the passphrase. It must associate with `AP-A2`, so keep the two next to each other in the Physical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**You should see:** PC Wireless shows Connected to Company-WiFi, and Desktop > IP Configuration shows an address in 192.168.120.101-200 with gateway 192.168.120.1.

### Step 8.28 - Both controllers - prove each laptop is on its own AP

Packet Tracer does not support the MONITOR > Clients page, so prove it in two places: the wireless link drawn on the logical canvas from each laptop to its AP, and WIRELESS > All APs on both controllers, with four APs on WLC-Cairo and two on WLC-Alex.

**You should see:** Cairo: LAP-C1 under AP-C1, LAP-C2 under AP-C2, LAP-C3 under AP-C3, LAP-C4 under AP-C4. Alexandria: LAP-A1 under AP-A1, LAP-A2 under AP-A2.

> If a laptop attached to the wrong AP, move it closer to its own AP in the **Physical** view, disconnect and reconnect in PC Wireless. The logical canvas has no effect on the signal.

**Screenshot:** take one here and keep it.

### Step 8.29 - Phase 8 save point

Save as `Company-Phase8.pkt`.

**You should see:** Saved.

## Phase 9 - IPv6 on VLAN 10, OSPFv3 and SLAAC

Goal: requirement 7, plus IPv6 reachability between the branches. Enable IPv6 routing, address both VLAN 10 subinterfaces and the three WAN links, run OSPFv3 between the routers, and let the VLAN 10 PCs build their own addresses by SLAAC.

### Step 9.1 - Cairo-R1 - turn the router into an IPv6 router

One command enables IPv6 routing and Router Advertisements on every interface that has an IPv6 address.

```
configure terminal
ipv6 unicast-routing
exit
```

**You should see:** No error, and `show ipv6 interface brief` still shows only unassigned interfaces at this point.

### Step 9.2 - Cairo-R1 - IPv6 on the ISP-facing link

Address the link towards the ISP. No routing protocol runs here, only the address.

```
configure terminal
interface g0/0
ipv6 address 2001:db8:250:3::1/64
exit
```

**You should see:** `show ipv6 interface g0/0` shows 2001:db8:250:3::1/64.

### Step 9.3 - Cairo-R1 - IPv6 on the link to Cairo-R2, with OSPFv3

Address the transit link and enable OSPFv3 on it.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:1::1/64
ipv6 ospf 1 area 0
exit
```

**You should see:** `show ipv6 interface brief` lists 2001:db8:250:1::1/64 on GigabitEthernet0/1.

### Step 9.4 - Cairo-R1 - the OSPFv3 process

Create the IPv6 OSPF process and give it the same router-id as the IPv4 process.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.1
exit
```

**You should see:** `show ipv6 protocols` lists OSPFv3 process 1 with Router ID 192.168.255.1.

### Step 9.5 - Cairo-R2 - enable IPv6 routing

Same first command on the branch router.

```
configure terminal
ipv6 unicast-routing
exit
```

**You should see:** No error.

### Step 9.6 - Cairo-R2 - IPv6 on the VLAN 10 subinterface, with OSPFv3

This is the interface the VLAN 10 PCs will take their SLAAC address from.

```
configure terminal
interface g0/0.10
ipv6 address 2001:db8:10::1/64
ipv6 ospf 1 area 0
exit
```

**You should see:** `show ipv6 interface g0/0.10` shows 2001:db8:10::1/64 and the interface is up.

**Screenshot:** take one here and keep it.

### Step 9.7 - Cairo-R2 - IPv6 on the link to Cairo-R1

The other end of the first transit link.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:1::2/64
ipv6 ospf 1 area 0
exit
```

**You should see:** 2001:db8:250:1::2/64 on GigabitEthernet0/1.

### Step 9.8 - Cairo-R2 - IPv6 on the Cairo-Alex WAN

The link towards Alexandria gets its own /64.

```
configure terminal
interface g0/2
ipv6 address 2001:db8:250:2::1/64
ipv6 ospf 1 area 0
exit
```

**You should see:** 2001:db8:250:2::1/64 on GigabitEthernet0/2.

### Step 9.9 - Cairo-R2 - OSPFv3 process and the passive VLAN 10 subinterface

Router-id, then make the VLAN 10 subinterface passive so no hellos go to the PCs.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.2
passive-interface g0/0.10
exit
```

**You should see:** `show ipv6 ospf neighbor` is still empty at this point; it fills in once Alex-R1 is configured.

> If Packet Tracer rejects the passive-interface line inside ipv6 router ospf, skip it and carry on: there is no OSPFv3 neighbour on VLAN 10 anyway, so nothing changes on the wire.

### Step 9.10 - Alex-R1 - enable IPv6 routing

Same command on the Alexandria router.

```
configure terminal
ipv6 unicast-routing
exit
```

**You should see:** No error.

### Step 9.11 - Alex-R1 - IPv6 on the VLAN 10 subinterface, with OSPFv3

The Alexandria SLAAC prefix for VLAN 10.

```
configure terminal
interface g0/0.10
ipv6 address 2001:db8:110::1/64
ipv6 ospf 1 area 0
exit
```

**You should see:** 2001:db8:110::1/64 on GigabitEthernet0/0.10.

### Step 9.12 - Alex-R1 - IPv6 on the Cairo-Alex WAN

The Alexandria end of the WAN /64.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:2::2/64
ipv6 ospf 1 area 0
exit
```

**You should see:** 2001:db8:250:2::2/64 on GigabitEthernet0/1, and `show ipv6 ospf neighbor` now shows Cairo-R2.

### Step 9.13 - Alex-R1 - OSPFv3 process

Router-id and the passive VLAN 10 subinterface.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.3
passive-interface g0/0.10
exit
```

**You should see:** `show ipv6 route ospf` on Alex-R1 lists the Cairo VLAN 10 prefix 2001:db8:10::/64.

**Screenshot:** take one here and keep it.

### Step 9.14 - ISP - IPv6 address only, no routing

The simulated Internet gets an address on the link for completeness, and nothing else.

```
configure terminal
interface g0/0
ipv6 address 2001:db8:250:3::2/64
exit
```

**You should see:** 2001:db8:250:3::2/64 on the ISP interface, and the ISP has no OSPFv3 process.

### Step 9.15 - Cairo VLAN 10 PCs - switch IPv6 to automatic (SLAAC)

On `PC-C1`, `PC-C2`, `PC-C3`: Desktop > IP Configuration > IPv6 section, choose **Automatic** (not DHCP, not Static), then check the address it builds.

**You should see:** Each PC shows an IPv6 address inside 2001:db8:10::/64 built from its own MAC.

> The address comes from the router's next Router Advertisement, which can be up to ten simulated minutes away. Click Fast Forward Time several times before deciding it failed. The wireless laptops may also show an address from this prefix: the AP passes the native VLAN 10 advertisement on to its clients. VLAN 20 itself carries no IPv6 configuration.

**Screenshot:** take one here and keep it.

### Step 9.16 - Alexandria VLAN 10 PCs - switch IPv6 to automatic

Same on `PC-A1` and `PC-A2`, which should land inside 2001:db8:110::/64.

**You should see:** Both Alexandria management PCs show an address inside 2001:db8:110::/64.

### Step 9.17 - Phase 9 verification gate - three IPv6 pings

On `PC-C1` run `ping 2001:db8:10::1` (the gateway). Then read another Cairo VLAN 10 PC's address from its own `ipconfig` and ping it. Then read an Alexandria VLAN 10 PC's address from its `ipconfig` and ping it across the WAN.

**You should see:** All three pings answer. Never assume an address like ::2 - SLAAC builds the host part from the MAC, so read it from ipconfig.

**Screenshot:** take one here and keep it.

### Step 9.18 - Phase 9 save point

Save as `Company-Phase9.pkt`.

**You should see:** Saved.

## Phase 10 - Port security on one PC port and shutting every unused port

Goal: requirement 10. Secure SW-C2 Fa0/8 with sticky learning and shutdown-on-violation, then administratively shut every port on all four routers and all five switches that has no cable in it.

### Step 10.1 - SW-C2 - port security on Fa0/8, the port of PC-C6

Lock the port to the first MAC address it learns and make a second device kill the port.

```
configure terminal
interface fa0/8
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit
```

**You should see:** `show port-security interface fa0/8` shows Port Status Secure-up, Maximum 1, Violation Shutdown, and one sticky address after PC-C6 sends traffic.

**Screenshot:** take one here and keep it.

### Step 10.2 - SW-C2 - prove the sticky address was learned

Run the three verification commands and confirm the learned MAC belongs to PC-C6.

```
show port-security interface fa0/8
show port-security address
show mac address-table interface fa0/8
```

**You should see:** One secure MAC on Fa0/8, marked sticky, matching PC-C6's interface address.

**Screenshot:** take one here and keep it.

### Step 10.3 - SW-C1 - shut the unused ports

Every port that has no cable goes down. Nothing else changes.

```
configure terminal
interface range fa0/5-9, fa0/12-20, fa0/23-24, g0/2
shutdown
exit
```

**You should see:** `show interfaces status` shows those ports as disabled; the cabled ports are still connected.

### Step 10.4 - SW-C2 - shut the unused ports

Same on the Cairo employee switch.

```
configure terminal
interface range fa0/3-5, fa0/9-24, g0/1-2
shutdown
exit
```

**You should see:** Those ports disabled, the EtherChannel and the three PC ports still up.

### Step 10.5 - SW-C3 - shut the unused ports

Cairo management switch.

```
configure terminal
interface range fa0/3-5, fa0/9-20, fa0/23-24, g0/1-2
shutdown
exit
```

**You should see:** Those ports disabled.

### Step 10.6 - SW-A1 - shut the unused ports

Alexandria distribution switch.

```
configure terminal
interface range fa0/3-5, fa0/8-10, fa0/12-20, fa0/22-24, g0/2
shutdown
exit
```

**You should see:** Those ports disabled, Fa0/11 (the controller) and Fa0/21 (the AP) still up.

### Step 10.7 - SW-A2 - shut the unused ports

Alexandria access switch.

```
configure terminal
interface range fa0/3-5, fa0/8-20, fa0/22-24, g0/1-2
shutdown
exit
```

**You should see:** Those ports disabled.

### Step 10.8 - Cairo-R1 - shut the unused router port

G0/2 on the edge router carries nothing.

```
configure terminal
interface range g0/2
shutdown
exit
```

**You should see:** `show ip interface brief` shows GigabitEthernet0/2 administratively down.

### Step 10.9 - Alex-R1 - shut the unused router port

Same on the Alexandria router.

```
configure terminal
interface range g0/2
shutdown
exit
```

**You should see:** GigabitEthernet0/2 administratively down.

### Step 10.10 - ISP - shut its two unused ports

The simulated Internet router keeps only G0/0.

```
configure terminal
interface range g0/1-2
shutdown
exit
```

**You should see:** Only GigabitEthernet0/0 is up on the ISP.

### Step 10.11 - Phase 10 verification gate

On the five switches run `show interfaces status` and `show ip interface brief`; on the four routers run `show ip interface brief`. Then re-run one ping from Phase 7 to prove nothing needed was shut.

**You should see:** Only the cabled ports are up; everything else is disabled or administratively down; the ping still answers; port security still shows Secure-up on Fa0/8.

**Screenshot:** take one here and keep it.

### Step 10.12 - Phase 10 save point

Save as `Company-Phase10.pkt`.

**You should see:** Saved.

## Phase 11 - The final acceptance test

Goal: prove all ten requirements in one pass, in the order the instructor will ask for them. Every step here is a screenshot you keep.

### Step 11.1 - Requirement 2 - VLAN 10 and VLAN 20 talk to each other in Cairo

From `PC-C1` (VLAN 10) ping a PC in VLAN 20 in the same branch. Use the address that PC actually has in its own ipconfig.

```
On PC-C1: Desktop > Command Prompt
ping <the VLAN 20 PC address from its ipconfig>
```

**You should see:** Replies received. This proves the dot1q subinterfaces and the trunk are correct.

**Screenshot:** take one here and keep it.

### Step 11.2 - Branch to branch - Cairo to Alexandria

From a Cairo PC ping an Alexandria PC. Read the Alexandria address from that PC's own ipconfig first.

```
On a Cairo PC: ping <the Alexandria PC address>
```

**You should see:** Replies received across the Cairo-Alex WAN link.

**Screenshot:** take one here and keep it.

### Step 11.3 - Branch to branch - Alexandria to Cairo, the other direction

Now from an Alexandria PC ping a Cairo PC, and add a traceroute to show the path.

```
On an Alexandria PC:
ping <the Cairo PC address>
tracert <the Cairo PC address>
```

**You should see:** Replies, and the traceroute shows Alex-R1 then Cairo-R2 then the Cairo host.

**Screenshot:** take one here and keep it.

### Step 11.4 - Requirement 9 - the Internet path and NAT

From a Cairo PC ping 8.8.8.8, then immediately on Cairo-R1 run the translation table command.

```
On a PC:        ping 8.8.8.8
On Cairo-R1:    show ip nat translations
```

**You should see:** The ping answers and the table shows an inside local address translated to 192.168.250.9.

**Screenshot:** take one here and keep it.

### Step 11.5 - Requirement 5 - the website by name, from both branches

Open the browser on a Cairo PC and on an Alexandria PC and go to the name, not the address. Then ping the name.

```
Browser:  http://www.company.com
Then:     ping www.company.com
```

**You should see:** The Company page loads in both branches and the ping resolves to 192.168.10.10.

**Screenshot:** take one here and keep it.

### Step 11.6 - Requirement 6 - a wireless laptop reaches the server

From `LAP-C1` and from `LAP-A1`, open Command Prompt and ping the server and the website name.

```
ping 192.168.10.10
ping www.company.com
```

**You should see:** Both laptops answer, with an address from their branch's VLAN 20 pool.

**Screenshot:** take one here and keep it.

### Step 11.7 - Requirement 8 - the three routers are fully adjacent

On each of the three routers run the neighbour and routing checks.

```
show ip ospf neighbor
show ip protocols
show ip route ospf
```

**You should see:** Cairo-R2 has two neighbours FULL, Cairo-R1 and Alex-R1 one each; Router ID 192.168.255.x on each; O routes for the far prefixes.

**Screenshot:** take one here and keep it.

### Step 11.8 - Requirement 3 - EtherChannels up and PortFast on PC ports only

On SW-C1, SW-A1 and one access switch, check the channel summary, then check PortFast on a PC port and on the server port.

```
show etherchannel summary
show spanning-tree interface fa0/6 detail
show spanning-tree interface fa0/10 detail
```

**You should see:** Po1, Po2, Po3 all SU with two bundled members each; PortFast enabled on the PC port and absent on the server port.

**Screenshot:** take one here and keep it.

### Step 11.9 - Requirement 10 - port security and the shut ports

Check the secured port and the port states.

```
On SW-C2:  show port-security interface fa0/8
On a switch: show interfaces status
On a router: show ip interface brief
```

**You should see:** Fa0/8 Secure-up with one sticky MAC; unused ports disabled on the switches and administratively down on the routers.

**Screenshot:** take one here and keep it.

### Step 11.10 - Requirement 7 - IPv6 across the branches

Read an Alexandria VLAN 10 PC's IPv6 address from its ipconfig and ping it from a Cairo VLAN 10 PC.

```
ping <the Alexandria VLAN 10 PC IPv6 address>
```

**You should see:** Replies over OSPFv3 across the WAN.

**Screenshot:** take one here and keep it.

### Step 11.11 - Requirement 1 - SSH works and Telnet does not

From a Cairo PC try SSH to a switch and then to a router, and try Telnet to the same two.

```
ssh -l admin 192.168.10.11     (password Admin@123)
ssh -l admin 192.168.255.2
telnet 192.168.10.11
telnet 192.168.255.2
```

**You should see:** Both SSH logins succeed; both Telnet attempts are refused.

**Screenshot:** take one here and keep it.

### Step 11.12 - The final clean save

Save the finished file as `Company-CCNA-Final.pkt`. This is the file you present; the fault drill in Phase 12 works on a copy of it.

**You should see:** All twelve checks above pass on this saved file.

## Phase 12 - Optional fault drill on a copy

Goal: the extra layer beyond the ten requirements. Inject three faults on a copy of the finished network, prove each one with a command, fix it, and prove the recovery. Do this only after Phase 11 passes.

### Step 12.1 - Make a working copy before touching anything

Save the final file a second time as `Company-FaultDrill.pkt` and work only inside the copy. The clean `Company-CCNA-Final.pkt` stays untouched.

**You should see:** Two files exist: the clean final and the drill copy.

### Step 12.2 - Fault 1 - inject: shut both members of Po1

On `SW-C2` shut Fa0/1 and Fa0/2, the two members of the channel towards SW-C1.

```
configure terminal
interface range fa0/1-2
shutdown
exit
```

**You should see:** The three employee PCs on SW-C2 lose the network; the PCs on SW-C3 are unaffected.

**Screenshot:** take one here and keep it.

### Step 12.3 - Fault 1 - prove it with commands

Two commands separate a shut member from a protocol mismatch: the channel summary and the interface state.

```
On SW-C2:  show etherchannel summary
On SW-C2:  show interfaces fa0/1
On SW-C2:  show interfaces fa0/2
```

**You should see:** Po1 shows SD (down) and both members show the flag D; the interfaces report administratively down. The legend: P bundled, I stand-alone, D down, s suspended.

**Screenshot:** take one here and keep it.

### Step 12.4 - Fault 1 - fix and prove the recovery

Bring the two ports back and confirm the channel and the users return.

```
On SW-C2:
configure terminal
interface range fa0/1-2
no shutdown
exit
then: show etherchannel summary
then from PC-C4: ping 192.168.20.1
```

**You should see:** Po1 is SU again with two bundled members, and the ping to the VLAN 20 gateway answers.

**Screenshot:** take one here and keep it.

### Step 12.5 - Fault 2 - inject: remove one OSPF network statement

On `Alex-R1` delete the statement that advertises the Alexandria management VLAN.

```
configure terminal
router ospf 1
no network 192.168.110.0 0.0.0.255 area 0
exit
```

**You should see:** Cairo loses the route to 192.168.110.0/24 while the Alexandria employee VLAN keeps working.

**Screenshot:** take one here and keep it.

### Step 12.6 - Fault 2 - prove it

Check the route on the far side and the link-state database entry for that router.

```
On Cairo-R2: show ip route 192.168.110.0
On Cairo-R2: show ip ospf database router 192.168.255.3
```

**You should see:** No O route for 192.168.110.0/24, and the database entry for Alex-R1 no longer lists that link.

**Screenshot:** take one here and keep it.

### Step 12.7 - Fault 2 - fix and prove the recovery

Put the statement back and confirm the route and the reachability.

```
On Alex-R1:
configure terminal
router ospf 1
network 192.168.110.0 0.0.0.255 area 0
exit
then on Cairo-R2: show ip route ospf
then from a Cairo PC: ping 192.168.110.20
```

**You should see:** The O route returns and the ping to the Alexandria controller answers.

**Screenshot:** take one here and keep it.

### Step 12.8 - Fault 3 - inject: remove the DHCP relay on one subinterface

On `Alex-R1` remove the helper from the employee VLAN subinterface.

```
configure terminal
interface g0/0.20
no ip helper-address 192.168.10.10
exit
```

**You should see:** The two Alexandria employee PCs fall to 169.254.x.x on their next lease. The management PCs and the laptops are not affected.

**Screenshot:** take one here and keep it.

### Step 12.9 - Fault 3 - prove it

Three places tell the same story: the router config, the PC address, and the server lease table.

```
On Alex-R1:  show running-config interface g0/0.20
On PC-A3:     ipconfig
On Server:    Services > DHCP > Address Table
```

**You should see:** No helper line, an APIPA address on the PC, and no lease in the 192.168.120.x range.

> The Alexandria laptops lose DHCP too: with FlexConnect local switching their request reaches the router in VLAN 20 like a wired PC's, so it needs the same helper. A laptop that already holds a lease keeps it until it renews.

**Screenshot:** take one here and keep it.

### Step 12.10 - Fault 3 - fix and prove the recovery

Restore the helper and renew the address on the PC.

```
On Alex-R1:
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
then on PC-A3: ipconfig /renew
then on PC-A3: ping www.company.com
```

**You should see:** The PC takes an address in 192.168.120.101-200, the lease appears on the server, and the website name answers.

**Screenshot:** take one here and keep it.

### Step 12.11 - Save the drill file

Save as `Company-FaultDrill-Done.pkt`. You now have the clean final file and the drill file with three documented faults and their recoveries.

**You should see:** Three faults, each with a screenshot of the broken state, the proving command, the fix and the working state.

## Appendix A - full configuration of each device (copy-paste blocks)

Each block is the complete end state of that device, in the order it is built across the phases. Paste a block into a device that is still at its default configuration; if the device already has part of it, paste only what is missing.

### Cairo-R1 (router, edge)

```
enable
configure terminal
hostname Cairo-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
ip address 192.168.250.9 255.255.255.252
ip nat outside
ipv6 address 2001:db8:250:3::1/64
no shutdown
exit
interface g0/1
ip address 192.168.250.1 255.255.255.252
ip nat inside
ipv6 address 2001:db8:250:1::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.1 255.255.255.255
exit
interface g0/2
shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.168.250.10
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
router ospf 1
router-id 192.168.255.1
network 192.168.250.0 0.0.0.3 area 0
network 192.168.255.1 0.0.0.0 area 0
passive-interface loopback 0
default-information originate
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.1
exit
end
```

### Cairo-R2 (router, branch)

```
enable
configure terminal
hostname Cairo-R2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
no ip address
no shutdown
exit
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.10.1 255.255.255.0
ipv6 address 2001:db8:10::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.20.1 255.255.255.0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/1
ip address 192.168.250.2 255.255.255.252
ipv6 address 2001:db8:250:1::2/64
ipv6 ospf 1 area 0
no shutdown
exit
interface g0/2
ip address 192.168.250.5 255.255.255.252
ipv6 address 2001:db8:250:2::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.2 255.255.255.255
exit
router ospf 1
router-id 192.168.255.2
network 192.168.250.0 0.0.0.3 area 0
network 192.168.250.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.255.2 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.2
passive-interface g0/0.10
exit
end
```

### Alex-R1 (router, second branch)

```
enable
configure terminal
hostname Alex-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
no ip address
no shutdown
exit
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.110.1 255.255.255.0
ipv6 address 2001:db8:110::1/64
ipv6 ospf 1 area 0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.120.1 255.255.255.0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/1
ip address 192.168.250.6 255.255.255.252
ipv6 address 2001:db8:250:2::2/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.3 255.255.255.255
exit
interface g0/2
shutdown
exit
router ospf 1
router-id 192.168.255.3
network 192.168.250.4 0.0.0.3 area 0
network 192.168.110.0 0.0.0.255 area 0
network 192.168.120.0 0.0.0.255 area 0
network 192.168.255.3 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.3
passive-interface g0/0.10
exit
end
```

### ISP (router, simulated Internet)

```
enable
configure terminal
hostname ISP
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
ip address 192.168.250.10 255.255.255.252
ipv6 address 2001:db8:250:3::2/64
no shutdown
exit
interface loopback 0
ip address 8.8.8.8 255.255.255.255
exit
interface range g0/1-2
shutdown
exit
end
```

### SW-C1 (switch, Cairo distribution)

```
enable
configure terminal
hostname SW-C1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
interface range fa0/3-4
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface fa0/10
switchport mode access
switchport access vlan 10
exit
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.10.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/5-9, fa0/12-20, fa0/23-24, g0/2
shutdown
exit
end
```

### SW-C2 (switch, Cairo access)

```
enable
configure terminal
hostname SW-C2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
interface range fa0/6-8
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
interface fa0/8
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit
interface vlan 10
ip address 192.168.10.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/3-5, fa0/9-24, g0/1-2
shutdown
exit
end
```

### SW-C3 (switch, Cairo access)

```
enable
configure terminal
hostname SW-C3
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
interface range fa0/6-8
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.10.13 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/3-5, fa0/9-20, fa0/23-24, g0/1-2
shutdown
exit
end
```

### SW-A1 (switch, Alexandria distribution)

```
enable
configure terminal
hostname SW-A1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface range fa0/6-7
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.110.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
interface range fa0/3-5, fa0/8-10, fa0/12-20, fa0/22-24, g0/2
shutdown
exit
end
```

### SW-A2 (switch, Alexandria access)

```
enable
configure terminal
hostname SW-A2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
interface range fa0/6-7
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.110.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
interface range fa0/3-5, fa0/8-20, fa0/22-24, g0/1-2
shutdown
exit
end
```

## Appendix B - the ten-requirement checklist

| Requirement | Steps that build it | Proof it works |
|---|---|---|
| 1 Basic settings | 2.1 to 2.9, then 5.12 and 11.11 | SSH login works on a switch and a router, Telnet refused, key present on all nine devices |
| 2 VLANs and inter-VLAN routing | 3.1 to 3.29, 4.1 to 4.8, 11.1 | VLAN 10 and 20 populated, four subinterfaces up, cross-VLAN ping answers |
| 3 EtherChannel and PortFast | 3.2, 3.3, 3.8, 3.12, 3.18, 3.24, 11.8 | Po1, Po2, Po3 SU with two members, PortFast only on PC ports |
| 4 DHCP | 7.1 to 7.15, 11.6 | Every wired PC and laptop holds an address from its own pool; PC-C1 (VLAN 10) and PC-A3 (VLAN 20) answer a ping from a wired PC in step 7.15, and the server lease table lists both |
| 5 DNS and HTTP | 7.7 to 7.9, 11.5 | The page opens by name from both branches |
| 6 Wireless | 8.1 to 8.28, 11.6 | 4 APs registered in Cairo, 2 in Alexandria, each laptop on its own AP |
| 7 IPv6 on VLAN 10 | 9.1 to 9.17, 11.10 | SLAAC address on the VLAN 10 PCs, gateway and cross-branch pings answer |
| 8 OSPF | 6.6 to 6.9, 11.7 | Two neighbours FULL on Cairo-R2, one on each edge, Router ID 192.168.255.x |
| 9 Default route and Internet | 6.1 to 6.5, 6.7, 11.4 | O*E2 default on both inner routers, ping 8.8.8.8 answers, NAT table shows the translation |
| 10 Port security and shut ports | 10.1 to 10.11, 11.9 | Fa0/8 Secure-up with one sticky MAC, all unused ports down |

## Appendix C - troubleshooting

| Symptom | Likely cause | Command that confirms it | Fix |
|---|---|---|---|
| A PC shows 169.254.x.x | No DHCP reply reaches its VLAN | `show run interface g0/0.20` on the branch router | Add the missing `ip helper-address 192.168.10.10`, then `ipconfig /renew` |
| An AP never registers on the controller | Native VLAN on the AP port is not 10, or the controller is not reachable in VLAN 10 | AP tooltip, then `show interfaces trunk` on its switch | Set native VLAN 10 on the AP trunk; reboot the AP by unplugging and replugging its power adapter |
| A laptop is on the wrong AP | It is closer to another AP in the Physical view | The wireless link on the logical canvas | Move the laptop next to its own AP in the Physical view, disconnect and reconnect in PC Wireless |
| A laptop takes a 192.168.10.x address instead of VLAN 20 | The WLAN uses central switching, which leaves the WLC-2504 untagged in Packet Tracer | `ipconfig` on the laptop, then the WLAN Advanced tab | Tick FlexConnect Local Switching and Local Auth, and make the AP port a trunk with native VLAN 10 (steps 8.9 and 8.18) |
| A VLAN 10 PC has no IPv6 address | The Router Advertisement has not arrived yet | `ipv6config` on the PC | Fast Forward several times; if it stays empty, enter `no ipv6 unicast-routing` then `ipv6 unicast-routing` on the branch router and re-enter its OSPFv3 lines |
| An EtherChannel member is not bundled | Mismatched mode or a shut port on one side | `show etherchannel summary` | Match LACP active on both sides, `no shutdown` on the member, then Fast Forward |
| A VLAN does not reach the router | Port in the wrong VLAN, or the trunk does not allow it | `show vlan brief`, `show interfaces trunk` | Fix the access VLAN or add the VLAN to the trunk allowed list |
| An OSPF neighbour is missing | Missing network statement or an address mismatch | `show ip ospf neighbor`, `show ip ospf interface brief` | Re-add the network statement; check both ends are in area 0 |
| The website fails by name but works by address | DNS record missing or the PC has the wrong DNS server | `ping www.company.com`, `ipconfig /all` | Re-add the A record; confirm the DHCP pool DNS is 192.168.10.10 |
| A port is err-disabled | Port security violation | `show interfaces status`, `show port-security interface fa0/8` | Remove the unknown device, `shutdown` then `no shutdown` on the port |
