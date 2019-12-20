### Run socks5 server

* Start socks5 server: `$ brook socks5 -l :9999 -i your_server_ip`
    * This will listen on TCP/UDP port 9999, your can choose other port
    * Or with auth `--username username --password password`
    * If you have firewall, ensure it allowed both TCP/UDP 9999 port.
    * **Don't forget to allow UDP port**
* Stop brook: press `Control + C`
