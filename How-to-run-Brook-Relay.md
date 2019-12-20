### What is Relay Server?

```
client <---> relay server <---> server
```

### Run brook relay server

* Start brook: `$ brook relay -l :9999 -r server_address:port`
    * This will listen on TCP/UDP port 9999, your can choose other port
    * If you have firewall, ensure it allowed both TCP/UDP 9999 port.
    * **Don't forget to allow UDP port**
* Stop brook: press `Control + C`
