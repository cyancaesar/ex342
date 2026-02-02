Memory mainly is for:
- Loading applications
- Caching files

In memory you have a physical RAM, and for this physical part can be used for cache. Cache is a system that optimize the performance of the system. When most of the memory is allocated to cache that fine.

Another system is swap which is an emulated RAM on disk and it will be leverage by the kernel when the system ran out of memory.

Anonymous memory is a program memory.

View the current active/inactive information:

```sh
grep /proc/meminfo

# Active(file):      52980 kB "buff/cache in free"
# Active(anon):     292488 kB "used"
```

Observe swap space:

```sh
vmstat 2 5
```

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 2917488   4180 345436    0    0    25     5   57   70  0  0 100  0  0
 0  0      0 2917476   4180 345452    0    0     0     1  148  173  0  0 100  0  0
 0  0      0 2917588   4180 345452    0    0     0     0  145  167  0  0 100  0  0
 0  0      0 2917520   4180 345452    0    0     0     0  133  160  0  0 100  0  0
 0  0      0 2917520   4180 345452    0    0     0     0  131  162  0  0 100  0  0
```

No swap usage "swap in, swap out".

One item for memory optimization is huge pages, its a sysctl tunable:

```sh
sysctl -a | grep huge
```

The huge pages is a two megabyte memory page, and if a two megabyte is addressed in one page, you only need one entry in the memory table. If the default, 4kb, you need 500 entries.

Databases can benefit from huge pages.

```sh
echo "vm.nr.hugepages = 100" >> /etc/sysctl.conf
```