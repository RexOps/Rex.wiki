These things are new in (R)?ex Version 0.43. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

# Common

#### New cli commands to better integrate Rex into your Shell Scripts

With these commands it is easy to use Rex from within a shell script.

login to fe01.my.lan and execute uptime
```bash
#!/bin/bash
export REX_REMOTE_HOST="fe01.my.lan"
GROUPS=$(rex-run "id -Gn www-data")
for group in $GROUPS; do
    echo $group
done
```

login to fe01.my.lan
testing if /etc/sudoers is there
if not, install package and upload a template sudoers file
```bash
#!/bin/bash
export REX_REMOTE_HOST="fe01.my.lan"

if ! rex-test -f /etc/sudoers; then
   rex-install sudo
   rex-template files/sudoers.tpl | rex-upload "/etc/sudoers"
fi
```

#### Initial support for OpenWrt (Ferki)

In a limited way, Rex now supports OpenWrt.

#### Enhancements

* set temporary directory - #166

```perl
user "foo";
password "b4r";
tmp_dir "/home/foo/tmp";

task "mytask", "myserver", sub {
};
```

* if a given feature-flag isn't supported, Rex will now die(). - #177

* Rex now has an interface to support other shells than bash in a plugable way. (Gnouc) - #180

* Prefer ip command over ifconfig (ferki) - #194

* Turn "eval your Rexfile" into a debug message (aowi) - #186

#### Bugfixes

* Support port with ranged hostnamed - #196

* bug in sync_up module if used in modules - #206