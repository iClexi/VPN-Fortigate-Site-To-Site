[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">IPsec entre sedes con FortiGate</h1>

<p align="center"><a href="https://youtu.be/_G2pM1x7R9A">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./scripts/">Archivos de configuración</a></p>

<!-- reports:start -->

**Informe completo** · [Español](docs/Documentacion%20Tecnica%20Profesional.pdf) · [English](docs/technical-report.en.pdf) · 31 páginas

[5 capturas del video con marcas de tiempo](docs/video/video.es.md)

<!-- reports:end -->

Dos equipos FortiGate conectan redes locales distintas. Compara la ruta, los selectores de fase 2 y las políticas de ambos sentidos con la prueba del cliente.

![Topología original · IPsec entre sedes con FortiGate](imagenes/01_topologia_general.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Rutas estáticas](imagenes/05_forti_a_rutas_estaticas.png) | Imagen 05 |
| 2 | [Selectores en A](imagenes/09_forti_a_phase2_selector.png) | Imagen 09 |
| 3 | [Selectores en B](imagenes/17_forti_b_phase2_selector.png) | Imagen 17 |
| 4 | [LAN a VPN](imagenes/19_forti_b_policy_lan_b_to_vpn.png) | Imagen 19 |
| 5 | [VPN a LAN](imagenes/22_forti_b_policy_vpn_to_lan_b.png) | Imagen 22 |
| 6 | [Tráfico del cliente](imagenes/23_pc_a_show_ip_ping_lan_b.png) | Imagen 23 |

Si el túnel está activo, verifica el sentido de la política, las direcciones y la ruta de retorno antes de cambiar su configuración.

[Todas las capturas](./imagenes/) · [Hoja de comprobación](docs/check.es.md) · [Fortinet](https://docs.fortinet.com/document/managed-fortigate-service/latest/service-catalog-use-cases/620219/use-case-remote-2-site-to-site-ipsec-vpn)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
