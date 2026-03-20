The networking section mainly covers:

- Use standard tools to verify network connectivity
- Identify and fix network connectivity issues
- Inspect network traffic to aid troubleshooting

# Verifying Network Connectivity

Standard tools to check network connectivity:

- ping
- telnet or netcat

# Fixing Connectivity Issues

Procedures and methodologies for  troubleshooting network connectivity:

1. Using previous standard tools to verify network connectivity
2. Verifying port reachability
3. Verify if the firewall is the reason
4. Check the network device
5. Check the nameserver

# Inspect Network Traffic

We can use Wireshark for capturing traffic, but we will be using tcpdump.

```sh
tcpdump -i eth0 -c 5 -w tcpdump.pcap
tcpdump -A -r tcpdump.pcap
```

