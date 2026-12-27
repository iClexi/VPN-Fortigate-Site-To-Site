<p align="right"><a href="README.md">English</a></p>

<h1 align="center">VPN Site-to-Site con FortiGate</h1>

![FortiGate](https://img.shields.io/badge/FortiGate-VM64-red)
![VPN](https://img.shields.io/badge/VPN-Site--to--Site-blue)
![IPsec](https://img.shields.io/badge/IPsec-IKEv2-orange)
![Estado](https://img.shields.io/badge/Estado-Funcional-brightgreen)
![GNS3](https://img.shields.io/badge/GNS3-Lab-green)

**Michael Robles** · [Video](https://youtu.be/_G2pM1x7R9A) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuración del ISP](scripts/Configuracion_ISP.txt)

## Descripción

Este repositorio documenta la implementación de una **VPN Site-to-Site con FortiGate** en GNS3. El laboratorio conecta dos redes LAN independientes mediante un túnel IPsec entre dos firewalls FortiGate. El router ISP funciona únicamente como medio de tránsito WAN entre ambos extremos.

La comunicación se validó directamente entre los dos hosts finales.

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

> Los switches funcionan en capa 2. Esta topología no utiliza VLAN.

## Configuración del router ISP

Conecta `GigabitEthernet0/0` a FortiGate A y `GigabitEthernet0/1` a FortiGate B. Ambos enlaces usan una máscara /30. Las descripciones de interfaz corresponden al video.

![Direcciones del ISP y comando para guardar](imagenes/isp-router-interfaces.png)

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

## Parámetros principales de la VPN

| Parámetro | Valor |
|---|---|
| Tipo | IPsec Site-to-Site |
| Creación | Personalizada desde la interfaz gráfica |
| IKE | Versión 2 |
| PSK | `<clave-precompartida>` |
| Fase 1 | `DES-SHA256` |
| Grupo DH | `14` |
| Fase 2 | `DES-SHA256` |
| PFS | Desactivado |
| NAT Traversal | Activado |
| DPD | Bajo demanda |
| NAT en políticas | Desactivado |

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

FortiGate A tiene una ruta por defecto hacia el ISP y una ruta hacia la LAN B por el túnel VPN.

- `0.0.0.0/0` vía `20.25.8.45` por `WAN-ISP (port1)`.
- `192.168.84.0/24` por `VPN A B`.

### Túnel VPN A B

![FortiGate A VPN UP](imagenes/06_forti_a_vpn_up.png)

El túnel `VPN A B` aparece en estado **UP**, indicando que fase 1 y fase 2 ya negociaron correctamente.

![FortiGate A red del túnel](imagenes/07_forti_a_vpn_network.png)

En FortiGate A el peer remoto es `20.25.8.50`, que corresponde al WAN de FortiGate B.

![FortiGate A fase 1](imagenes/08_forti_a_vpn_phase1.png)

La autenticación usa clave precompartida, IKEv2 y propuesta `DES-SHA256`.

![FortiGate A fase 2](imagenes/09_forti_a_phase2_selector.png)

El selector de fase 2 de FortiGate A identifica las dos subredes.

- Local: `192.168.45.0/24`.
- Remoto: `192.168.84.0/24`.

![FortiGate A fase 2 avanzado](imagenes/10_forti_a_phase2_avanzado.png)

La propuesta fase 2 usa `DES-SHA256`, puertos/protocolo en `All`, auto-negotiate habilitado y PFS deshabilitado.

### Políticas de FortiGate A

![FortiGate A políticas](imagenes/11_forti_a_politicas_firewall.png)

Las dos políticas permiten iniciar la comunicación desde cualquiera de las dos sedes.

| Dirección | Origen | Destino | Servicio | NAT |
|---|---|---|---|---|
| LAN A -> VPN A B | LAN A | LAN B | ALL | Desactivado |
| VPN A B -> LAN A | LAN B | LAN A | ALL | Desactivado |

## Configuración de FortiGate B

La sesión de administración había caducado al cambiar al segundo cortafuegos. Vuelve a iniciar sesión y abre **Red → Interfaces** en FortiGate B.

![Sesión de administración caducada en FortiGate B](imagenes/fortigate-b-session-expired.png)

### Interfaces

![FortiGate B interfaces](imagenes/12_forti_b_interfaces.png)

FortiGate B usa `port1` como WAN hacia el ISP y `port3` como LAN para la red 192.168.84.0/24.

### Túnel VPN B - A

![FortiGate B VPN UP](imagenes/13_forti_b_vpn_up.png)

El túnel `VPN B - A` también aparece en estado **UP**.

![FortiGate B red del túnel](imagenes/14_forti_b_vpn_network.png)

En FortiGate B el peer remoto es `20.25.8.46`, que corresponde al WAN de FortiGate A.

![FortiGate B fase 1](imagenes/15_forti_b_vpn_phase1.png)

La fase 1 de FortiGate B coincide con la de FortiGate A. Ambos usan IKEv2, PSK y `DES-SHA256`.

![FortiGate B fase 2 lista](imagenes/16_forti_b_phase2_lista.png)

El selector de fase 2 de FortiGate B está invertido respecto a FortiGate A.

- Local: `192.168.84.0/24`.
- Remoto: `192.168.45.0/24`.

![FortiGate B fase 2 detalle](imagenes/17_forti_b_phase2_selector.png)

![FortiGate B fase 2 avanzado](imagenes/18_forti_b_phase2_avanzado.png)

### Políticas de FortiGate B

![FortiGate B política LAN B a VPN](imagenes/19_forti_b_policy_lan_b_to_vpn.png)

Esta política permite que LAN B salga hacia el túnel VPN para comunicarse con LAN A.

![Objeto LAN B](imagenes/20_forti_b_policy_lan_b_source.png)

`LAN B` corresponde a la subnet `192.168.84.0/24` asociada a `TRANSIT-SW2 (port3)`.

![Objeto de dirección LAN A en FortiGate B](imagenes/fortigate-b-lan-a-address.png)

Al abrir el destino de la regla, el objeto LAN A muestra la red remota `192.168.45.0/24`. La interfaz figura como `any`.

![FortiGate B política VPN a LAN B](imagenes/22_forti_b_policy_vpn_to_lan_b.png)

La política `VPN_TO_LAN_B` permite el tráfico que entra desde el túnel `VPN B - A` hacia `TRANSIT-SW2 (port3)`. Esta política fue clave para permitir el ping desde PC-A hacia PC-B.

![Política de entrada en el segundo cortafuegos](imagenes/fortigate-b-inbound-traffic.png)

El contador de la regla activa registra 1,12 kB. La acción es `ACCEPT` y NAT está desactivado. Ese tráfico confirma que los paquetes pasaron por la regla.

## Pruebas de conectividad

### PC-A hacia PC-B

![PC-A ping LAN B](imagenes/23_pc_a_show_ip_ping_lan_b.png)

PC-A tiene la IP `192.168.45.10/24`. Las cinco solicitudes de `ping 192.168.84.10` recibieron respuesta de PC-B.

![PC-A trace LAN B](imagenes/24_pc_a_trace_lan_b.png)

`trace 192.168.84.10` muestra la salida por `192.168.45.1` y la llegada a PC-B. El segundo salto no responde a la traza. El mensaje ICMP de tipo 3 y código 3 procede del propio destino.

### PC-B hacia PC-A

![VPCS rechaza SHOW IP y reconoce show ip en PC-B](imagenes/pc-b-show-ip.png)

En PC-B, VPCS devolvió `Bad command` al ejecutar `SHOW IP`. En minúsculas, `show ip` mostró la dirección `192.168.84.10/24` y la puerta de enlace `192.168.84.1`.

![PC-B ping LAN A](imagenes/25_pc_b_ping_lan_a.png)

Las cinco solicitudes de `ping 192.168.45.10` recibieron respuesta de PC-A.

![PC-B trace LAN A](imagenes/26_pc_b_trace_lan_a.png)

`trace 192.168.45.10` confirma el camino de retorno hacia la LAN A por la puerta de enlace `192.168.84.1`.

## Resultado final

La VPN Site-to-Site quedó funcional. Los túneles aparecen en estado **UP**, los selectores fase 2 coinciden correctamente y las políticas de firewall permiten el tráfico entre ambas LAN con NAT deshabilitado.

Estos fueron los resultados de las pruebas entre los equipos.

```text
PC-A 192.168.45.10 -> PC-B 192.168.84.10: ping OK
PC-A 192.168.45.10 -> PC-B 192.168.84.10: trace OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: ping OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: trace OK
```

---

Michael Robles · [Licencia MIT](docs/LICENSE.es.md)
