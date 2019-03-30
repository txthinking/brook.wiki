### MacOS/Windows GUI client

* `Global`
    
    All your requests will go through the proxy.

* `White List`
    
    If request domain is in `the domain list url you entered` or request IP is in `the CIDR list url you entered`, then it will be connected directly. Otherwise, it will go through the proxy.

* `Black List`

    If request domain is in `the domain list url you entered` or request IP is in `the CIDR list url you entered`, then it will go through the proxy. Otherwise, it will be connected directly.

* `PAC`
    
    Set with your own PAC URL, you control the rules.

* `Manual`
    
    Brook client just turns on proxy and does not change system proxy.

> Open drawer and tap version 16 times to open mode page.<br/>

### iOS GUI client

* `Global`
    
    All your request will go through the proxy.

* `White List`
    
    If request domain is in `the domain list url you entered` or request IP is in `the CIDR list url you entered`, then it will be connected directly. Otherwise, it will go through the proxy.

* `Black List`

    If request domain is in `the domain list url you entered` or request IP is in `the CIDR list url you entered`, then it will go through the proxy. Otherwise, it will be connected directly.

* `TCP-Only`

    Can work with [mitmproxy](https://github.com/mitmproxy/mitmproxy)

> Open drawer and tap version 16 times to open mode page<br/>
> List: https://github.com/txthinking/pac

### Android GUI client

* `Global`

    All your request will go through the proxy.

* `White List`

    If request IP is in `the CIDR list url you entered` or app is in `the app list url you entered`, then it will be connected directly. Otherwise, it will go through the proxy.

* `Black List`
    
    If request IP is in `the CIDR list url you entered` or app is in `the app list url you entered`, then it will go through the proxy. Otherwise, it will be connected directly.

* `TCP-Only`

    Can work with [mitmproxy](https://github.com/mitmproxy/mitmproxy)

> Open drawer and tap version 16 times to open mode page.<br/>
> List: https://github.com/txthinking/pac<br/>