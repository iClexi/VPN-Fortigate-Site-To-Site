<p align="right"><a href="README.md">English</a></p>

<h1 align="center">VPN de sitio a sitio con FortiGate</h1>

[Video](https://youtu.be/_G2pM1x7R9A) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuración del ISP](scripts/Configuracion_ISP.txt)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación.

## Índice

1. [Descripción](#descripción)
2. [Objetivo del laboratorio](#objetivo-del-laboratorio)
3. [Topología](#topología)
4. [Estructura del repositorio](#estructura-del-repositorio)
5. [Direccionamiento IP](#direccionamiento-ip)
6. [Configuración del router ISP](#configuración-del-router-isp)
7. [Parámetros principales de la VPN](#parámetros-principales-de-la-vpn)
8. [Configuración de FortiGate A](#configuración-de-fortigate-a)
9. [Configuración de FortiGate B](#configuración-de-fortigate-b)
10. [Pruebas de conectividad](#pruebas-de-conectividad)
11. [Resultado final](#resultado-final)

## Descripción

Este repositorio documenta la implementación de una **VPN Site-to-Site con FortiGate** en GNS3. El laboratorio conecta dos redes LAN independientes mediante un túnel IPsec entre dos firewalls FortiGate. El router ISP funciona únicamente como medio de tránsito WAN entre ambos extremos.

La comunicación se validó directamente entre los dos hosts finales.

- PC-A `192.168.45.10/24` hacia PC-B `192.168.84.10/24`.
- PC-B `192.168.84.10/24` hacia PC-A `192.168.45.10/24`.

## Objetivo del laboratorio

La topología usada tiene dos redes LAN, un router ISP y dos firewalls FortiGate. El ISP conecta los dos FortiGate por sus interfaces WAN. El túnel IPsec permite que las redes privadas se comuniquen sin que el ISP conozca rutas internas hacia las LAN.

1. Dar alcance a las dos interfaces WAN mediante el router ISP.
2. Configurar el túnel entre los dos FortiGate y las rutas hacia la LAN opuesta.
3. Comprobar la política de salida de una sede y la de entrada de la otra.
4. Iniciar `ping` y `trace` desde cada PC para verificar ambos sentidos de la comunicación.

## Topología

```text
PC-A --- FortiGate A --- ISP --- FortiGate B --- PC-B
```

![Topología general](imagenes/01_topologia_general.png)

En GNS3, cada PC se conecta directamente a su FortiGate. Los enlaces `e0` de los cortafuegos van al ISP y los `e2` a cada LAN. En la interfaz de administración se identifican como `port1` y `port3`, respectivamente. El ISP solo necesita las redes de tránsito.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`scripts/`](scripts/) | Configuración de las dos interfaces de tránsito del ISP. Las pantallas de cada FortiGate se explican en su sección. |
| [`imagenes/`](imagenes/) | Topología y evidencias de la práctica. La guía enlaza 30 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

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

> Los nombres `TRANSIT-SW1` y `TRANSIT-SW2` son alias de interfaz. El diagrama no muestra switches intermedios ni una configuración de VLAN.

## Configuración del router ISP

La captura y el bloque siguiente muestran las instrucciones para el ISP. El archivo enlazado usa otras descripciones para los puertos de A y B, pero conserva las mismas direcciones y máscaras `/30`. La línea `write memory` aparece en el texto sin una respuesta de la consola que confirme el guardado.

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

Estos valores documentan el laboratorio. La opción de NAT traversal pertenece al túnel. La columna NAT de cada política indica por separado si se traducen las direcciones de las LAN.

## Configuración de FortiGate A

### Interfaces

![FortiGate A interfaces](imagenes/02_forti_a_interfaces.png)

En A, `port1` enlaza con el ISP y `port3` con la LAN `192.168.45.0/24`. La dirección de administración de `port2` queda fuera del recorrido de datos entre los equipos.

![FortiGate A WAN](imagenes/03_forti_a_wan_port1.png)

La interfaz `WAN-ISP (port1)` tiene la IP `20.25.8.46/30` y se conecta contra el ISP en `20.25.8.45`.

![FortiGate A LAN](imagenes/04_forti_a_lan_port3.png)

La interfaz `TRANSIT-SW1 (port3)` funciona como gateway de LAN A con la IP `192.168.45.1/24`.

### Rutas estáticas

![FortiGate A rutas estáticas](imagenes/05_forti_a_rutas_estaticas.png)

Las dos rutas figuran como `Enabled`. Para PC-B, la ruta de LAN B es más específica que la predeterminada. La dirección WAN del otro FortiGate sigue la ruta del ISP.

- `0.0.0.0/0` vía `20.25.8.45` por `WAN-ISP (port1)`.
- `192.168.84.0/24` por `VPN A B`.

### Túnel VPN A B

![FortiGate A VPN UP](imagenes/06_forti_a_vpn_up.png)

`VPN A B` figura como `Up` y está asociado a `WAN-ISP (port1)`. La lista muestra el estado del túnel en ese momento. Para saber si una solicitud de PC-A llegó a PC-B, consulta la política de entrada de B y las respuestas del host.

![FortiGate A red del túnel](imagenes/07_forti_a_vpn_network.png)

La puerta de enlace remota `20.25.8.50` es la WAN de B. La pantalla también muestra NAT traversal habilitado y detección del par inactivo en `On Demand`.

![FortiGate A fase 1](imagenes/08_forti_a_vpn_phase1.png)

En A están seleccionados IKEv2, autenticación por clave precompartida, `DES-SHA256` y grupo `14`. El campo de clave está oculto.

![FortiGate A fase 2](imagenes/09_forti_a_phase2_selector.png)

El selector de fase 2 de FortiGate A identifica las dos subredes.

- Local: `192.168.45.0/24`.
- Remoto: `192.168.84.0/24`.

![FortiGate A fase 2 avanzado](imagenes/10_forti_a_phase2_avanzado.png)

En la fase 2 se ven `DES-SHA256`, negociación automática habilitada y PFS desactivado. Los puertos y el protocolo figuran como `All`.

### Políticas de FortiGate A

![FortiGate A políticas](imagenes/11_forti_a_politicas_firewall.png)

En A, `LAN A TO VPN` acepta las sesiones que inicia PC-A. `VPN TO LAN A` acepta las que inicia PC-B desde el túnel. Las dos filas muestran `ACCEPT` y NAT desactivado.

| Dirección | Origen | Destino | Servicio | NAT |
|---|---|---|---|---|
| LAN A -> VPN A B | LAN A | LAN B | ALL | Desactivado |
| VPN A B -> LAN A | LAN B | LAN A | ALL | Desactivado |

## Configuración de FortiGate B

Al pasar a B apareció `Your session has expired.` El aviso corresponde al acceso a la consola web. Para consultar el túnel, vuelve a iniciar sesión y abre **Network → Interfaces** para identificar los puertos.

![Sesión de administración caducada en FortiGate B](imagenes/fortigate-b-session-expired.png)

### Interfaces

![FortiGate B interfaces](imagenes/12_forti_b_interfaces.png)

En B, `port1` tiene la dirección WAN `20.25.8.50/30` y `port3` es la puerta de enlace `192.168.84.1/24` de PC-B. `port2` se reserva para la administración.

### Túnel VPN B - A

![FortiGate B VPN UP](imagenes/13_forti_b_vpn_up.png)

`VPN B - A` aparece como `Up` en `WAN-ISP (port1)`. Es la vista de B del mismo túnel entre las dos sedes.

![FortiGate B red del túnel](imagenes/14_forti_b_vpn_network.png)

B apunta a `20.25.8.46`, la WAN de A. La sección de autenticación muestra IKEv2 y una clave precompartida oculta.

![FortiGate B fase 1](imagenes/15_forti_b_vpn_phase1.png)

La propuesta de fase 1 coincide con A en `DES-SHA256` y grupo `14`. En B también se ve una duración de `86400` segundos.

![FortiGate B fase 2 lista](imagenes/16_forti_b_phase2_lista.png)

El selector de fase 2 de FortiGate B está invertido respecto a FortiGate A.

- Local: `192.168.84.0/24`.
- Remoto: `192.168.45.0/24`.

![FortiGate B fase 2 detalle](imagenes/17_forti_b_phase2_selector.png)

En el editor, comprueba `Tunnel Mode`, `IPv4` y la máscara `255.255.255.0` en ambos campos. La LAN que A trata como remota debe ser la local de B.

![FortiGate B fase 2 avanzado](imagenes/18_forti_b_phase2_avanzado.png)

En `Advanced`, B muestra `DES-SHA256`, PFS desactivado y negociación automática habilitada. Los dos puertos y el protocolo figuran como `All`, igual que en A.

### Políticas de FortiGate B

![FortiGate B política LAN B a VPN](imagenes/19_forti_b_policy_lan_b_to_vpn.png)

`LAN B TO VPN` acepta las sesiones que se inician en B hacia la LAN A. Los dos objetos de dirección se pueden comprobar en las columnas de origen y destino.

![Objeto LAN B](imagenes/20_forti_b_policy_lan_b_source.png)

El origen `LAN B` representa `192.168.84.0/24` en `TRANSIT-SW2 (port3)`.

![Objeto de dirección LAN A en FortiGate B](imagenes/fortigate-b-lan-a-address.png)

El destino `LAN A` corresponde a `192.168.45.0/24`. El valor `any` se refiere a la interfaz del objeto. La regla sigue enviando el tráfico por el túnel.

![FortiGate B política VPN a LAN B](imagenes/22_forti_b_policy_vpn_to_lan_b.png)

El informe original (sección 7.4) sitúa el bloqueo de PC-A hacia PC-B en la salida del túnel hacia la LAN B. La fila resaltada muestra la corrección en B. `VPN_TO_LAN_B` permite el tráfico de LAN A a LAN B desde `VPN B - A` hacia `TRANSIT-SW2 (port3)`.

![Política de entrada en el segundo cortafuegos](imagenes/fortigate-b-inbound-traffic.png)

La regla activa `(3)` muestra `ACCEPT`, NAT desactivado y `1.12 kB`. La fila atenuada `(2)` marca `0 B`. El contador acredita tráfico en la regla, pero no identifica cada solicitud ni su respuesta.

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

`trace 192.168.45.10` sale por `192.168.84.1`. El salto 2 tampoco responde y el salto 3 identifica a PC-A con `Destination port unreachable` (ICMP tipo 3, código 3). La respuesta del destino confirma que la sonda llegó. Los asteriscos no identifican el dispositivo intermedio.

## Resultado final

Ambos extremos mostraron `Up`. Los dos equipos iniciaron pruebas ICMP y recibieron cinco respuestas cada uno. Las trazas alcanzaron el destino sin identificar el segundo salto. Estas pruebas no miden el rendimiento ni comprueban otros servicios.

La siguiente síntesis recoge los resultados de VPCS. El término `trace OK` indica que respondió el destino.

```text
PC-A 192.168.45.10 -> PC-B 192.168.84.10: ping OK
PC-A 192.168.45.10 -> PC-B 192.168.84.10: trace OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: ping OK
PC-B 192.168.84.10 -> PC-A 192.168.45.10: trace OK
```

### Si solo falla un sentido

Para una nueva comprobación, sigue el sentido de inicio de la sesión. Si falla [PC-A hacia PC-B](#pc-a-hacia-pc-b), revisa la [ruta específica de A](#rutas-estáticas), `LAN A TO VPN` en A y la [regla de entrada activa en B](#políticas-de-fortigate-b). Si falla [PC-B hacia PC-A](#pc-b-hacia-pc-a), comprueba la ruta de B hacia LAN A, `LAN B TO VPN` en B y `VPN TO LAN A` en A. Compara los contadores antes y después de la prueba y verifica la puerta de enlace del destino si la regla de entrada registra tráfico sin respuesta.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
