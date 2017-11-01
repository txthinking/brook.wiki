QR Data Formart:
```
brook://urlencode(MODE SERVER PASSWORD)
brook://urlencode(MODE SERVER PASSWORD MUSIC)
```
> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

MODE: `default` or `stream`

e.g.
* Mode: default
* Server: `1.2.3.4:443`
* Password: `password`
* Music: No music

QR data is:
`brook://default%3A1.2.3.4%3A443%20password`