These things are new in (R)?ex Version 0.44.

# Common

* Docker support (experimental) - #278 - chenryn

* Format the output of say() - #155

```perl
sayformat '%h: %s';

task "test", sub {
   say "hello world";
};
```

Possible formating options:

* %D - Current date (yyyy-mm-dd HH:mm:ss)
* %h - the target host
* %p - the pid
* %s - the string to output


* userdefined columns for ps() command - #175 - dirkcjelli

```perl
task "ps", "server01", sub {
   my @list = grep { $_->{"ni"} == -5 } ps("command","ni");
};
```

* using tilde (~) sign for directories - #198 - Gnouc, Krimdomu

* SCM::Git, now uses cwd option of run() command, so it works also remote. - #211 - atrodo

* Box default pkg update - #217 - endyman

* run_batch() command to run batches on demand - #222 - jorisd

```perl
my @return = run_batch "batchname", on => "192.168.3.56";
```
* Allow "sed" function to work on multiple lines. - #227 - davidolrik, krimdomu

* Added bulk_install() method for packages installing - #229 - jorisd

* Enable bulk_install for Gentoo and OpenWrt - #231 - ferki

* Added some hooks at central points in rex, so that it is possible to control the behaviour of rex in some points.

For example:
```perl
use Rex::Hook;
use Data::Dumper;

register_function_hooks {
   before => {
      file => sub {
         print Dumper(\@_);
         print "before file\n";
         return;
      },
      create_user => sub {
         print "before create_user\n";
         die;
      },
   },
   after => {
      file => sub {
         print "after file\n";
      },
      create_user => sub {
         print "after create_user\n";
      },
   }
};
```

* added on_change hook for sync_up/sync_down - #232

```perl
sync_up "files/", "/remote/folder", {
   on_change => sub {
      my (@changed_files) = @_;
     # do something
   };
};
```

* Rex::Group::Lookup::Command - read hostnames from a command. - #233 - fanyeren

```perl
group "dbserver"   => lookup_command("cat ip.list | grep -v -E '^#'");
```

* Improve user and group management on OpenWrt - #242 - ferki

* Add kernel module (un)loading support for OpenWrt - #243 - ferki

* Add service status support for OpenWrt - #246 - ferki

* make ssh read buffer configurable (for Net::SSH2 connections) - #247
this will speedup the connection, but may break on older systems!

```perl
set rex_internals => {
   read_buffer_size => 2000,
};
```

* Add systemd service provider support for Gentoo - #250 - ferki

* Add systemd service provider support for Mageia - #282

* feature flag to deactivate path cleanup - #261

```perl
# Rexfile
use Rex -feature => ['no_path_cleanup'];

task prepare => sub {};
```

* feature flag to parse $HOME/.profile - #262

```perl
# Rexfile
use Rex -feature => ['source_profile'];

task prepare => sub {};
```

* Cloud::Amazon Check to make sure it is HASH before key look up - #263 - oneness

* autodie feature if run() fail - #265

```perl
# Rexfile
use Rex -feature => ['exec_autodie'];

task "prepare", sub {
   run "this-command-fails";
};
```

* added support for tcsh shell - #284


# Bugfixes

* Fix guestinfo for Gentoo - #236 - ferki

* get_host can't find aliases - #239, #240 - jorisd, ferki

* rsync get wrong user if using "auth for $task" - #252

* Flag existing feature sudo_without_sh as found - #253 - gittex

* Cleaned-Up Data module dependence - #254

* iptables arguments needs quote if they are whitespaced - #257 - jorisd

* add Pod encoding marker - #259 - sergeyromanov

* "needs" doesn't know how to call tasks from the main Rexfile - #260

* gathering alias network interfaces like eth0:0 - #264

* Cron: Jobs can be duplicated - #269 - jorisd

* FreeBSD: store netmask in dotted decimal format - #287 - andrejzverev

* Uninitialized value in OpenSSH.pm - #290 - samuelet




# Community Modules

* Rex::Ext::Crypt - Encrypt strings inside a Rexfile.

* Rex::Ext::Backup - A simple backup module
This module creates a backup of a file before rex changes it.

```perl
 include qw/Rex::Ext::Backup/;
   
 set backup_location => "backup/%h";
    
 task yourtask => sub {
    file "/etc/foo.conf", content => "new content\n";
 };
```

* Rex::Commands::Pstree - Module to run pstree - fanyeren

# Package Repository

This is the first release build with the new build system on build.rexify.org. Due to this fact some repository urls have changed.

Repository URLs changed for:

* Fedora
* Mageia
* OpenSuSE

Please see http://www.rexify.org/get/ for the new URLs.