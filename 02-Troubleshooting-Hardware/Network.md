### Device Naming

- The `biosdevname=1` kernel boot option is used to allow naming beyond `eth0` and `eth1`
	- The network driver is queries to figure out what type of device is used
	- eno1: `en`=Ethernet, o=onboard
	- ens1: s1=PCI slot 1 on PCI express
	- enp2s0: PCI 2, slot 0
	- etho: only used if nothing else could be found
- `/etc/udev/rules.d/80-net-name-slot.rules` takes care of default NetBIOS naming
- `/etc/udev/rules.d/70-persistent-net.rules` to create custom rules

Resolving naming conflicts:
- After loading the udev rules, the name in `/etc/sysconfig/network-scripts/ifcfg-*` is processed.
	- The script matches a network card to its HWADDR
	- Use DEVICE= to manually set (and override) the biosdevname name

Resolving configuration issues:
- Start in runtime
	- `ip addr show`
	- `ip route show`
	- `cat /etc/resolv.conf`
	- `dhclient`
- Analyze persistent configuration
	- `/etc/sysconfig/network-scripts/ifcfg*`
	- `nmcli conn show`

Let's say you're making a static IP through nmtui, the persistent configuration is written to `/etc/sysconfig/network-scripts/ifcfg-ens33`:

```toml
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens33
DEVICE=ens33
ONBOOT=yes
IPADDR=192.168.177.132
PREFIX=24
GATEWAY=192.168.177.2
DNS1=192.168.177.2
```

When using `dhclient` you will get a dynamic IP and the `BOOTPROTO` would be set to `dhcp`.

`ifconfig` the obsolete command doesn't show the secondary IP address.

If you directly modify the config files in `network-scripts`, use `nmcli conn reload` to make them effective.

If the network card is already active, `nmcli conn down eth0; nmcli con up eth0` to make changes effective.

### DNS Issues

- DNS is managed through NetworkManager and applied to `/etc/resolv.conf`
- If PEERDNS is set in config files, NetworkManager will manage DNS
- DNS problem can lead to very slow services
	- SSH `UseDNS` can be helpful, consider setting off if DNS is problematic

> [!HELP] Slow service?
> Remember when I was installing Oracle WebLogic server and it was taking too long to move to the next page? it was doing reverse naming lookup because `/etc/hosts` isn't configured well. 

### Connectivity Issues

- Ping a name to test DNS
- Ping the DNS server by IP address to test IP setup and routing
- Ping the local router if you have routing issues
- Ping another node on the same network to test direct connectivity issues

Pinging the network address:

```sh
ping -b 192.168.177.0
```

Stress test by measuring the packet loss%:

```sh
ping -f 192.168.177.2
ping -s 8192 -f 192.168.177.2
```

Fixing connectivity issues:

- Apply the fix to the runtime
	- `ip addr`
	- `ip route`
	- `/etc/resolv.conf`
- After verifying, write to the network configuration
	- `/etc/network/interfaces` on Ubuntu
	- `/etc/sysconfig/network-scripts` on Red Hat


Adding an IP

```sh
ip addr add dev ens33 10.0.0.1/24
```

Remove/add a route:

```sh
ip route del default via 192.168.177.2
ip route add default via 192.168.177.2
```

Add a DNS in runtime:

```sh
vim /etc/resolv.conf
# nameserver 8.8.8.8
```

Want to remove the runtime configuration?

```sh
systemctl restart NetworkManager
# or
nmcli conn down ens33 ; nmcli conn up ens33 # better with ';' for ssh sessions
```

### Network Traffic

- Wireshark a graphical interface for analyzing network traffic
- tcpdump a command line interface

```sh
tcpdump -i ens33
tcpdump -i ens33 -c 10
tcpdump -w dump.pcap
man packet-filter
```

```
Install vsftpd and use wireshark to capture the credentials that was sent by `lftp` client.
```

### Local Service Availability

netstat utility, which is not used anymore:

```sh
netstat -tulpen
# t: tcp
# u: udp
# l: listening
# p: protocol
# e: extend
# n: names
```

socket statistics:

```sh
ss -tuna
```

Query the open files for port 25:

```sh
lsof -i :25
```

Setting up unbound DNS resolver:

```sh
yum install -y unbound
vim /etc/unbound/unbound.conf
systemctl start unbound
```

It won't start because the port already open and used by dnsmasq:

```sh
ss -tuna # 53
netstat -tulpen # 1557/dnsmasq
lsof -i :53
vim /etc/services
ps fax | less
kill -9 1557
```

### Remote Service Availability

nmap is the way to go for analyzing networking

- `nmap -n 192.168.1.0/24`
- `nmap -sn 192.168.1.0/24`
- `nmap -sU 192.168.1.1` UDP scan

Netcat implemented as the `nc` or `ncat` command allows you to test accessing remote services.

Netcat can be configured in Listener mode:
- `nc -l 2345 -e /bin/bash`

### Firewalling

Linux firewalling happens in the kernel, which is offered by *netfilter*.

A utility or an interface to address firewalling is `iptables`.

iptables chain:
- INPUT chain
- OUTPUT chain
- FORWARD chain

- Red Hat offered the firewalld service
- SuSEfirewall on SuSE
- UFW on Ubuntu

Playing with iptables:

```sh
yum install iptables-services iptables-utils
iptables -L
iptables -F INPUT
iptables -F FORWARD
iptables -L

############

iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -A INPUT -s localhost -j ACCEPT
iptables -A OUTPUT -d localhost -j ACCEPT

#############

iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# iptables-save
iptables-save > /etc/sysconfig/iptables
```

### Troubleshooting Firewalld

- On firewalld, use `firewall-cmd --list-all-zones`
- `firewall-cmd --runtime-to-permanent` to convert runtime into permanent rules
- `iptables -L -t filter -n` to show current rules
- `iptables -j LOG` to have iptables log messages when a packet hits a rule

