# User Management in Proxmox Virtual Enviroment

## Introduction to Proxmox

Proxmox Virtual Enviroment (PVE) is a fully featured open source virtualization platform capable of running both Kernel-based Virtual Machine (KVM) and Linux Containers (LXC). It is based on the Linux kernel and the Debian distribution. In this document I will summarize how one manages privilges for groups and users as well as the diffrent ways to access resources on the system.

### Credits

This entire document is based on Chapter 14 of the PVE Admin Giude version 9.2.4 uploaded on the forth of August 2026 and written by Proxmox Server Solutions GmbH

## User Mangement

PVE uses role-based premission managemet for everything allowing diffrent users access depending on their roles. Every user is also associated with a authentication realm as described later in this document.

### Users

In PVE most user attributes is stored in `/etc/pve/user.cfg`, for security resons passwords are not stored there as they are stored in the authentication realm the user is associated with. As such users are internally identified as `<userid>@<realm>`. The attributes stored in `user.cfg` are:

+ First name
+ Last name
+ E-mail address
+ Group membership
+ (Optional) Expiration date
+ (Optional) Comment or note
+ Enabled/disabled
+ (Optional) 2FA keys

Warning: If the user is disabled or the expiration date is in the past that user is unable to log in or start new tasks, however any task started before are not terminated automatically.

#### System Administrator/Root

There is always a system administrator user designated `root@pam` whose attributes can be changed but it can't be deleted. The email address assinged to this user is the one that system mails are sent to.

Note: This user has full access to all parts of the system and as such one needs to be careful who gets access to it.

### Groups

A user can be a member of several groups, which are the preferred way of managing premissions as several users can be in the same group allowing for simple adding and removing of users. One should always grant premissions to groups rather then individual users.

### Resource Pools

As managing premissions on a per resource basis can be time consuming resource pools can be used to manage a number of resources at a time. Every resource pool contains any number of virtual machines, containers and/or storage devices. They can be used in tandem with groups, allowing members of a group to manage sets of VMs

### Authentication Realms

As users are assosiated with a authentication realm to store passwords, those realms need to be configured in `/etc/pve/domains.cfg`. The realms available are:

+ Linux PAM Standard Authentication
+ Proxmox VE Authentication Server
+ LDAP
+ Microsoft Actie Directory
+ OpenID connect

Each of the realms have their own featurs and drawbacks which are explaind in each of their chapters.

#### Linux PAM

Linux PAM Standard Authentication is the realm that corresponds to host system users, meaning that a user can only log in on nodes that user exists on. This realm is a defualt realm that cannot be removed and is designated as `@pam`

Passwords are changed either from the GUI or from the `/access/password` API endpoint per node. It can also be configured to require two-factor authentication and/or whether it is the defualt realm.

#### Proxmox VE Authentication Server

This realm is a completly integrated Unix-like password store that stores SHA-256 hashed passwords in `/etc/pve/priv/shadow.cfg`. As with Linux PAM, the only configuration options are if it requires two-factor authentication and if it is the defualt realm

As it is entierly intergratad in PVE it is necessary to add a password when a user is created.

#### LDAP

You can use an external LDAP (Lightweight Directory Access Protocol) server, eg. OpenLDAP. In a LDAP realm users are searched for using a *Base domain name* (`base_dn`) and the username in the *User Attribute Name* (`user_attr`) field.

A server as well as a optional fallback server can be configured, and connection can be encrypted via SSL. Filters can be set to limit the scope of the realm to specific directories and groups.

The main configuration options a LDAP server realm needs are

+ Realm (realm): The identifier for PVE users
+ Base domain name (base_dn): The directory where users are searched in
+ Server (server1): The address to the LDAP-server
+ Fallback server (server2): A optional address to a fallback if the primary server is unreachable
+ Port (port): The port the LDAP server listens on

Note: A user needs to exist on the LDAP- and PVE-server as corresponding users, this can be automated using syncing.

#### Microsoft Active Directory (AD)

Microsoft AD needs a server address and authentication domain specfied and in the deafault configuration of AD also requires a *Bind User* (`bind_dn`) to authenticate with the AD-server. The Bind User has its password stored in `/etc/pve/priv/realm/<realmname>.pw` (eg. `/etc/pve/priv/realm/microsoftad.pw`). As with LDAP users can be added automaticly via sync operations.

The main configuration options are the same as with LDAP.

Note: As Microsoft AD normally has case insensitive usernames one can replicate that behavior for this realm by disabling the deafault case-sensitive option by editing the realm in the web UI.

#### Syncing LDAP-Based Realms

As manually adding each user in both the LDAP-based realm and PVE is tedious one can carry out a sync operation in PVE to only have to add them on the realm. In order to carry out such an operation one can go to the `Authentication` panel of the GUI or by running the following command:

~~~bash

pveum realm sync <realm>

~~~

##### Sync Options

The configuration options for syncing are found in the `Sync options` of the Add/Edit window of the `Authentication` panel. The main options for deciding what is synced are as follows:

+ `Bind User (bind_dn)`: Refers to the LDAP account used to query users and groups
+ Groupname attribute `(group_name_attr)`: This represents the users groups. Character limitions of `user.cfg` are still respected and synced groups get the `-$realm` sufix to avoid conflicts.
+ `Email attribute`: If the LDAP server specifies user email address.
+ `User Filter (filter)`: For filtering optitions that target specific users
+ `Group Filter (group_filter)`: For filtering optitions that target specific groups

One can also configure the behavior of the sync operation itself. This can be done either as parameters before the sync or via defaults with the realm optition `sync-defaults-options`. The main options for syncing are:

+ `Scope (scope)`: The scope of the sync, can be `users`, `groups` or `both`
+ `Enable new (enable-new)`: If `true` newly synced users are enabled, deafualt is `true`
+ `Remove Vanished (remove-vanished)`: A list of options that determine whether or not they are removed when they are not returned form the sync response. the options are:
  + `ACL (acl)`: Remove ACLs of users and groups that are not returnd in the sync response, usally used alongside `Entry`.
  + `Entry (entry)`: Removes enstries (e.g. users and groups) when not returnd in the sync response.
  + `Properties (properties)` Removes properties of entries when a user did not contain them in a sync response, including properties never set by a sync. Exeptions are tokens and the enable flag, they are always retained.
+ `Preview (dry-run)`: No data is written to the config if one only wants to see what would get synced to `user.cfg`.
