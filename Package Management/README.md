Package management section covers:
- Resolve package management dependency issues
- Recover a corrupted RPM database
- Identify and restore changed files

# Resolving Package Management Dependency Issues

dnf package manager refresher:

```sh
# Check for multiple versions
dnf list --showduplicates

# Show package dependencies
dnf deplist <package>

# Show packages installed defined file
dnf provides <file>

# Downgrade a package
dnf downgrade <package>
```

Version lock:

```sh
dnf install dnf-plugin-versionlock

dnf versionlock list

dnf versionlock add <package>

dnf versionlock delete <package>

dnf versionlock clear
```

When a package cannot be upgraded, take a look if its being version locked.

# Recovering a Corrupted RPM Database

Steps for recovering a corrupted RPM database:
1. Check for open files using `lsof` and clear RPM locks
2. Verify database with `/usr/lib/rpm/rpmdb_verify`
3. Backup the Package or the RPM directory before proceeding
4. Dump the backup Packages file and load a new one
	1. `/usr/lib/rpm/rpmdb_dump Packages.bak | /usr/lib/rpm/rpmdb_load Packages`
5. Verify database with `/usr/lib/rpm/rpmdb_verify`
6. Rebuild the database `rpm -vv --rebuilddb`

# Identify and Restore Changed Files

Package verification:

- `rpm -vA` to verify all packages
- `rpm -V <package>` to verify a package
- `rpm -qf <file>` determine file's package

Repairing RPM packages:

- `rpm --setperms` restore package's permissions
- `rpm --setugids` restore user/group

Reinstalling package as a last resort:

- `dns reinstall <package>`

