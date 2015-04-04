Welcome to the GameAdminHelper wiki!

### Installation

-Install apache, php, and the php plugin for apache

-In /etc/httpd/conf/httpd.conf, paste<br>
`LoadModule php5_module modules/libphp5.so`<br>
at the end of the LoadModule section.

-In /etc/httpd/conf/httpd.conf, paste<br>
`Include conf/extra/php5_module.conf`<br>
at the end of the Include section.

-If you are using arch, in /etc/httpd/conf/httpd.conf replace<br>
`LoadModule mpm_event_module modules/mod_mpm_event.so`<br>
with<br>
`LoadModule mpm_prefork_module modules/mod_mpm_prefork.so`

-In /etc/php/php.ini, uncomment<br>
`extension=sockets.so`

## Setting up TF2 Server

Follow the relevant guide from valve:<br>
https://wiki.teamfortress.com/wiki/Windows_dedicated_server<br>
https://wiki.teamfortress.com/wiki/Linux_dedicated_server<br>

More info<br>
https://wiki.teamfortress.com/wiki/Dedicated_server_configuration