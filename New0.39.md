These things are new in (R)?ex Version 0.39. Download (R)?ex here: http://rexify.org/.


# Common

* new feature flag **exit_status** 
  This will return a non zero value on exit of rex if a task failed.

```perl
use Rex -feature => qw/exit_status/;
```

* rexify command now supports private module servers.
  You can create a configuration file in $HOME/.rex/config.yml

```
module_server:
   search: http://modules.rexify.org/api/0.39/get/recipes
   recipes: http://modules.rexify.org/api/0.39/get/mod/%s
   dependencies: http://modules.rexify.org/api/0.39/get/dep/%s
   perl_dependencies: http://modules.rexify.org/api/0.39/get/perldep/%s
   username: user
   password: password
   realm: authentication-realm
```

It supports Basic Authentication. If you don't need authentication you can omit username, password and realm.

* added new function is_installed()
  This function checks if a packages is already installed on a system.

```perl
task "checkit", "server1", sub {
   if(is_installed("vim")) {
       say "vim is already installed.";
   }
};
```

* fixed bugs (see ChangeLog file)

# Many thanks to the Contributors of this version

* Daniel Baeurer
* Franky Van Liedekerke
* Naveed Massjouni
* Samuele Tognini

# New Modules

There are also some new cool modules on http://modules.rexify.org/. Many thanks to the Authors. 

* http://modules.rexify.org/module/Rex::Webserver::nginx
  A Module to manage your nginx webserver from Michel Kaeser 

* http://modules.rexify.org/pod/Rex::Database::MySQL/file/Replication.pm
  A module to create and manage MySQL Replication from Mike Tonks
