### What is Relay Server?

```
client <---> relay server <---> server
```

### Run brook relay server

* Start brook: `$ brook relay -l :9999 -r server_address:port`
    * This will listen on TCP/UDP port 9999, your can choose other port
* Stop brook: press `Control + C`
