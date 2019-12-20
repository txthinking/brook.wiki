Make sure your phone and computer are on the same network

1. [Computer] Install mitmproxy on your computer: https://docs.mitmproxy.org/stable/overview-installation/
2. [Mobile] Install Brook GUI Client on your mobile: https://github.com/txthinking/brook#download
3. [Computer] Start mitmproxy on your computer: `$ mitmproxy -m socks5` (:8080 will be used default)
4. [Mobile] Enable TCP-Only Mode on Brook: https://github.com/txthinking/brook/wiki/Mode-in-Brook-GUI-client
5. [Mobile] Choose `Socks5` and type mitmproxy proxy address: `Computer_IP:8080`, tap `Start`
6. [Mobile] Install mitmproxy certificates https://docs.mitmproxy.org/stable/concepts-certificates/
    This step may fail to connect, please try multiple times