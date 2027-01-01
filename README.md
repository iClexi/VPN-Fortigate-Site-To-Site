<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">FortiGate site-to-site VPN</h1>

[Video](https://youtu.be/_G2pM1x7R9A) · [Technical report (PDF)](docs/technical-report.en.pdf) · [ISP configuration](scripts/Configuracion_ISP.txt)

> The screenshots come from the original lab. Identifying details have been masked in this edition.

## Contents

1. [Overview](#overview)
2. [Lab objective](#lab-objective)
3. [Topology](#topology)
4. [Repository structure](#repository-structure)
5. [IP addressing](#ip-addressing)
6. [ISP router configuration](#isp-router-configuration)
7. [VPN parameters](#vpn-parameters)
8. [FortiGate A configuration](#fortigate-a-configuration)
9. [FortiGate B configuration](#fortigate-b-configuration)
10. [Connectivity tests](#connectivity-tests)
11. [Result](#result)

## Overview

This **FortiGate site-to-site VPN** connects two separate LANs through an IPsec tunnel in GNS3. The ISP router carries WAN traffic between the two firewalls.

Both tests ran directly between the end hosts.

- PC-A `192.168.45.10/24` to PC-B `192.168.84.10/24`.
- PC-B `192.168.84.10/24` to PC-A `192.168.45.10/24`.

## Lab objective

The topology contains two LANs, an ISP router and two FortiGate firewalls. The ISP connects the WAN interfaces. An IPsec tunnel carries traffic between the private networks without requiring the ISP to know their internal routes.

1. Connect the two WAN interfaces through the ISP router.
2. Configure the tunnel between the FortiGate devices and routes to the opposite LAN.
3. Check the outbound policy at one site and the inbound policy at the other.
4. Initiate `ping` and `trace` at each PC to verify both directions.

## Topology

```text
PC-A --- FortiGate A --- ISP --- FortiGate B --- PC-B
```

![GNS3 topology with two sites and one ISP](imagenes/01_topologia_general.png)

In GNS3 each PC connects directly to its FortiGate. Each firewall uses `e0` toward the ISP and `e2` toward its LAN. The management interface labels these ports `port1` and `port3`, respectively. The ISP only needs the transit networks.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`scripts/`](scripts/) | Settings for both ISP transit interfaces. Each FortiGate screen is explained in its corresponding section. |
| [`imagenes/`](imagenes/) | Topology and lab evidence. The guide includes 30 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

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

> `TRANSIT-SW1` and `TRANSIT-SW2` are interface aliases. The diagram shows no intervening switches or VLAN configuration.

## ISP router configuration

The screenshot and the block below show the ISP instructions. The linked file labels the ports toward A and B differently but uses the same addresses and `/30` masks. The text includes `write memory` without a console response confirming the save.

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

These values describe the lab. NAT traversal is a tunnel setting. The NAT column in each policy separately indicates whether the LAN addresses are translated.

## FortiGate A configuration

### Interfaces

![FortiGate A interfaces](imagenes/02_forti_a_interfaces.png)

On A, `port1` faces the ISP and `port3` faces LAN `192.168.45.0/24`. The management address on `port2` sits outside the hosts’ data path.

![FortiGate A WAN address on port1](imagenes/03_forti_a_wan_port1.png)

`WAN-ISP (port1)` has the address `20.25.8.46/30`. Its ISP neighbor is `20.25.8.45`.

![FortiGate A LAN gateway on port3](imagenes/04_forti_a_lan_port3.png)

`TRANSIT-SW1 (port3)` is the gateway for LAN A at `192.168.45.1/24`.

### Static routes

![FortiGate A default route and route to LAN B](imagenes/05_forti_a_rutas_estaticas.png)

Both routes show `Enabled`. The route to LAN B is more specific than the default for PC-B. The remote FortiGate’s WAN address still uses the ISP route.

- `0.0.0.0/0` via `20.25.8.45` on `WAN-ISP (port1)`.
- `192.168.84.0/24` through `VPN A B`.

### VPN A B tunnel

![VPN A B tunnel status](imagenes/06_forti_a_vpn_up.png)

`VPN A B` shows `Up` on `WAN-ISP (port1)`. This is the tunnel status at the time of the capture. To check whether a request from PC-A reached PC-B, look at B’s inbound policy and the host replies.

![FortiGate B as the remote peer on A](imagenes/07_forti_a_vpn_network.png)

Remote gateway `20.25.8.50` is B’s WAN address. The screen also shows NAT traversal enabled and dead peer detection set to `On Demand`.

![FortiGate A Phase 1 settings](imagenes/08_forti_a_vpn_phase1.png)

A has IKEv2, pre-shared key authentication, `DES-SHA256` and group `14` selected. The key field is masked.

![Local and remote selectors on FortiGate A](imagenes/09_forti_a_phase2_selector.png)

The Phase 2 selector on FortiGate A covers the following networks.

- Local network `192.168.45.0/24`.
- Remote network `192.168.84.0/24`.

![FortiGate A advanced Phase 2 settings](imagenes/10_forti_a_phase2_avanzado.png)

Phase 2 shows `DES-SHA256`, auto-negotiation enabled and PFS disabled. The ports and protocol are set to `All`.

### FortiGate A firewall policies

![Inbound and outbound firewall policies on A](imagenes/11_forti_a_politicas_firewall.png)

On A, `LAN A TO VPN` accepts sessions initiated by PC-A. `VPN TO LAN A` accepts sessions initiated by PC-B through the tunnel. Both rows show `ACCEPT` with NAT disabled.

| Direction | Source | Destination | Service | NAT |
|---|---|---|---|---|
| LAN A -> VPN A B | LAN A | LAN B | ALL | Disabled |
| VPN A B -> LAN A | LAN B | LAN A | ALL | Disabled |

## FortiGate B configuration

Switching to B produced `Your session has expired.` This message concerns the web console session. Sign in again and open **Network → Interfaces** to identify the ports before inspecting the tunnel.

![Expired FortiGate B administration session](imagenes/fortigate-b-session-expired.png)

### Interfaces

![FortiGate B interfaces](imagenes/12_forti_b_interfaces.png)

On B, `port1` carries the WAN address `20.25.8.50/30` and `port3` is PC-B’s gateway at `192.168.84.1/24`. `port2` is for management.

### VPN B - A tunnel

![VPN B - A tunnel status](imagenes/13_forti_b_vpn_up.png)

`VPN B - A` shows `Up` on `WAN-ISP (port1)`. This is B’s view of the same site-to-site tunnel.

![FortiGate A as the remote peer on B](imagenes/14_forti_b_vpn_network.png)

B points to `20.25.8.46`, A’s WAN address. The authentication section shows IKEv2 and a masked pre-shared key.

![FortiGate B Phase 1 settings](imagenes/15_forti_b_vpn_phase1.png)

B’s Phase 1 proposal matches A’s `DES-SHA256` and group `14`. B also displays a lifetime of `86400` seconds.

![FortiGate B Phase 2 selector list](imagenes/16_forti_b_phase2_lista.png)

FortiGate B reverses the local and remote networks in its Phase 2 selector.

- Local network `192.168.84.0/24`.
- Remote network `192.168.45.0/24`.

![Reversed network selectors on B](imagenes/17_forti_b_phase2_selector.png)

In the editor, check `Tunnel Mode`, `IPv4` and the mask `255.255.255.0` in both fields. A’s remote LAN must be B’s local LAN.

![FortiGate B advanced Phase 2 settings](imagenes/18_forti_b_phase2_avanzado.png)

Under `Advanced`, B shows `DES-SHA256`, PFS disabled and auto-negotiation enabled. Both port fields and the protocol are set to `All`, as on A.

### FortiGate B firewall policies

![Outbound policy from LAN B to the tunnel](imagenes/19_forti_b_policy_lan_b_to_vpn.png)

`LAN B TO VPN` accepts sessions initiated on B toward LAN A. Check the address objects in the source and destination columns.

![LAN B source address object](imagenes/20_forti_b_policy_lan_b_source.png)

The `LAN B` source object represents `192.168.84.0/24` on `TRANSIT-SW2 (port3)`.

![The LAN A address object on FortiGate B](imagenes/fortigate-b-lan-a-address.png)

The `LAN A` destination represents `192.168.45.0/24`. The `any` value applies to the object’s interface. The policy still sends traffic through the tunnel.

![Inbound policy from the VPN to LAN B](imagenes/22_forti_b_policy_vpn_to_lan_b.png)

The original report (section 7.4) locates the block from PC-A to PC-B where traffic left the tunnel for LAN B. The highlighted row shows the correction on B. `VPN_TO_LAN_B` allows LAN A to reach LAN B from `VPN B - A` through `TRANSIT-SW2 (port3)`.

![Inbound policy on the second firewall](imagenes/fortigate-b-inbound-traffic.png)

Active rule `(3)` shows `ACCEPT`, NAT disabled and `1.12 kB`. The dimmed row `(2)` shows `0 B`. The counter records traffic on the rule without identifying individual requests or replies.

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

`trace 192.168.45.10` starts at `192.168.84.1`. Hop 2 is silent again. Hop 3 identifies PC-A with `Destination port unreachable` (ICMP type 3, code 3). The destination’s response confirms the probe arrived. The asterisks do not identify the intermediate device.

## Result

Both ends showed `Up`. Each host initiated an ICMP test and received five replies. The traces reached their destinations without identifying the second hop. The tests do not measure throughput or establish that other services work.

This summary covers the VPCS results. Here `trace OK` means the destination replied.

```text
PC-A 192.168.45.10 -> PC-B 192.168.84.10: ping OK
PC-A 192.168.45.10 -> PC-B 192.168.84.10: trace OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: ping OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: trace OK
```

### If only one direction fails

For a new check, follow the session initiator. If [PC-A to PC-B](#pc-a-to-pc-b) fails, inspect [A’s specific route](#static-routes), `LAN A TO VPN` on A and the [active inbound rule on B](#fortigate-b-firewall-policies). If [PC-B to PC-A](#pc-b-to-pc-a) fails, check B’s route to LAN A, `LAN B TO VPN` on B and `VPN TO LAN A` on A. Compare counters before and after the test. If the inbound rule records traffic without a reply, check the destination’s gateway.

---

iClexi · [MIT License](LICENSE)
