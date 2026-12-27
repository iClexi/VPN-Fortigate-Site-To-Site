<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">FortiGate Site-to-Site VPN</h1>

![FortiGate](https://img.shields.io/badge/FortiGate-VM64-red)
![VPN](https://img.shields.io/badge/VPN-Site--to--Site-blue)
![IPsec](https://img.shields.io/badge/IPsec-IKEv2-orange)
![Status](https://img.shields.io/badge/Status-Operational-brightgreen)
![GNS3](https://img.shields.io/badge/GNS3-Lab-green)

**Michael Robles** · [Video](https://youtu.be/_G2pM1x7R9A) · [Technical report (PDF)](docs/technical-report.en.pdf) · [ISP configuration](scripts/Configuracion_ISP.txt)

## Overview

This **FortiGate site-to-site VPN** connects two separate LANs through an IPsec tunnel in GNS3. The ISP router carries WAN traffic between the two firewalls.

Both tests ran directly between the end hosts.

- PC-A `192.168.45.10/24` to PC-B `192.168.84.10/24`.
- PC-B `192.168.84.10/24` to PC-A `192.168.45.10/24`.

## Topology

```text
PC-A --- FortiGate A --- ISP --- FortiGate B --- PC-B
```

![GNS3 topology with two sites and one ISP](imagenes/01_topologia_general.png)

Each LAN has a FortiGate as its gateway. The ISP connects the WAN interfaces. IPsec carries traffic between the private networks without requiring routes to either LAN on the ISP.

## IP addressing

| Device | Interface | Role | IP |
|---|---|---|---|
| FortiGate A | port1 | WAN-ISP | `20.25.8.46/30` |
| FortiGate A | port3 | LAN A | `192.168.45.1/24` |
| FortiGate A | port2 | GUI | `192.168.68.250/22` |
| ISP | Gi0/0 | To FortiGate A | `20.25.8.45/30` |
| ISP | Gi0/1 | To FortiGate B | `20.25.8.49/30` |
| FortiGate B | port1 | WAN-ISP | `20.25.8.50/30` |
| FortiGate B | port3 | LAN B | `192.168.84.1/24` |
| FortiGate B | port2 | GUI | `192.168.68.251/22` |
| PC-A | e0 | Host LAN A | `192.168.45.10/24` |
| PC-B | e0 | Host LAN B | `192.168.84.10/24` |

> Both switches operate at Layer 2. This topology uses no VLANs.

## ISP router configuration

Connect `GigabitEthernet0/0` to FortiGate A and `GigabitEthernet0/1` to FortiGate B. Both links use a /30 mask. The interface descriptions below match the recording.

![ISP interface addresses and save command](imagenes/isp-router-interfaces.png)

```cisco
enable
configure terminal
hostname ISP
no ip domain-lookup

interface GigabitEthernet0/0
 description Hacia FortiGate A port1
 ip address 20.25.8.45 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/1
 description Hacia FortiGate B port1
 ip address 20.25.8.49 255.255.255.252
 no shutdown
 exit

end
write memory
```

## VPN parameters

| Parameter | Value |
|---|---|
| Type | Site-to-site IPsec |
| Setup | Custom tunnel in the GUI |
| IKE | Version 2 |
| PSK | `<pre-shared-key>` |
| Phase 1 | `DES-SHA256` |
| DH group | `14` |
| Phase 2 | `DES-SHA256` |
| PFS | Disabled |
| NAT traversal | Enabled |
| DPD | On demand |
| Policy NAT | Disabled |

## FortiGate A configuration

### Interfaces

![FortiGate A interfaces](imagenes/02_forti_a_interfaces.png)

FortiGate A uses `port1` for the WAN link to the ISP and `port3` for the `192.168.45.0/24` LAN.

![FortiGate A WAN address on port1](imagenes/03_forti_a_wan_port1.png)

`WAN-ISP (port1)` has the address `20.25.8.46/30`. Its ISP neighbor is `20.25.8.45`.

![FortiGate A LAN gateway on port3](imagenes/04_forti_a_lan_port3.png)

`TRANSIT-SW1 (port3)` is the gateway for LAN A at `192.168.45.1/24`.

### Static routes

![FortiGate A default route and route to LAN B](imagenes/05_forti_a_rutas_estaticas.png)

The default route points to the ISP. The more specific route to LAN B uses the VPN tunnel.

- `0.0.0.0/0` via `20.25.8.45` on `WAN-ISP (port1)`.
- `192.168.84.0/24` through `VPN A B`.

### VPN A B tunnel

![VPN A B tunnel status](imagenes/06_forti_a_vpn_up.png)

`VPN A B` shows **UP** after both phases of negotiation complete.

![FortiGate B as the remote peer on A](imagenes/07_forti_a_vpn_network.png)

The remote peer is `20.25.8.50`, the WAN address of FortiGate B.

![FortiGate A Phase 1 settings](imagenes/08_forti_a_vpn_phase1.png)

Phase 1 uses a pre-shared key, IKEv2 and the `DES-SHA256` proposal.

![Local and remote selectors on FortiGate A](imagenes/09_forti_a_phase2_selector.png)

The Phase 2 selector on FortiGate A covers the following networks.

- Local network `192.168.45.0/24`.
- Remote network `192.168.84.0/24`.

![FortiGate A advanced Phase 2 settings](imagenes/10_forti_a_phase2_avanzado.png)

Phase 2 uses `DES-SHA256` with all ports and protocols selected. Auto-negotiate is enabled and PFS is disabled.

### FortiGate A firewall policies

![Inbound and outbound firewall policies on A](imagenes/11_forti_a_politicas_firewall.png)

The two policies allow initiation from either side of the tunnel.

| Direction | Source | Destination | Service | NAT |
|---|---|---|---|---|
| LAN A -> VPN A B | LAN A | LAN B | ALL | Disabled |
| VPN A B -> LAN A | LAN B | LAN A | ALL | Disabled |

## FortiGate B configuration

The management session expired when switching to the second firewall. After signing in again, open **Network → Interfaces** on FortiGate B.

![Expired FortiGate B administration session](imagenes/fortigate-b-session-expired.png)

### Interfaces

![FortiGate B interfaces](imagenes/12_forti_b_interfaces.png)

FortiGate B uses `port1` for the WAN and `port3` for the `192.168.84.0/24` LAN.

### VPN B - A tunnel

![VPN B - A tunnel status](imagenes/13_forti_b_vpn_up.png)

`VPN B - A` also shows **UP**.

![FortiGate A as the remote peer on B](imagenes/14_forti_b_vpn_network.png)

The remote peer is `20.25.8.46`, the WAN address of FortiGate A.

![FortiGate B Phase 1 settings](imagenes/15_forti_b_vpn_phase1.png)

The Phase 1 settings match FortiGate A. Both peers use IKEv2, a pre-shared key and `DES-SHA256`.

![FortiGate B Phase 2 selector list](imagenes/16_forti_b_phase2_lista.png)

FortiGate B reverses the local and remote networks in its Phase 2 selector.

- Local network `192.168.84.0/24`.
- Remote network `192.168.45.0/24`.

![Reversed network selectors on B](imagenes/17_forti_b_phase2_selector.png)

![FortiGate B advanced Phase 2 settings](imagenes/18_forti_b_phase2_avanzado.png)

### FortiGate B firewall policies

![Outbound policy from LAN B to the tunnel](imagenes/19_forti_b_policy_lan_b_to_vpn.png)

This outbound policy allows hosts on LAN B to reach LAN A through the tunnel.

![LAN B source address object](imagenes/20_forti_b_policy_lan_b_source.png)

The `LAN B` address object represents `192.168.84.0/24` on `TRANSIT-SW2 (port3)`.

![The LAN A address object on FortiGate B](imagenes/fortigate-b-lan-a-address.png)

In the Destination column, the LAN A object shows the remote network `192.168.45.0/24`. Its interface is set to `any`.

![Inbound policy from the VPN to LAN B](imagenes/22_forti_b_policy_vpn_to_lan_b.png)

The tunnel was **UP**, but PC-A could not ping PC-B. The `VPN_TO_LAN_B` policy allowed traffic from `VPN B - A` to `TRANSIT-SW2 (port3)`.

![Inbound policy on the second firewall](imagenes/fortigate-b-inbound-traffic.png)

The active inbound rule shows `ACCEPT`, NAT disabled and 1.12 kB of traffic. The counter confirms that the rule matched packets.

## Connectivity tests

### PC-A to PC-B

![Address and ping replies on PC-A](imagenes/23_pc_a_show_ip_ping_lan_b.png)

PC-A has the address `192.168.45.10/24`. All five requests from `ping 192.168.84.10` received replies.

![Route from PC-A to PC-B](imagenes/24_pc_a_trace_lan_b.png)

`trace 192.168.84.10` leaves through `192.168.45.1` and reaches PC-B. The second hop does not respond to the trace. The final ICMP type 3, code 3 reply comes from the destination itself.

### PC-B to PC-A

![VPCS rejects SHOW IP and accepts show ip on PC-B](imagenes/pc-b-show-ip.png)

On PC-B, VPCS returned `Bad command` for `SHOW IP`. Lowercase `show ip` displayed `192.168.84.10/24` and the gateway `192.168.84.1`.

![Ping replies on PC-B](imagenes/25_pc_b_ping_lan_a.png)

All five requests from `ping 192.168.45.10` received replies from PC-A.

![Route from PC-B to PC-A](imagenes/26_pc_b_trace_lan_a.png)

`trace 192.168.45.10` confirms the return path through the LAN B gateway at `192.168.84.1`.

## Result

The site-to-site VPN carried traffic in both directions. Both tunnels showed **UP**, the Phase 2 selectors matched, and the firewall policies allowed traffic between the two LANs with NAT disabled.

The two clients produced the following results.

```text
PC-A 192.168.45.10 -> PC-B 192.168.84.10: ping OK
PC-A 192.168.45.10 -> PC-B 192.168.84.10: trace OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: ping OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: trace OK
```

---

Michael Robles · [MIT License](LICENSE)
