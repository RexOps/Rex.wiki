These things are new in (R)?ex Version 0.43. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

If you want to test the beta version, you can use the stage repository at http://stage.rex.linux-files.org/ or checkout the 0.43 development branch.

# Common

#### Inventory Cache

If you want to cache the inventory and to use this cache for subsequent rex calls, you can use the _REX_CACHE_TYPE_ environment variable.

```bash
REX_CACHE_TYPE=YAML rex $task
```

This will create a folder ".cache" and creates one cache-file for each host. If you want to use a different folder you can set the environment variable _REX_CACHE_PATH_.

You can also set the cache type inside your _Rexfile_

```perl
# Rexfile

user "root";
password "...";
cache "YAML";
```

It is also possible to create custom cache classes. For example if you want to save the inventory cache inside a datebase. Just take a look at the file _lib/Rex/Interface/Cache/YAML.pm_ to see how it is implemented.

#### Reporting of Changes

If you want to get a report of the changes Rex had done on your systems, you can use the new reporting feature.

Currently not every Rex function gets monitored by this feature. But all important ones are.
This feature will be extended with version 2 of rex.

To activate the reporting you can use the environment variable _REX_REPORT_TYPE_ or use the _reporting_ feature inside your _Rexfile_.

```bash
REX_REPORT_TYPE=YAML rex the-task
```

Or, within the _Rexfile_

```perl
# Rexfile
use Rex -feature => [qw/reporting/];
reporting "YAML";
```

The YAML report will be created inside the directory _report_. If you want to use a different directory you can set it with a special variable.

```perl
use Rex -feature => [qw/reporting/];
reporting "YAML";
$Rex::Report::YAML::REPORT_PATH="/an/other/path";
```

It is also possible to create custom reporting classes. Just take a look at: https://github.com/RexIO/rex-io-reports/blob/master/rex/lib/Rex/Report/RexIO.pm 

#### New cli commands to better integrate Rex into your Shell Scripts

With these commands it is easy to use Rex from within a shell script.

You can test these scripts by checking out the repository at: https://github.com/krimdomu/rex-shell-extension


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

* atomic uploads - #220

rex will now only upload a file if it really changes and it will upload the file into a temporary file and rename it after the upload.

* setting options for openssh connection mode

```perl
Rex::Config->set_openssh_opt(StrictHostKeyChecking => "no");
```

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

* yum operations are now silent by default - #214

* rexify command to use proxy settings - #213, #231 (ajaxhelios)

* added another Red Hat Enterprise flavor - #231 (ajaxhelios)

#### Bugfixes

* Support port with ranged hostnamed - #196

* bug in sync_up module if used in modules - #206

* Fix a typo in example code - #195 Boris Däppen

* Zero values in crontab fields - #189 Ferenc Erki

* zypper --no-gpg-checks option - #210