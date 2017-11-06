### What is Relay Server?

```
client <---> relay server <---> server
```

### Run relay server

```
$ brook relay -l :9999 -r server_address:port
```

### Run multiple relay servers

```
$ brook relays \
    -l ":9999 server1_address:port" \
    -l ":8888 server2_address:port"
```