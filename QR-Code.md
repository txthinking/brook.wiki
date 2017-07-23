QR Data Formart:
```
brook://urlencode(SERVER PASSWORD)
brook://urlencode(SERVER PASSWORD MUSIC)
```
> urlencode() is a virtual RFC3986 function that means encoding string which in the parentheses

e.g.
* Server: `1.2.3.4:443`
* Password: `password`
* Music: No music

QR data is:
`brook://1.2.3.4%3A443%20password`

e.g.
* Server: `1.2.3.4:443`
* Password: `password`
* Music: `http://domain.com/uri`

QR data is:
`brook://1.2.3.4%3A443%20password%20http%3A%2F%2Fdomain.com%2Furi`