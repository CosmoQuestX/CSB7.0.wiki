# Initial Setup
* Start apache with `sudo apachectl start`
* Install php by editing /etc/apache2/httpd.conf to uncomment `LoadModule php7_module libexec/apache2/libphp7.so`


Display (or not) Errors
* Edit `/etc/php.ini` and set `display_errors = On`