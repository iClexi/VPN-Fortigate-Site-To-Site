[English](video.md) · **Español**

# VPN entre sedes con FortiGate desde ambos clientes

[Volver al proyecto](../../README.es.md) · [Video completo](https://www.youtube.com/watch?v=_G2pM1x7R9A)

Cada marca de tiempo abre la grabación en ese momento. Las capturas muestran el entorno de la práctica.

### [01:17](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=77s)

La topología de GNS3 sitúa un router ISP entre dos FortiGate. La LAN A usa `192.168.45.0/24` y la LAN B usa `192.168.84.0/24`.

![VPN entre sedes con FortiGate desde ambos clientes · 01:17](video-0077.png)

### [02:45](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=165s)

En FortiGate 1 la ruta predeterminada apunta a `20.25.8.45`. La ruta específica de la LAN B apunta a la interfaz `VPN A B`.

![VPN entre sedes con FortiGate desde ambos clientes · 02:45](video-0165.png)

### [05:57](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=357s)

La regla seleccionada `VPN_TO_LAN_B` de FortiGate 2 muestra ACCEPT con NAT desactivado. La página 30 del informe explica por qué el túnel estaba UP mientras el tráfico entrante seguía bloqueado. Esta captura muestra la política después del cambio.

![VPN entre sedes con FortiGate desde ambos clientes · 05:57](video-0357.png)

### [06:33](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=393s)

En PC-A se ejecutan `show ip`, `ping 192.168.84.10` y `trace 192.168.84.10`. Se reciben cinco respuestas. El segundo salto no responde, pero el destino devuelve ICMP tipo 3, código 3.

![VPN entre sedes con FortiGate desde ambos clientes · 06:33](video-0393.png)

### [07:09](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=429s)

La consola de PC-B rechaza `SHOW IP` con `Bad command`. En minúsculas funciona `show ip`. Después, `ping 192.168.45.10` y `trace 192.168.45.10` confirman el trayecto inverso. La respuesta final de puerto inalcanzable procede del propio destino.

![VPN entre sedes con FortiGate desde ambos clientes · 07:09](video-0429.png)
