### Brook Link:

```
brook://urlencode(SERVER PASSWORD)
```

SERVER can be:

* brook server, like: `1.2.3.4:5`, `domain.com:5`
* brook wsserver, like: `ws://1.2.3.4:5`, `ws://domain.com:5`, `wss://domain.com:443`

> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

### Example

* Brook Server: `1.2.3.4:5`
* Password: `password`

Link/QR:
`brook://1.2.3.4%3A5%20password`

### $ brook link/qr

```
$ brook link -s 1.2.3.4:5 -p password
$ brook link -s domain.com:5 -p password
$ brook link -s ws://1.2.3.4:5 -p password
$ brook link -s ws://domain.com:5 -p password
$ brook link -s wss://domain.com:443 -p password

$ brook qr -s 1.2.3.4:5 -p password
$ brook qr -s domain.com:5 -p password
$ brook qr -s ws://1.2.3.4:5 -p password
$ brook qr -s ws://domain.com:5 -p password
$ brook qr -s wss://domain.com:443 -p password
```