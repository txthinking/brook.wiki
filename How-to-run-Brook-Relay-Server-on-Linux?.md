### What is Relay Server?

```
client <---> relay server <---> server
```

### First of all

1. You must have a Linux (VPS or machine). [What is Linux VPS?](https://www.google.com/search?q=-baidu%20linux+vps)
1. Ensure you can ssh into your Linux. [What is SSH?](https://en.wikipedia.org/wiki/Secure_Shell)
1. SSH into your Linux.
1. Download `brook`: `$ wget [Brook Server for Linux]` (The file link can be found [here](https://github.com/txthinking/brook#download))
1. Make brook executable: `$ chmod +x brook`

### Run brook relay server
* Start brook: `$ ./brook relay -l :9999 -r server_address:port`
    * This will listen on TCP/UDP port 9999, your can choose other port
    * If your linux enabled soft firewall, ensure it allowed both TCP/UDP 9999 port.
    * If your linux has hard firewall, ensure it allowed both TCP/UDP 9999 port.
* Stop brook: press `Control + C`

### Run brook relay server n background

* Start and run in background `$ nohup ./brook relay -l :9999 -r server_address:port &`
    * If your linux enabled soft firewall, ensure it allowed both TCP/UDP 9999 port.
    * If your linux has hard firewall, ensure it allowed both TCP/UDP 9999 port.
* Stop in background `$ killall brook`
