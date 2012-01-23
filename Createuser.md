You can create users yours servers. 

`
use Rex::User;

user "root";
password "PASSWORD";

desc "create user";
task "create-user", "my.server.com", sub {
       create_user 'USER' => {
       home => '/home/USER',
       comment => 'USER Account',
       password => 'blahblah',
       ssh_key => 'ssh-rsa AAAAB3Nza.....',
    };
 };
`