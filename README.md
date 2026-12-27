**English** &nbsp; / &nbsp; [Español](README.es.md)

<h1 align="center">FortiGate site-to-site IPsec</h1>

<p align="center"><a href="https://youtu.be/_G2pM1x7R9A">Watch the lab</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Spanish original</a> &nbsp; · &nbsp; <a href="./scripts/">Configuration files</a></p>

<!-- reports:start -->

**Full report** · [English](docs/technical-report.en.pdf) · [Español](docs/Documentacion%20Tecnica%20Profesional.pdf) · 31 pages

[5 timestamped frames from the recording](docs/video/video.md)

<!-- reports:end -->

Two FortiGate appliances connect separate LANs. Compare the route, Phase 2 selectors and policies for each direction with the client test.

![Original topology · FortiGate site-to-site IPsec](imagenes/01_topologia_general.png)

## Read the evidence

| Sequence | Capture | Source |
|---|---|---|
| 1 | [Static routes](imagenes/05_forti_a_rutas_estaticas.png) | Image 05 |
| 2 | [Selectors on A](imagenes/09_forti_a_phase2_selector.png) | Image 09 |
| 3 | [Selectors on B](imagenes/17_forti_b_phase2_selector.png) | Image 17 |
| 4 | [LAN to VPN](imagenes/19_forti_b_policy_lan_b_to_vpn.png) | Image 19 |
| 5 | [VPN to LAN](imagenes/22_forti_b_policy_vpn_to_lan_b.png) | Image 22 |
| 6 | [Client traffic](imagenes/23_pc_a_show_ip_ping_lan_b.png) | Image 23 |

When the tunnel is up, check the policy direction, matching addresses and return route before changing tunnel settings.

[All captures](./imagenes/) · [Verification sheet](docs/check.md) · [Fortinet](https://docs.fortinet.com/document/managed-fortigate-service/latest/service-catalog-use-cases/620219/use-case-remote-2-site-to-site-ipsec-vpn)

The screenshots come from the original lab. Reproduce only inside an isolated network with your own addresses and credentials.

---

[MIT](LICENSE) for original contributions by Michael Robles. Third-party code, brands and assets retain their own terms.

<a id="original"></a>
<details>
<summary>Original documentation / Documento original</summary>

# VPN Fortigate Site-To-Site

![FortiGate](https://img.shields.io/badge/FortiGate-VM64-red)
![VPN](https://img.shields.io/badge/VPN-Site--to--Site-blue)
![IPsec](https://img.shields.io/badge/IPsec-IKEv2-orange)
![Estado](https://img.shields.io/badge/Estado-Funcional-brightgreen)
![GNS3](https://img.shields.io/badge/GNS3-Lab-green)

**Estudiante:** Michael Robles  
**Matrícula:** 2025-0845  
**Repositorio:** https://github.com/iClexi/VPN-Fortigate-Site-To-Site  
**Video:** https://youtu.be/_G2pM1x7R9A

## Descripción

Este repositorio documenta la implementación de una **VPN Site-to-Site con FortiGate** en GNS3. El laboratorio conecta dos redes LAN independientes mediante un túnel IPsec entre dos firewalls FortiGate. El router ISP funciona únicamente como medio de tránsito WAN entre ambos extremos.

La comunicación validada es directa entre hosts finales:

- PC-A `192.168.45.10/24` hacia PC-B `192.168.84.10/24`.
- PC-B `192.168.84.10/24` hacia PC-A `192.168.45.10/24`.

## Topología

```text
PC-A --- FortiGate A --- ISP --- FortiGate B --- PC-B
```

![Topología general](imagenes/01_topologia_general.png)

La topología usada tiene dos redes LAN, un router ISP y dos firewalls FortiGate. El ISP conecta los dos FortiGate por sus interfaces WAN. El túnel IPsec permite que las redes privadas se comuniquen sin que el ISP conozca rutas internas hacia las LAN.

## Direccionamiento IP

| Equipo | Interfaz | Rol | IP |
|---|---|---|---|
| FortiGate A | port1 | WAN-ISP | `20.25.8.46/30` |
| FortiGate A | port3 | LAN A | `192.168.45.1/24` |
| FortiGate A | port2 | GUI | `192.168.68.250/22` |
| ISP | Gi0/0 | Hacia FortiGate A | `20.25.8.45/30` |
| ISP | Gi0/1 | Hacia FortiGate B | `20.25.8.49/30` |
| FortiGate B | port1 | WAN-ISP | `20.25.8.50/30` |
| FortiGate B | port3 | LAN B | `192.168.84.1/24` |
| FortiGate B | port2 | GUI | `192.168.68.251/22` |
| PC-A | e0 | Host LAN A | `192.168.45.10/24` |
| PC-B | e0 | Host LAN B | `192.168.84.10/24` |

> No se utilizaron VLANs en esta práctica. Los switches funcionan únicamente como elementos de capa 2.

## Script de configuración del ISP

```cisco
enable
configure terminal
hostname ISP
no ip domain-lookup

interface gigabitEthernet0/0
 description Hacia FortiGate-1 WAN-ISP port1
 ip address 20.25.8.45 255.255.255.252
 no shutdown

interface gigabitEthernet0/1
 description Hacia FortiGate-2 WAN-ISP port1
 ip address 20.25.8.49 255.255.255.252
 no shutdown

end
write memory
```

## Parámetros principales de la VPN

| Parámetro | Valor |
|---|---|
| Tipo | IPsec Site-to-Site |
| Creación | Custom desde GUI |
| IKE | Version 2 |
| PSK | `ITLA20250845` |
| Phase 1 | `DES-SHA256` |
| Grupo DH | `14` |
| Phase 2 | `DES-SHA256` |
| PFS | Disabled |
| NAT Traversal | Enabled |
| DPD | On Demand |
| NAT en políticas | Disabled |

## Configuración de FortiGate A

### Interfaces

![FortiGate A interfaces](imagenes/02_forti_a_interfaces.png)

FortiGate A usa `port1` como interfaz WAN hacia el ISP y `port3` como interfaz LAN para la red 192.168.45.0/24.

![FortiGate A WAN](imagenes/03_forti_a_wan_port1.png)

La interfaz `WAN-ISP (port1)` tiene la IP `20.25.8.46/30` y se conecta contra el ISP en `20.25.8.45`.

![FortiGate A LAN](imagenes/04_forti_a_lan_port3.png)

La interfaz `TRANSIT-SW1 (port3)` funciona como gateway de LAN A con la IP `192.168.45.1/24`.

### Rutas estáticas

![FortiGate A rutas estáticas](imagenes/05_forti_a_rutas_estaticas.png)

FortiGate A tiene una ruta por defecto hacia el ISP y una ruta hacia la LAN B por el túnel VPN:

- `0.0.0.0/0` vía `20.25.8.45` por `WAN-ISP (port1)`.
- `192.168.84.0/24` por `VPN A B`.

### Túnel VPN A B

![FortiGate A VPN UP](imagenes/06_forti_a_vpn_up.png)

El túnel `VPN A B` aparece en estado **UP**, indicando que Phase 1 y Phase 2 ya negociaron correctamente.

![FortiGate A red del túnel](imagenes/07_forti_a_vpn_network.png)

En FortiGate A el peer remoto es `20.25.8.50`, que corresponde al WAN de FortiGate B.

![FortiGate A Phase 1](imagenes/08_forti_a_vpn_phase1.png)

La autenticación usa clave precompartida, IKEv2 y propuesta `DES-SHA256`.

![FortiGate A Phase 2](imagenes/09_forti_a_phase2_selector.png)

El selector Phase 2 de FortiGate A usa:

- Local: `192.168.45.0/24`.
- Remoto: `192.168.84.0/24`.

![FortiGate A Phase 2 avanzado](imagenes/10_forti_a_phase2_avanzado.png)

La propuesta Phase 2 usa `DES-SHA256`, puertos/protocolo en `All`, auto-negotiate habilitado y PFS deshabilitado.

### Políticas de FortiGate A

![FortiGate A políticas](imagenes/11_forti_a_politicas_firewall.png)

Políticas configuradas en FortiGate A:

| Dirección | Source | Destination | Service | NAT |
|---|---|---|---|---|
| LAN A -> VPN A B | LAN A | LAN B | ALL | Disabled |
| VPN A B -> LAN A | LAN B | LAN A | ALL | Disabled |

## Configuración de FortiGate B

### Interfaces

![FortiGate B interfaces](imagenes/12_forti_b_interfaces.png)

FortiGate B usa `port1` como WAN hacia el ISP y `port3` como LAN para la red 192.168.84.0/24.

### Túnel VPN B - A

![FortiGate B VPN UP](imagenes/13_forti_b_vpn_up.png)

El túnel `VPN B - A` también aparece en estado **UP**.

![FortiGate B red del túnel](imagenes/14_forti_b_vpn_network.png)

En FortiGate B el peer remoto es `20.25.8.46`, que corresponde al WAN de FortiGate A.

![FortiGate B Phase 1](imagenes/15_forti_b_vpn_phase1.png)

La Phase 1 de FortiGate B coincide con FortiGate A: IKEv2, PSK y `DES-SHA256`.

![FortiGate B Phase 2 lista](imagenes/16_forti_b_phase2_lista.png)

El selector Phase 2 de FortiGate B está invertido respecto a FortiGate A:

- Local: `192.168.84.0/24`.
- Remoto: `192.168.45.0/24`.

![FortiGate B Phase 2 detalle](imagenes/17_forti_b_phase2_selector.png)

![FortiGate B Phase 2 avanzado](imagenes/18_forti_b_phase2_avanzado.png)

### Políticas de FortiGate B

![FortiGate B política LAN B a VPN](imagenes/19_forti_b_policy_lan_b_to_vpn.png)

Esta política permite que LAN B salga hacia el túnel VPN para comunicarse con LAN A.

![Objeto LAN B](imagenes/20_forti_b_policy_lan_b_source.png)

`LAN B` corresponde a la subnet `192.168.84.0/24` asociada a `TRANSIT-SW2 (port3)`.

![Objeto LAN A](imagenes/21_forti_b_policy_lan_a_destination.png)

`LAN A` corresponde a la subnet remota `192.168.45.0/24`.

![FortiGate B política VPN a LAN B](imagenes/22_forti_b_policy_vpn_to_lan_b.png)

La política `VPN_TO_LAN_B` permite el tráfico que entra desde el túnel `VPN B - A` hacia `TRANSIT-SW2 (port3)`. Esta política fue clave para permitir el ping desde PC-A hacia PC-B.

## Pruebas de conectividad

### PC-A hacia PC-B

![PC-A ping LAN B](imagenes/23_pc_a_show_ip_ping_lan_b.png)

PC-A tiene la IP `192.168.45.10/24` y logra hacer ping exitosamente hacia PC-B `192.168.84.10`.

![PC-A trace LAN B](imagenes/24_pc_a_trace_lan_b.png)

El trace-route desde PC-A muestra salida por `192.168.45.1`, cruce por la VPN y llegada al destino `192.168.84.10`. El salto con asteriscos es normal porque el túnel IPsec no siempre se muestra como un salto visible.

### PC-B hacia PC-A

![PC-B ping LAN A](imagenes/25_pc_b_ping_lan_a.png)

PC-B logra hacer ping hacia PC-A `192.168.45.10`, validando comunicación en sentido contrario.

![PC-B trace LAN A](imagenes/26_pc_b_trace_lan_a.png)

El trace-route desde PC-B confirma el camino de retorno hacia LAN A.

## Resultado final

La VPN Site-to-Site quedó funcional. Los túneles aparecen en estado **UP**, los selectores Phase 2 coinciden correctamente y las políticas de firewall permiten el tráfico entre ambas LAN con NAT deshabilitado.

Pruebas validadas:

```text
PC-A 192.168.45.10 -> PC-B 192.168.84.10: ping OK
PC-A 192.168.45.10 -> PC-B 192.168.84.10: trace OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: ping OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: trace OK
```

## Estructura del repositorio recomendada

```text
VPN-Fortigate-Site-To-Site/
├── README.md
├── docs/
│   ├── Documentacion Tecnica Profesional.docx
│   └── Documentacion Tecnica Profesional.pdf
├── imagenes/
│   ├── 01_topologia_general.png
│   ├── 02_forti_a_interfaces.png
│   └── ...
```


</details>
