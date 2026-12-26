# Nextcloud on Rocky Linux with Active Directory (LDAP) Login

I installed **Nextcloud**, a self-hosted file sharing platform, on a Rocky Linux web server, then connected it to a **Windows Server Active Directory** domain through **LDAP** so employees sign in with the same username and password they already use on their Windows computers.

**Skills shown:** Linux web server administration (Apache, PHP, MariaDB, Redis), file ownership and permissions, SELinux, DNS, Active Directory integration over LDAP, testing with real domain accounts, documentation.

## Environment

| Item | Detail |
| --- | --- |
| Web server | Rocky Linux 8 virtual machine with Apache, PHP, and MariaDB (LAMP) |
| Application | Nextcloud, reached at `cloud.precisioneng.local` |
| Directory | Windows Server Active Directory, domain `precisioneng.local` |
| Client | Windows 11 workstation joined to the same domain |
| Lab setup | Virtual machines on a school lab platform; the domain and users are fictional training accounts |

## Architecture

```mermaid
flowchart LR
    W["Windows 11 workstation<br/>(domain user)"] -->|"HTTP to cloud.precisioneng.local"| N
    subgraph R["Rocky Linux server"]
        N["Apache + PHP<br/>Nextcloud"] --> D[("MariaDB<br/>nextcloud database")]
        N --> C["Redis"]
    end
    N -->|"LDAP queries"| A["Windows Server<br/>Active Directory<br/>precisioneng.local"]
```

## What I did

### Part 1: Install Nextcloud

1. **Installed the dependencies** on the existing Rocky Linux LAMP server, including the PHP packages Nextcloud needs and Redis.
2. **Configured an Apache virtual host** for the Nextcloud site.
3. **Downloaded and unpacked Nextcloud**, copied it into `/var/www/nextcloud`, and created its `data` directory.
4. **Set ownership** so the Apache user owns the application files (`chown -R apache:apache`), and verified it with `ls -la`.
5. **Changed SELinux to permissive** with `setenforce 0` and edited `/etc/selinux/config` so the setting survives a reboot, so the web installer could finish.
6. **Created the MariaDB database and user** for Nextcloud and granted the user access to only that database.
7. **Configured DNS** so the server is reached by name (`cloud.precisioneng.local`) instead of an IP address.
8. **Finished the web-based setup** from a Windows workstation and checked the **System** page for server details such as CPU, memory, and load.

### Part 2: Connect Nextcloud to Active Directory

1. **Raised the PHP memory limit** on the Rocky server and rebooted it.
2. **Enabled the LDAP user and group backend** app in Nextcloud.
3. **Entered the Active Directory connection details** from the Windows Server and tested the connection.
4. **Chose which users and groups** are allowed to sign in.
5. **Tested the integration** by signing in as the domain user George Stewart, and then as my own domain account.

## Screenshots

### Installation

Nextcloud files in place with Apache as the owner:

![Nextcloud files and ownership](screenshots/01-nextcloud-files-and-ownership.png)

SELinux set to permissive in `/etc/selinux/config`:

![SELinux config](screenshots/02-selinux-config.png)

Completed installation (dashboard):

![Nextcloud install complete](screenshots/03-nextcloud-install-complete.png)

System page showing OS, CPU, memory, and load:

![Nextcloud system info](screenshots/04-nextcloud-system-info.png)

### Active Directory login over LDAP

Signed in as the domain user George Stewart:

![LDAP login as George Stewart](screenshots/05-ldap-login-george-stewart.png)

Signed in as my own domain account:

![LDAP login as Cheyenne Lucy](screenshots/06-ldap-login-cheyenne-lucy.png)

## Why this matters

With LDAP, employees use one set of credentials for Windows and for Nextcloud, and IT creates, disables, and manages those accounts in one place (Active Directory) instead of keeping a separate user list in every application.

## What I would improve

- **Keep SELinux enforcing.** I set it to permissive to finish the lab quickly. In production I would leave it enforcing and set the correct file contexts and booleans for the web server and Nextcloud.
- **Add HTTPS** with a certificate, since the lab site runs over plain HTTP.
- **Use a read-only service account** for the LDAP bind, and connect with LDAPS so directory traffic is encrypted.
- **Add backups** of the Nextcloud data directory and the database.
