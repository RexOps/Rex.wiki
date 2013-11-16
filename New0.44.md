These things are new in (R)?ex Version 0.44.

!!! This version isn't released yet !!! 

# Common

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

# Bugfixes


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