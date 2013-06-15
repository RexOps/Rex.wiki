These things are new in (R)?ex Version 0.42. Download (R)?ex here: http://rexify.org/.

!!! 0.42 isn't released yet !!!

# Common

## Net::OpenSSH connection mode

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

