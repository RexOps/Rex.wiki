These things are new in (R)?ex Version 0.35. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

# General

* VirtualBox support for Rex::Commands::Virtualization

* Rex::Commands::Box

Functions to easily work with VirtualBox images.
```perl
 use Rex::Commands::Box;
 
 task "init", sub {
   
   my $param = shift;
   
   box {
      my ($box) = @_;
      $box->name($param->{name});
      $box->url($param->{url});
      $box->network(1 => {
         type => "nat",
      });
   
      # only works with network type = nat
      # if a key ssh is present, rex will use this to log into the vm
      # you need this if you run VirtualBox not on your local host.
      $box->forward_port(ssh => [2222 => 22]);
   
      $box->share_folder("myhome" => "/home/jan");
   
      $box->auth(
         user => "root",
         password => "box",
      );
  
      $box->setup(qw/install_webserver/);
   };
  
 };
 
 task "down", sub {
    
   my $param = shift;
 
   my $box = Rex::Commands::Box->new(name => $param->{name});
   $box->stop;
 };
  
 task "install_webserver", sub {
   install "apache2";
 };
```

* **auth for** now works with regular expresions.

```perl
 # Rexfile

 task foo => sub {
 };
 task example => sub {
 };
 task example2 => sub {
 };
   
  set auth for qr{^example\d$} =>
     user => "example",
     password => "foob4r";
```

* It is now possible to use the **repository** function for multiple distributions.

```perl
 task "add-repo", "server1", "server2", sub {
   repository add => myrepo => {
      Ubuntu => {
         url => "http://foo.bar/repo",
         distro => "precise",
         repository => "foo",
      },
      Debian => {
         url => "http://foo.bar/repo",
         distro => "squeeze",
         repository => "foo",
      },
      CentOS => {
         url => "http://foo.bar/repo",
      },
   };
 };
```
The Key that is used is the return value of **get_operating_system()**.

It is also possible to add a **after** hook like this:
```perl
 task "add-repo", "server1", "server2", sub {
   repository add => myrepo => {
      Ubuntu => {
         url => "http://foo.bar/repo",
         distro => "precise",
         repository => "foo",
         after => sub {
              # import gpg key
         },
      },
      Debian => {
         url => "http://foo.bar/repo",
         distro => "squeeze",
         repository => "foo",
         after => sub {
              # import gpg key
         },
      },
      CentOS => {
         url => "http://foo.bar/repo",
         after => sub {
              # import gpg key
         },
      },
   };
 };
```

* Fixed API usage of Rex

* Merged pull request #82

* Merged pull request #79
