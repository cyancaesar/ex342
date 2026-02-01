## Pluggable Authentication Modules (PAM)

PAM configuration file:

- Where to apply
	- account: user related settings
	- auth: authentication related settings
	- password: updating passwords
	- session: access to different items during a session
- What to do
	- required
	- requisite
	- sufficient
	- optional
	- include
	- substack
	- `[value1=action value2=action]`

```sh
ld $(which login)
cd /etc/pam.d/
```

Inside `/etc/pam.d` every program has its PAM, if not, it will check `/etc/pam.d/other` which blocks everything.

```sh
# /etc/pam.d/other
#%PAM-1.0
auth     required       pam_deny.so
account  required       pam_deny.so
password required       pam_deny.so
session  required       pam_deny.so
```

```sh
# login
#%PAM-1.0
auth [user_unknown=ignore success=ok ignore=ignore default=bad] pam_securetty.so
auth       substack     system-auth
auth       include      postlogin
account    required     pam_nologin.so
account    include      system-auth
password   include      system-auth
# pam_selinux.so close should be the first session rule
session    required     pam_selinux.so close
session    required     pam_loginuid.so
session    optional     pam_console.so
# pam_selinux.so open should only be followed by sessions to be executed in the user context
session    required     pam_selinux.so open
session    required     pam_namespace.so
session    optional     pam_keyinit.so force revoke
session    include      system-auth
session    include      postlogin
-session   optional     pam_ck_connector.so
```

Quick experiment:
1. Remove the `tty3` line from `/etc/securetty`
2. Use CTRL + ALT + 3 or `chvt 3` to change the virtual terminal to 3
3. Login as root and view the output

It refuses to login as root because `/etc/pam.d/login` has the line:

```sh
auth [user_unknown=ignore success=ok ignore=ignore default=bad] pam_securetty.so
```

Which loads the module securetty and refuses to login as root, but you could login as a user and use `su` to change the user to root which will work.

To disable this behavior add that line to `/etc/pam.d/su`.

### Troubleshooting

- If no PAM module is found, the **other** module is used and blocks everything.
- `/var/log/secure` to monitor PAM blocking
- PAM is written by the **authconfig** utilities
- These mark all their changes in `/etc/sysconfig/authconfig`
- If manually messing up PAM, restore the original configuration using `authconfig --updateall`, it re-apply all settings in `/etc/sysconfig/authconfig`


Authentication:
- Login goes through PAM
- PAM modules are `pam_unix2.so`, `pam_sssd.so` and `pam_ldap.so`
- `pam_unix2` looks for `/etc/passwd` and `/etc/shadow`
- `pam_sssd` looks for sssd service `/etc/sssd/sssd.conf`
- `pam_ldap` either look `nslcd` or `nscd` service or `/etc/openldap/ldap.conf`

Fixing a problem for a user user1 that doesn't have a primary group:

```sh
vips # edit the passwd file and add the guid and exit
```

You should now find the user with the id command.

### LDAP and Remote Login

- The PAM module calls external authentication
	- pam_sss
	- pam_ldap
	- pam_krb5
- The authentication backends
	- sssd
	- nscd
	- nslcd

Lightweight Directory Access Protocol (LDAP)
- Identity store "it was created as an address book"
- Hierarchical
	- `example.com`
	- `dc=example,dc=com`
	- `cn=user`
	- `cn=server1`
- Replicated
- Working with LDAP in Red Hat environment, you will be using Identity, Policy, and Authentication (IPA)
- LDAP server and LDAP client using domain names because you will be using TLS
- Base DN

### Kerberos

- Kerberos ensures that passwords will never be transmitted over the network
- Three components are involved for this
	- KDC is the server that knows passwords for users and services
		- Users and services have a principal, name, and password
	- User
	- Service to which the user wants to authenticate.
		- Service password is stored in the keytab

Kerberos authentication:
1. User gets TGT which allows user to connect to services without re-entering a password
	1. TGT is obtained through login or using `kinit`
	2. TGT is sent by the KDC and it's encrypted with the user password
	3. If the user can decrypt it, login succeeds
2. User can authenticate to services
	1. Client send a request to the KDC using service ticket
	2. KDC sends back two service tickets.
		1. One encrypted with the user TGT one encrypted with the password for the service
	3. Client decrypts the version encrypted with the TGT and uses the decrypted ticket to encrypt a timestamp
	4. The client send the encrypted timestamp and the ticket encrypted with the service password to the service
	5. The service decrypts the service ticket, and uses it to decrypt the timestamp.
		1. If succeeds, and the timestamp is less than  2 minutes old, user is authenticated

Principal names:
- Users: `user@REALM`
	- `linda@EXAMPLE.COM`
- Services: `service/hostname@REALM`
	- `host/server1.example.com@EXAMPLE.COM`

### Analyzing LDAP and Troubleshooting

- `/etc/openldap/ldap.conf` is central config file
	- search base / base DN
- `ldapsearch -x -ZZ -LL '(uid=ldapuser)' cn homeDirectory`
- Check LDAP server port 389 is accessible
- Check security requirements
- Signed LDAP server certificate must be available in `/etc/openldap/cacerts`
	- Check it has been signed with `cacertdir_rehash`
- Check the search base

Kerberos Issues:
- Check time synchronization
- `kinit username` if it works, then could be PAM-related issue
- Check `default_realm` and `domain_realm` sections of `/etc/krb5.conf`
- Verify DNS SRV records exist for Kerberos
- Check `krb5_realm` and `krb5_server` settings in `/etc/sssd/sssd.conf`

Service Kerberos problems:
- Check `/etc/krb5.keytab` using `klist -k`
- Verify and check the KNVO column for the password version using `klist -ek`