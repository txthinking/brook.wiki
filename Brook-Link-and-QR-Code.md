### Brook Link:

```
brook://urlencode(SERVER PASSWORD)
```

SERVER can be:

* brook server: `server_address:port`
* brook wsserver: `ws://wsserver_address:port`, `wss://wsserver_domain:port`

> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

### Example

* Brook Server: `1.2.3.4:5`
* Password: `password`

Link/QR:
`brook://1.2.3.4%3A5%20password`

### $ brook link/qr

```
$ brook link -s server_address:port -p password
$ brook link -s ws://wsserver_address:port -p password
$ brook link -s wss://wsserver_domain:port -p password

$ brook qr -s server_address:port -p password
$ brook qr -s ws://wsserver_address:port -p password
$ brook qr -s wss://wsserver_domain:port -p password
```