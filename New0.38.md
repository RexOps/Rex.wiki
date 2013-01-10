These things are new in (R)?ex Version 0.38. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

# Common

* added possibility to use local files as templates for rexify command

```
bash# rexify MyProject --template=/mytemplates/foo.tpl
```

* Added _update_system_ command to update a complete system.

```perl
task "update_all", "server1", sub {
    update_package_db;
    update_system;
};
```

# Boxes

* new function to get a server group out of box names

```perl
group foo => get_box_group_for("machine1", "machine2", "machine3");
```

