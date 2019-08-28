The *gsoc2* system's IP address is: 140.211.168.111 

Source code and GitHub repo is at _/home/debian/pgperffarm/_


Nginx is the web server and the Django application runs using Gunicorn. The website and the API are hosted on separate ports, using separate folders and configuration files. Gunicorn is configured in a systemd file and starts automatically after reboot.


Configuration files are in _/etc/nginx/sites-available_

Gunicorn is configured at _/etc/systemd/system/gunicorn.service_

Use `systemctl daemon-reload` to reload new configurations.


As root (or use sudo):

```sh
services nginx start
systemctl start gunicorn
```