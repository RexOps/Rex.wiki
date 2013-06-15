These things are new in (R)?ex Version 0.42. Download (R)?ex here: http://rexify.org/.

!!! 0.42 isn't released yet !!!

# Common

####  Net::OpenSSH connection mode - chenryn

As of this release it is possible to use Net::OpenSSH for the connection. With this it is possible to use also kerberos authentication and all features openssh has (like ProxyCommand, ...)

To use Net::OpenSSH you have to set the connection type in your Rexfile.

This fixes a long ago opened pull request #70.

Thanks to chenryn.

```perl
use Rex -feature => '0.42';

set connection => 'OpenSSH';

task 'yourtask', 'yourserver', sub {
   say run 'uptime';
};
```

#### File manipulation speed for sed - #123

This will now use perl -lnie for file manipulation so the contents of the file don't get transfered to the execution host first.

Thanks to liedekef

#### Custom user for sudo command

It is now possible to use custom users for the sudo command.

```perl
task "mytask", "server1", sub {
    sudo {
         user => "foo",
         command => "id",
    };
};
```

#### #133 - speed of delete_lines_matching function - liedekef



# Bugfixes

* #115 - fixed the most possible things (sudo_without_sh flag)
* #129 - removed an unnecessary opendir call - liedekef
* #135 #136 #137 - speed improvement for os detection - liedekef