These things are new in (R)?ex Version 0.37. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

# General

* Eclipse Plugin for Rex

With this plugin it is possible to call Rex tasks from within Eclipse. See https://github.com/krimdomu/eclipse-rex-plugin for more information.

* Manipulate BIND DNS

You can use thise module by installing it via _rexify_.

```
# From within a project
bash# rexify --use=Rex::DNS:Bind

# To create a new project
bash# rexify mynewproject --use=Rex::DNS::Bind
```

```perl
set dns => {
      server => "127.0.0.1",
      key_name => "mysuperkey",
      key => "/foobar==",
};
  
task sometask => sub {
    Rex::DNS::Bind::add_record(
      domain => "rexify.org",
      host   => "foobar01",
      data   => "127.0.0.4",
    );
        
    Rex::DNS::Bind::delete_record(
      domain => "rexify.org",
      host   => "foobar01",
      type   => "A",
    );
        
    my @entries = Rex::DNS::Bind::list_entries(domain => "rexify.org");
    print Dumper(\@entries);
};
```

See http://modules.rexify.org/module/Rex::DNS::Bind for the API documentation.

* run_taks now accepts additional parameters for tasks (will overwrite console parameter)

```perl
task "taskone", sub {
   run_task "tasktwo", on => "foo", params => { key1 => "value1", key2 => "value2" };
};

task "tasktwo", sub {
   my $param = shift;
   print Dumper($param);
};
```

* Code changes for better extendability of core functions.
  * Hardware Module is now plugable
  * Virtualization Module detection is now plugable
  * Box Module is now plugable
  * Package Module is now plugable
  * Service Module is now plugable

* Fixed a _zypper ref_ call on SuSE systems for unsigned repositories.