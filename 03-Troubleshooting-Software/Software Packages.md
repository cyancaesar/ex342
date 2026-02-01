Dependency issues can still occur, in particular if multiple versions of a dependency are needed by different installed packages.

Commands to figure out package dependencies:
- `yum deplist <package>`: find dependencies
- `rpm -q --requires <package>`: what is required by a package
- `rpm -q --provides <package>`: shows which requirements package provides for other packages.

```sh
[root@trouble01 ~] rpm -qa
[root@trouble01 ~] yum deplist totem-nautilus
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
package: totem-nautilus.x86_64 1:3.26.2-1.el7
  dependency: libc.so.6(GLIBC_2.4)(64bit)
   provider: glibc.x86_64 2.17-326.el7_9.3
  dependency: libglib-2.0.so.0()(64bit)
   provider: glib2.x86_64 2.56.1-9.el7_9
  dependency: libgobject-2.0.so.0()(64bit)
   provider: glib2.x86_64 2.56.1-9.el7_9
  dependency: libgstpbutils-1.0.so.0()(64bit)
   provider: gstreamer1-plugins-base.x86_64 1.10.4-2.el7
  dependency: libgstreamer-1.0.so.0()(64bit)
   provider: gstreamer1.x86_64 1.10.4-2.el7
  dependency: libgtk-3.so.0()(64bit)
   provider: gtk3.x86_64 3.22.30-8.el7_9
  dependency: libnautilus-extension.so.1()(64bit)
   provider: nautilus-extensions.x86_64 3.26.3.1-7.el7
  dependency: libpthread.so.0()(64bit)
   provider: glibc.x86_64 2.17-326.el7_9.3
  dependency: rtld(GNU_HASH)
   provider: glibc.x86_64 2.17-326.el7_9.3
   provider: glibc.i686 2.17-326.el7_9.3
  dependency: totem(x86-64) = 1:3.26.2-1.el7
   provider: totem.x86_64 1:3.26.2-1.el7
```

## Managing Conflicts

- `yum list --showduplicates <package>`
- `yum downgrade` to downgrade a package to an earlier version.

`yum-plugin-versionlock` plugin is used to lock down a package to a specific version, which avoids updating it at any time.

- `yum versionlock list` lists all locked packages
- `yum versionlock add WILDCARD` lock packages that match WILDCARD
- `yum versionlock delete WILDCARD` deletes packages that match WILDCARD
- `yum versionlock clear` clears all package version locks

## Recovering Corrupted Package Database

- yum as well as RPM maintain a database of installed packages
- The database can get corrupted
- A database cleanup can fixes that

 Verify if there are any open files:

```sh
lsof | grep /var/lib/rpm
```

Get into the directory:

```sh
cd /var/lib/rpm
```

```sh
[root@trouble01 rpm] ls -lhstr
total 164M
8.0K -rw-r--r--. 1 root root 8.0K Jan 29 03:46 Triggername
736K -rw-r--r--. 1 root root 732K Jan 29 03:46 Requirename
 36K -rw-r--r--. 1 root root  36K Jan 29 03:46 Obsoletename
 16K -rw-r--r--. 1 root root  16K Jan 29 03:46 Conflictname
152M -rw-r--r--. 1 root root 152M Jan 29 03:46 Packages
 84K -rw-r--r--. 1 root root  84K Jan 29 03:46 Name
5.3M -rw-r--r--. 1 root root 5.3M Jan 29 03:46 Basenames
3.1M -rw-r--r--. 1 root root 3.1M Jan 29 03:46 Providename
 28K -rw-r--r--. 1 root root  28K Jan 29 03:46 Installtid
 32K -rw-r--r--. 1 root root  32K Jan 29 03:46 Group
1.5M -rw-r--r--. 1 root root 1.5M Jan 29 03:46 Dirnames
120K -rw-r--r--. 1 root root 120K Jan 29 03:46 Sigmd5
188K -rw-r--r--. 1 root root 184K Jan 29 03:46 Sha1header
1.3M -rw-r--r--. 1 root root 1.3M Jan 29 03:47 __db.003
 88K -rw-r--r--. 1 root root  88K Jan 29 03:47 __db.002
172K -rw-r--r--. 1 root root 304K Jan 29 03:47 __db.001
```

Create a backup:

```sh
tar czvf packages_db.tar.gz /var/lib/rpm
```

Remove the database lock files:

```sh
rm -f __db.00*
```

List the RPM utilities:

```sh
[root@trouble01 rpm] ls /usr/lib/rpm/ -l
total 132
drwxr-xr-x.  2 root root   105 Jan  2 19:07 fileattrs
-rwxr-xr-x.  1 root root   954 Aug  3  2017 gstreamer1.prov
-rwxr-xr-x.  1 root root    76 Nov  5  2013 javadoc.req
-rw-r--r--.  1 root root 38221 Nov 24  2021 macros
drwxr-xr-x.  2 root root    81 Jan 29 03:44 macros.d
-rwxr-xr-x.  1 root root  3762 Nov  5  2013 maven.prov
-rwxr-xr-x.  1 root root  7937 Nov  5  2013 maven.req
-rwxr-xr-x.  1 root root  3591 Nov  5  2013 osgi.prov
-rwxr-xr-x.  1 root root  3876 Nov  5  2013 osgi.req
drwxr-xr-x. 55 root root  4096 Nov 24  2021 platform
-rwxr-xr-x.  1 root root  7248 Jun 10  2014 postscriptdriver.prov
-rwxr-xr-x.  1 root root  1330 Nov 24  2021 rpm2cpio.sh
-rw-r--r--.  1 root root   296 Nov 24  2021 rpm.daily
lrwxrwxrwx.  1 root root    17 Jan 29 03:44 rpmdb_dump -> ../../bin/db_dump
lrwxrwxrwx.  1 root root    17 Jan 29 03:44 rpmdb_load -> ../../bin/db_load
-rwxr-xr-x.  1 root root  1467 Nov 24  2021 rpmdb_loadcvt
lrwxrwxrwx.  1 root root    20 Jan 29 03:44 rpmdb_recover -> ../../bin/db_recover
lrwxrwxrwx.  1 root root    17 Jan 29 03:44 rpmdb_stat -> ../../bin/db_stat
lrwxrwxrwx.  1 root root    20 Jan 29 03:44 rpmdb_upgrade -> ../../bin/db_upgrade
lrwxrwxrwx.  1 root root    19 Jan 29 03:44 rpmdb_verify -> ../../bin/db_verify
-rw-r--r--.  1 root root    61 Nov 24  2021 rpm.log
-rw-r--r--.  1 root root  9734 Nov 24  2021 rpmpopt-4.11.3
-rw-r--r--.  1 root root 15369 Nov 24  2021 rpmrc
-rw-r--r--.  1 root root   688 Nov 24  2021 rpm.supp
-rwxr-xr-x.  1 root root   929 Nov 24  2021 tgpg
```

Verify the packages database:

```sh
/usr/lib/rpm/rpmdb_verify Packages
# BDB5105 Verification of Packages succeeded.
```

Backup packages and dump and load packages:

```sh
mv Packages Packages.bak
/usr/lib/rpm/rpmdb_dump Packages.bak | /usr/lib/rpm/rpmdb_load Packages
```

Verify again:

```sh
/usr/lib/rpm/rpmdb_verify Packages
```

Rebuild the database indexes:

```sh
rpm -v --rebuilddb
```

## Changes Files

The RPM database keeps a checksum of installed packages that can be used to detect changes files.

- `rpm -Va` to verify all packages
- `rpm -V <package>` to verify a specific package
- `rpm --setperms <package>` to reset permissions on files installed from package

`rpm -Va` output:
- S: size
- M: Permission mode or file type
- 5: Contents
- L: Changes symbolic links
- U: User owner
- G: Group owner
- T: Modification time

Package verification with yum:
- `yum-plugin-verify` to verify a package
- `yum verify` shows more information
- `yum verify-rpm` shows information about changed configuration files

Undoing file changes:
- `yum reinstall` reinstall the package and replaces files with the original files
- rpm has a recovery options:
	- `rpm --setperms <package>` to reset permissions to how they originally were
	- `rpm --setguids <package>` to reset user and group ownership

### Detecting Changes /etc

```sh
cd /etc
for i in *; do rpm -qf $i >> /root/rpms; done
less /root/rpms
sed -i '/owned/d' /root/rpms
sort /root/rpms | uniq > /root/urpms
for i in $(cat /root/urpms); do rpm -V $i; done
ls -l /etc/shadow # 777
ls -l /etc/passwd # 777
rpm -qf /etc/passwd # setup-2.8.71-11.el7.noarch
rpm -qf /etc/shadow # setup-2.8.71-11.el7.noarch
rpm --setperms setup
```