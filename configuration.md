# Configuration

The server is hosted on [Digital Ocean](https://www.digitalocean.com/). 
Current hardware configuration can be summarized by

Image | Name | IP Address | Status | Memory | Disk | Region
------|------|------------|--------|--------|------|--------
ubuntu 14.04 x64|cgstudiomap|45.55.146.135|Active|4 GB|60 GB|nyc3

### How to make an update on the server
**The server pull code coming from the branch `master`. It should never use any other branch.**

to run an update on the server, please follow the next steps:

1. go to the folder of the project: `cd project/cgstudiomap/main`
2. refresh the branch: `git pull --prune`


### Settings
#### Proxyserver settings
Settings of the apache proxyserver as by default gevent_odoo send signals to port 8072.
``` sh
/etc/apache2/sites-available/000-default.conf 
<VirtualHost *:80>
        ServerAdmin             cgstudiomap@gmail.com
        ServerName              cgstudiomap.org
        ServerAlias             www.cgstudiomap.org

        ErrorLog                ${APACHE_LOG_DIR}/error.log
        CustomLog               ${APACHE_LOG_DIR}/access.log combined

        ProxyRequests           Off
        ProxyPreserveHost       On
        ProxyVia                On
        ProxyPass               / http://127.0.1.1:8072/
        ProxyPassReverse        / http://127.0.1.1:8072/

        RewriteEngine on
        RewriteCond %{SERVER_NAME} =cgstudiomap.org [OR]
        RewriteCond %{SERVER_NAME} =www.cgstudiomap.org
        RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,QSA,R=permanent]
</VirtualHost>
```

``` sh
/etc/apache2/sites-available/000-default-le-ssl.conf
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerAdmin             cgstudiomap@gmail.com
        ServerName              cgstudiomap.org
        ServerAlias             www.cgstudiomap.org

        ErrorLog                ${APACHE_LOG_DIR}/error.log
        CustomLog               ${APACHE_LOG_DIR}/access.log combined

        ProxyRequests           Off
        ProxyPreserveHost       On
        ProxyVia                On
        ProxyPass               / http://127.0.1.1:8072/
        ProxyPassReverse        / http://127.0.1.1:8072/

        SSLCertificateFile /etc/letsencrypt/live/www.cgstudiomap.org/cert.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/www.cgstudiomap.org/privkey.pem
        Include /etc/letsencrypt/options-ssl-apache.conf
        SSLCertificateChainFile /etc/letsencrypt/live/www.cgstudiomap.org/chain.pem
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
</IfModule>
```

``` sh
sudo crontab -l
# Renew the SSL certification:
# https://github.com/cgstudiomap/cgstudiomap/issues/809
# https://hostpresto.com/community/tutorials/how-to-secure-your-apache-using-certbot-ssl/
# The above command will run the installer script to renew the certificate at 1 AM,
# every Monday. If the script finds any certificate which is to be renewed within 30 days,
# installer will automatically renew them. We have used --quiet argument so that installer 
# will work in background and will not produce any error or warning.
* 1 * * 1 /etc/certbot-auto renew --quiet 
```
#### Database dump
A dump is performed everyday under the user postgres.
``` sh
postgres@cgstudiomap:~/backups$ crontab -l
# database dump everyday at 2:30. The back-ups override every week.
30 2 * * * /bin/bash /var/lib/postgresql/backups/backup_daily.sh
# database dump every Sunday at 2:00 am
0 2 * * 7 /bin/bash /var/lib/postgresql/backups/backup_weekly.sh
```
with
``` sh
postgres@cgstudiomap:~/backups$ more backup_*
::::::::::::::
backup_daily.sh
::::::::::::::
#!/usr/bin/env bash
# Daily dump of the database cgstudiomap
/usr/bin/pg_dump -F t -b -v -f "/var/lib/postgresql/backups/cgstudiomap.$(date +\%u).dump" cgstudiomap > /var/log/cgstudiomap/backups/cgstudiomap.$(date +\%u).log 2> /var/log/cgstudiomap/backups/cgstudiomap.$(date +\%u).errlog
::::::::::::::
backup_weekly.sh
::::::::::::::
#!/usr/bin/env bash
# Weekly dump of the database cgstudiomap
/usr/bin/pg_dump -F t -b -v -f "/var/lib/postgresql/backups/cgstudiomap.$(date +\%Y-\%U).dump" cgstudiomap > /var/log/cgstudiomap/backups/cgstudiomap.$(date +\%Y-\%U).log 2> /var/log/cgstudiomap/backups/cgstudiomap.$(date +\%Y-\%U).errlog
```
#### Server config files
The config files of the server are stored on a google drive:
* .openerp_serverrc: https://docs.google.com/document/d/1QMGExvxKkndl-F8M0GPHxTxAGzZh8ydsRSRvF5hsPF0
* odoo_server.cfg: https://docs.google.com/document/d/1u7vFN7hdPPH9vrPLMjOOv8MaT78DFpl9vGLm4Zv7Xzw

PS: send an email to cgstudiomap@gmail.com to have the permission to see the config files.

#### Server launch server
The server is launched in a detached screen session.
``` sh
screen -R odoo
cd ~/projects/cgstudiomap/main
python ./bin/gevent_odoo -c /home/cgstudiomap/odoo_server.cfg --unaccent --logfile="/home/cgstudiomap/file.$(date +%Y%m%d).log" -d cgstudiomap
```
`Ctrl A D` to exit the screen session.