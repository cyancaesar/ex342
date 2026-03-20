Application diagnostics covers these topics:

- Identify library dependencies for third-party software
- Identify if an application suffers from memory leaks
- Use standard tools to debug an application
- Identify and fix issues related to SELinux

# Identify Library Dependencies

- `ldd`: list shared library dependencies
- `ldconfig -p`: view the library cache

# Identify Memory Leaks

Valgrind:

```sh
valgrind --leak-check=full --show-leak-kinds=all --log-file=./memcheck.log ./memcheck
```

# Application Debugging

Commands that are circulated on this topic:
- ltrace
- strace

ltrace traces library calls, while strace traces syscalls.

# Identify and Fix SELinux Issues

Troubleshooting SELinux:

1. `tail /var/log/audit/audit.log`
2. `sealert -a /var/log/audit/audit.log`
3. `ausearch -m avc -ts recent`

