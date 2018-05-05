Brook transparent proxy based on [Linux tproxy](https://www.kernel.org/doc/Documentation/networking/tproxy.txt)

### First of all

1. You already have a Brook server, `$ brook server...`
2. You have a Linux box

### On Linux box:

#### 1. Enable forward

```
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

#### 2. Route table

```
sudo ip rule add fwmark 1 lookup 100
sudo ip route add local 0.0.0.0/0 dev lo table 100
```

#### 3. iptables

```
sudo iptables -t mangle -F
sudo iptables -t mangle -X
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT

sudo iptables -t mangle -N BROOK

sudo iptables -t mangle -A BROOK -d 0.0.0.0/8 -j RETURN
sudo iptables -t mangle -A BROOK -d 10.0.0.0/8 -j RETURN
sudo iptables -t mangle -A BROOK -d 127.0.0.0/8 -j RETURN
sudo iptables -t mangle -A BROOK -d 169.254.0.0/16 -j RETURN
sudo iptables -t mangle -A BROOK -d 172.16.0.0/12 -j RETURN
sudo iptables -t mangle -A BROOK -d 192.168.0.0/16 -j RETURN
sudo iptables -t mangle -A BROOK -d 224.0.0.0/4 -j RETURN
sudo iptables -t mangle -A BROOK -d 240.0.0.0/4 -j RETURN
sudo iptables -t mangle -A BROOK -d BROOK_SERVER_IP -j RETURN

sudo iptables -t mangle -A BROOK -j MARK --set-mark 1
sudo iptables -t mangle -A BROOK -j ACCEPT

sudo iptables -t mangle -A PREROUTING -p tcp -m socket -j BROOK
sudo iptables -t mangle -A PREROUTING -p tcp -j TPROXY --tproxy-mark 0x1/0x1 --on-port 1080

sudo iptables -t mangle -A PREROUTING -p udp -m socket -j BROOK
sudo iptables -t mangle -A PREROUTING -p udp -j TPROXY --tproxy-mark 0x1/0x1 --on-port 1080
```

#### Run brook

```
sudo brook tproxy -l :1080 -s BROOK_SERVER_ADDRESS -p PASSWORD
```

> Replace BROOK_SERVER_IP, BROOK_SERVER_ADDRESS, PASSWORD with yours

### On your computer

* Set the gateway to your Linux box IP
* Set the DNS server to 8.8.8.8(or any other working DNS server)