Brook Link:
```
brook://urlencode(SERVER PASSWORD)
```

SERVER can be:

* brook server, like: `1.2.3.4:5`, `domain.com:5`
* brook wsserver, like: `ws://1.2.3.4:5`, `ws://domain.com:5`, `wss://domain.com:5`

> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

Example

* Brook Server: `1.2.3.4:5`
* Password: `password`

Link/QR:
`brook://1.2.3.4%3A5%20password`