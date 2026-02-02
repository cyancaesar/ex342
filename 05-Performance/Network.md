Networking stack:
- NIC: access by drivers
- UNIX layer: found on `/proc/sys/net`
- IP stack: ipv4 or ipv6
- TCP/UDP traffic
	- bandwidth
	- throughput

Everything you can do on Linux for network optimization is under `/proc/sys/net`.

Disable IPv6 (default):

```sh
echo 1 > /proc/sys/net/ipv6/conf/default/disable_ipv6
echo 1 > /proc/sys/net/ipv6/conf/all/disable_ipv6
```

In IPv4 look for `tcp_mem`