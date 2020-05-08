This feature is experimental

### First of all

1. You already have a Brook server, $ brook server...
2. If your OS is Windows, download and install [TAP-windows](https://swupdate.openvpn.org/community/releases/tap-windows-9.21.2.exe). Restart your computer.
3. ROOT privileges required, run with **root** or **sudo** on Unix, open CMD as **administrator** on Windows

### Run brook tun

```
brook tun -s server_address:port -p password -l 127.0.0.1:1080 --letBrookDoAllForMe
```

> brook will listen 1080 and 53(dns) port, more parameters `brook tun -h`

### What does --letBrookDoAllForMe do?

When start

1. Set system DNS server with listen address(127.0.0.1)
2. Add routes:
    ```
    0.0.0.0/1 via tunGateway
    128.0.0.0/1 via tunGateway
    server_ip via defaultGateway
    ```
When stop

1. Set system DNS server with original DNS
2. Clean added routes

> If without --letBrookDoAllForMe, your must configure DNS and routes manually

### Windows problem

> If you want to use it to play games. You must make sure your network to server is stable.<br/>
> Windows OS in some countries, it will block connections randomly. Just install US Version Windows OS and disable firewall, privacy options, location, etc.