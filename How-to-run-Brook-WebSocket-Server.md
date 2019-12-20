### First of all

1. You must have a VPS or machine. [What is VPS?](https://www.google.com/search?q=-baidu%20vps)
1. Ensure you can ssh into your VPS. [What is SSH?](https://en.wikipedia.org/wiki/Secure_Shell)
1. SSH into your VPS.
1. Download `brook`: `$ wget [Brook Server]` (The file link can be found [here](https://github.com/txthinking/brook#download))
1. Make brook executable: `$ chmod +x brook`

### Run brook wsserver 

* Start brook: `$ ./brook wsserver -l :9999 -p password`
    * This will listen on TCP port 9999, your can choose other port
    * If you enabled soft firewall, ensure it allowed both TCP 9999 port.
    * If you have hard firewall, ensure it allowed both TCP 9999 port.

### Run brook wsserver with TLS

Make sure your domain name has been successfully resolved, 80 and 443 are open, brook will automatically issue certificate for you

* Start brook: `$ ./brook wsserver --domain yourdomain.com -p password`
    * This will listen on TCP port 80/443
    * If you enabled soft firewall, ensure it allowed both TCP 80/443 port.
    * If you have hard firewall, ensure it allowed both TCP 80/443 port.

If you change your domain's NS Server or other something, your must `$ rm -rf .letsencrypt` and restart brook wsserver