# Authentication

The default configuration for PXE-Manager does not require authentication to use any functions, however this may not be desirable in all cases, so PXE-Mananger provides a number of options for authentication.

Enabling authentication is a matter of setting the `$config['authProvider']['name']` setting in your `config.local.php` file, and defining any AuthProvider-Specific config options.

# Permissions

AuthProviders ultimately tell the system what permissions the current user has, how they decide that is implementation dependant.

The valid permissions at the moment:

- view_images => The user can view images.
- edit_images => The user can create and edit images (Does not automatically grant view_images, which is also required in most cases)
- view_servers => The user can view servers.
- edit_servers => The user can create and edit servers (Does not automatically grant view_servers, which is also required in most cases)

You can define some default permissions that may be granted to un-authenticated users using the `$config['authProvider']['default']`  setting. This defines an array of regexs that are tested against the valid permissions to grant access.

For example, the default setting is to allow view-access to everything:
```php
	$config['authProvider']['default'] = ['view_(servers|images)'];
```

These default permissions are not currently enforced and may be ignored by AuthProviders. In future these will be used whenever the auth providers returns `False` for the `isAuthenticated()` check.

# Providers

There are a number of pre-bundled AuthProviders for a variety of use cases, or you can create your own by implementing the `AuthProvider` interface (And optionally `RouteProvider` and `DBChanger` interfaces if needed - check out the [source-code](https://github.com/ShaneMcC/PXE-Manager/tree/master/src/auth/providers) of the bundled providers for examples). 

## FullAuthProvider

This is the default, and provides all permissions to all users. This is equivilent to setting the default permissions to `['.*']`

## NullAuthProvider

This provider provides no permissions to anyone. This is equivilent to setting the default permissions to `[]`

## PasswordAuthProvider

This provider requires that you login with a simple password (no username) and grants various permissions based on the given password.

You can define what passwords and what permissions are granted using the `$config['PasswordAuthProvider']['passwords']` setting.

This is an array of password => [<permissions>] where <permissions> are regex entries, any permission name that matches an entry is granted.

As an example:
```php
	$config['PasswordAuthProvider']['passwords'] = ['admin123' => ['.*'],
	                                                'user123' => ['view_.*', 'edit_servers']
	                                               ];
```

"admin123" can do anything, but "user123" can only edit servers but not images.

These permissions are used *instead* of the default not in addition to so must include all the permissions you want the password to grant.


## LDAPAuthProvider

This providers grants permissions based on ldap login and groups.

There are a number of config settings to be aware of

Server to authenticate with:
```php
	$config['LDAPAuthProvider']['server'] = 'ldap.localhost.localdomain';
```
LDAP Bind User:
```php
	$config['LDAPAuthProvider']['binduser'] = 'CN=PXE Manager,OU=Applications,DC=localhost,DC=localdomain';
```
LDAP Bind Password:
```php
	$config['LDAPAuthProvider']['bindpass'] = 'SomePassword';
```
Base DN to check for users:
```php
	$config['LDAPAuthProvider']['basedn'] = 'OU=Users,DC=localhost,DC=localdomain';
```
Property to use for username (This will probably be 'sAMAccountName' for Active Directory, or 'uid' otherwise):
```php
	$config['LDAPAuthProvider']['usernameprop'] = 'uid';
```

Group permissions.
This is an array of Group => [<permissions>] where <permissions> are regex entries, any permission name that matches an entry is granted.

As an example below, "PXE Admin" can do anything, but "PXE User" can only edit servers but not images.

These permissions are used *instead* of the default not in addition to so must include all the permissions you want to grant.
```php
	$config['LDAPAuthProvider']['permissions'] = ['CN=PXE Admin,OU=Groups,DC=localhost,DC=localdomain' => ['.*'],
	                                              'CN=PXE User,OU=Groups,DC=localhost,DC=localdomain' => ['view_.*', 'edit_servers'],
	                                             ];
```

## UserPassAuthProvider

This provider provides a built-in user/password system with permission management. You can add users and grant them various permissions. The first user to login is granted all permissions.

This provider defines a number of extra permissions:

- view_users => The user can view users.
- edit_users => The user can create and edit users (Does not automatically grant view_users, which is also required in most cases)