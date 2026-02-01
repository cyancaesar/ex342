In Linux kernel there is a strict separation which are the **kernel space** and **user space**.

Kernel space holds important system resource like ram and hardware resources that user space wants to access.

Application works with dependencies like libraries (glibc). Libraries must be available for the application.

Application can link to libraries statically or dynamically: 
- `ldd` is used to view what libraries are used for an application.

For an application wants to access system resources, it uses syscall which are exposed by the Linux kernel.
- `read()`
- `open()`
- `malloc()`

When getting trouble of application functioning, one way is to trace the application with `strace` utility which gives you an overview of the syscalls used by an application.

For tracing which libraries are loaded, we use `ltrace`.

*auditd* subsystem can be used to view which syscalls are issued by an application.

Memory leak that could be caused by applications where an application keeps claiming spaces without releasing it.


### Library Usage

Most applications are dynamically linked against libraries, which allows applications to be smaller in size and it isolate codes from the library.

Executables can be queries to find information about required libraries. The `DT_SONAME` field may be available in the library to identify name and version of the shared library.

Find the field:

```sh
objdump -p /lib64/libuser.so.1 | grep SONAME
```

The shared library has a symbolic link that matches `DT_SONAME` field `ls -l /lib64/libuser*`.

Finding Library Requirements:
- When a program starts, the runtime linker identifies shared libraries and maps them into the program's memory.
- Default linker is `ld-linux` provided by the glibc package.
- The linker uses the `DT_SONAME` in the application to find which version of the library to use and looks for them in the following order:
	- Directories specified in the `LD_LIBRARY_PATH` environment
	- /etc/ld.so.cache file (`ldconfig -p` to print a list of libraries)
	- The directories in the default library paths, which are included in the linker
		- `strings /lib64/ld-linux-x86-64.so.2 | grep '^/'`

Application Library use:
- `ldd` on any binary to list all shared library used by a binary
	- It displays `DT_SONAME`, followed by the path name of the library, as well as a memory address mapping.
	- Library with no `DT_SONAME` only show an absolute path to the library.

Troubleshoot library issues:
- Use `yum` to avoid library issues
- Problems may occur if program is installed with `--force` or `--nodeps`
- Problems should only occur on 3rd party packages
- "cannot open shared object file" error message indicates this is a library issues
- Use `ldd` on a binary to find a list of libraries that were not found
- Find package requirements using `rpm -q --requires | grep package`
- Find which RPM contains a specific library `yum whatprovides`
- After installing or removing libraries, run `ldconfig` command to update the runtime linker cache in `/etc/ld.so.cache`


A lab that removes  `libpcap` which nmap and Wireshark cannot start without it:

```sh
# wireshark: error while loading shared libraries: libpcap.so.1: cannot open shared object file: No such file or directory
ldd $(which wireshark)
yum provides */libpcap.so.1
yum reinstall libpcap
```

### Debugging

A procedure for debugging:
1. Start using `strace` to find which system calls are executed
	1. `strace -f` display information about child processes
	2. `strace -p <PID>`
	3. `strace -e <syscall>`

Lab:

```
# Cannot change the password of a user
# this is because 'i' attribute is set to /etc/shadow
# `lsattr /etc/shadow` `chattr -i /etc/shadow`
```

### Memory Leaks

- Memory leak occurs when a program keeps on claiming memory without returning it
	- Not a problem for short-living programs
	- Problematic with long-living programs

Find memory leaks with `valgrind --tool=memcheck ls`:
- `--leak-check=full` for more details on which function is leaking