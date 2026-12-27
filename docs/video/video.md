**English** · [Español](video.es.md)

# FortiGate site-to-site VPN from both clients

[Back to the project](../../README.md) · [Full recording](https://www.youtube.com/watch?v=_G2pM1x7R9A)

Select a timestamp to open the recording at that point. Each image shows the original lab environment.

### [01:17](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=77s)

The GNS3 topology places an ISP router between two FortiGate firewalls. LAN A is `192.168.45.0/24` and LAN B is `192.168.84.0/24`.

![FortiGate site-to-site VPN from both clients · 01:17](video-0077.png)

### [02:45](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=165s)

On FortiGate 1 the default route points to `20.25.8.45`. The more specific route for LAN B points to the `VPN A B` interface.

![FortiGate site-to-site VPN from both clients · 02:45](video-0165.png)

### [05:57](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=357s)

The selected `VPN_TO_LAN_B` rule on FortiGate 2 shows ACCEPT with NAT disabled. The report on page 30 explains why the tunnel was UP while incoming traffic was blocked. This frame shows the policy after the change.

![FortiGate site-to-site VPN from both clients · 05:57](video-0357.png)

### [06:33](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=393s)

PC-A runs `show ip`, `ping 192.168.84.10` and `trace 192.168.84.10`. All five pings return. The second hop is silent, but the destination responds with ICMP type 3, code 3.

![FortiGate site-to-site VPN from both clients · 06:33](video-0393.png)

### [07:09](https://www.youtube.com/watch?v=_G2pM1x7R9A&t=429s)

The PC-B console rejects `SHOW IP` with `Bad command`. Lowercase `show ip` works. Then `ping 192.168.45.10` and `trace 192.168.45.10` confirm the reverse path. The final port-unreachable reply comes from the target itself.

![FortiGate site-to-site VPN from both clients · 07:09](video-0429.png)
