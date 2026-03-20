Authentication issues mainly are:
- Identify and fix pluggable authentication module (PAM) issues
- Identify and fix LDAP and Kerberos identity management issues

# PAM

`nsswitch.conf` configuration file stores authentication configuration lookup.

In Red Hat 8, `authconfig` is being replaced by `authselect`.

`authselect`:
- Profile-based configuration
- Uses `nsswitch.conf` to populate configs

# LDAP and Kerberos

For Red Hat 8, `authconfig` isn't there and has been replaced by `authselect`.

`authselect` is more limited than `authconfig`, where it encourages to use profile instead of configuring.

`sssd` (System Security Services Daemon) is used to setup profiles for OpenLDAP and Kerberos.

```ini
[domain/default]
id_provider = ldap
autofs_provider = ldap
auth_provider = krb5
chpass_provider = ldap
ldap_uri = ldaps://ldap-server.internal:636
ldap_chpass_uri = ldaps://ldap-server.internal:636
ldap_search_base = dc=example,dc=com
ldap_id_use_start_tls = False
ldap_tls_cacertdir = /etc/openldap/certs
krb5_server = ldap-server.internal
krb5_realm = EXAMPLE.COM
```


Showing the current profile:

```sh
authselect current
```

Selecting a defined profile:

```sh
authselect select
```

Updating the current profile:

```sh
authselect apply-changes
```

For changing the configuration:

```sh
vi /etc/sssd/sssd.conf
```

After that, apply the changes `authselect apply-changes`.

