QR Data Formart:
```
brook://urlencode(MODE SERVER PASSWORD)
brook://urlencode(MODE SERVER PASSWORD)
```
> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

MODE: `default` or `stream`

Example
* Mode: `default`
* Server: `1.2.3.4:5`
* Password: `password`

QR data is:
`brook://default%3A1.2.3.4%3A5%20password`