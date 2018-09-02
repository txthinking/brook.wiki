### First of all

1. You already have a Brook server, $ brook server...

### Linux/MacOS

```
$ sudo brook vpn -l 127.0.0.1:1080 -s server_address:port -p password
```

### Windows

0. Windows Settings -> Time & Language -> Region & Language -> Additional date, time & regional settings -> Change location -> Administrative -> Change system locale -> UTF-8 -> OK. Restart your computer.
1. Download and install [TAP-windows](https://swupdate.openvpn.org/community/releases/tap-windows-9.21.2.exe)[a]. Restart your computer.
2. Run CMD as administrator
3. Run brook
   ```
   > cd path\to\brook
   > brook vpn -l 127.0.0.1:1080 -s server_address:port -p password --defaultGateway your_default_gateway
   ```
> If you want to use it to play games. You must make sure your network to server is stable.<br/>
> If you are in China, please don't use China Version Windows OS, it will block connections randomly. Just install US Version Windows OS and disable firewall, privacy options, location, etc.

---

a: https://openvpn.net/index.php/open-source/downloads.html