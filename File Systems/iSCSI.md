# Setup Target

Install targetcli and enable its service:

```sh
dnf install -y targetcli
systemctl enable --now target
```

Create a backstore:

```sh
targetcli
backstore/block create lun0 /dev/sdc2
```

Create iSCSI target:

```sh
targetcli
iscsi/ create
```

Associate the iSCSI target with the backstore:

```sh
targetcli
iscsi/iqn.2003-01.org.linux-iscsi.name.x8664:sn.22222/tpg1/
luns/ create /backstore/block/lun0
```

# Setup Initiator

Install iSCSI client:

```sh
dnf install -y iscsi-initiator-utils
```

Start iSCSI service so the file `/etc/iscsi/initiatorname.iscsi` gets generated:

```sh
systemctl start iscsid
```

Grab the initiator name: `initiatorName=iqn.1994.05.com.redhat:e77777777`

What you need is to put the initiator name in the ACL of the target:

```sh
# in the target machine
targetcli
iscsi/iqn....../tpg1
acl/ create <initiator_name>
```

The target listens on port 3260, make sure the firewall is configured to allow traffics going to that port.

Discover targets with iscsiadm:

```sh
iscsiadm -m discovery -t sendtargets -p <target_ip>
```

Login to target:

```sh
iscsciadm -m node -T <target_iqn> -l
```

This logs in without any authentication, because no authentication is setup.

# Target Attributes and Authentication


Gather information about the target tpg:

```sh
targetcli
iscsi/iqn..../tpg1
get attribute
```

View authentication settings:

```sh
get auth
```

Enable authentication:

```sh
set attribute authentication=1
set auth userid=cyan
set auth password=secret
```

Go to the initiator iqn ACL and add authentication:

```sh
cd iscsi/iqn..../tpg1/acls/initiator_iqn/
set attribute authentication=1
set auth userid=cyan
set auth password=secret
```

# Troubleshooting

Consider the target first:
- Check the service is available `systemctl status target`
- Verify configuration
	- `iscsi/iqn.../tpg1/portal`
	- `iscsi/iqn.../tpg1/acls`
	- `get attribute authentication`
	- `get auth`

For the initiator side:
- Check the connectivity and firewall on port 3260
- `iscsciadm -m session` to check any active session
- Verify or remove
	- `iscsiadm -m discovery -t sendtargets -p <target_ip>:<port>`
	- `iscsiadm -m node -o delete`
- Check authentication
	- `/etc/iscsi/iscsid.conf`


Add the user id and password to the initiator configuration:

```sh
vi /etc/iscsi/iscsid.conf
# node.session.auth.authmethod = CHAP
# node.session.auth.username = cyan
# node.session.auth.password = secret
```

Connect again:

```sh
iscsiadm -m node -T iqn... -l
# it will show authorization error
# run again with `-d8` for verbose
```

Recreate the discovery by deleting the node:

```sh
iscsiadm -m node -o delete
iscsiadm -m discovery -t sendtargets -p <target_ip>
iscsiadm -m node -T <iqn> -p <target_ip> -l
```