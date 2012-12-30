These things are new in (R)?ex Version 0.36. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

# General

* OpenNebula Support via Modules.

```perl
use strict;
use warnings;

use Rex::Commands::Cloud;
use Rex::Cloud::OpenNebula;
use Data::Dumper;

user "root";

cloud_service "OpenNebula";
cloud_auth "oneadmin", "opennebula";
cloud_region "http://172.16.120.131:2633/RPC2";

task "list-os", sub {
   print Dumper get_cloud_operating_systems;
};

task "create", sub {
   my $params = shift;
   my $vm = cloud_instance create => {
      image        => "template-1",
      name         => $params->{name},
   };

   print Dumper($vm);
};

task "start", sub {
   my $params = shift;
   cloud_instance start => $params->{name};
};

task "stop", sub {
   my $params = shift;
   cloud_instance stop => $params->{name};
};

task "terminate", sub {
   my $params = shift;
   cloud_instance terminate => $params->{name};
};

task "list", sub {
   print Dumper cloud_instance_list;
};
```

*  New function run_task

With this function you can run a specific task on a given host.

```perl

task "t1", sub {
   # do something
   run_task "t2", on => "192.168.7.3";
};

task "t2", sub {
    # do somthing
};

```