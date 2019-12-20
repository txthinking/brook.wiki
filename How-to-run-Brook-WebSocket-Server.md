### Run brook wsserver 

* Start brook: `$ brook wsserver -l :9999 -p password`
    * This will listen on TCP port 9999, your can choose other port
    * If you enabled soft firewall, ensure it allowed both TCP 9999 port.
    * If you have hard firewall, ensure it allowed both TCP 9999 port.
* Stop brook: press `Control + C`

### Run brook wsserver with TLS

Make sure your domain name has been successfully resolved, 80 and 443 are open, brook will automatically issue certificate for you

* Start brook: `$ brook wsserver --domain yourdomain.com -p password`
    * This will listen on TCP port 80/443
    * If you enabled soft firewall, ensure it allowed both TCP 80/443 port.
    * If you have hard firewall, ensure it allowed both TCP 80/443 port.
* Stop brook: press `Control + C`

If you change your domain's NS Server or other something, your must `$ rm -rf .letsencrypt` and restart brook wsserver