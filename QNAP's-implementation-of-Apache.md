## SSH Commands
Apache runs as a service on QNAP just like any other linux distro. It's just called Qthttpd instead of httpd or apache. The service script is in the init.d directory: `/etc/init.d/Qthttpd.sh`

You can use:

`/etc/init.d/Qthttpd.sh start`

`/etc/init.d/Qthttpd.sh stop`

`/etc/init.d/Qthttpd.sh restart`

Or, simply use the QTS GUI to do the same thing using the checkbox.

![HTTP Server](https://github.com/djzeratul/qnap-stuff/blob/master/images/http-server.png)