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

> Open drawer and tap version 16 times to open mode page<br/>
> URL can't be changed for now

### Android GUI client

* `Global`

    All your request will go through the proxy.

* `White List`

    If request IP is in `the CIDR list url you entered` or app is in `the app list url you entered`, then it will be connected directly. Otherwise, it will go through the proxy.

* `Black List`
    
    If request IP is in `the CIDR list url you entered` or app is in `the app list url you entered`, then it will go through the proxy. Otherwise, it will be connected directly.

> Open drawer and tap version 16 times to open mode page.<br/>
> URL can't be changed for now<br/>
> Android client use 8.8.8.8 for all dns queries.<br/>

---

Here a some domain/CIDR/app list you can use https://github.com/txthinking/pac