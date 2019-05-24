The *gsoc2* system's ip address is: 140.211.168.111

nginx is the web server and a wsgi process needs to be started.

As root (or use sudo):

```sh
services nginx start
cd /var/www/web
uwsgi --ini uwsgi.ini --daemonize /var/log/uwsgi.log
```