I/O channel:
1. Buffer cache area in memory
2. I/O channel is addressed
	1. Internal storage
	2. External storage (SAN)

Install htop and iotop

```sh
yum install epel-release -y # for htop
yum install htop iotop
```

- `/sys/block` contains directories for every device.
- `/sys/block/sda/queue/scheduler`
	- deadline: writes are cached as much as possible
	- cfq: Completely Fair Queueing 
	- noop: no operation

Setting noop (best for virtual machines):

```sh
echo noop > /sys/block/sda/queue/scheduler
```