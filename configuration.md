# Configuration

The server is hosted on [Digital Ocean](https://www.digitalocean.com/). 
Current hardware configuration can be summarized by

Image | Name | IP Address | Status | Memory | Disk | Region
------|------|------------|--------|--------|------|--------
ubuntu 14.04 x64|cgstudiomap|45.55.146.135|Active|1 GB|30 GB|nyc3

### How to make an update on the server
**The server pull code coming from the branch `master`. It should never use any other branch.**

to run an update on the server, please follow the next steps:

1. stop the service odoo: `service odoo stop`
1. go to the folder of the project: `cd project/cgstudiomap/main`
2. refresh the branch: `git pull --prune`
3. Run the script to pull all the dependencies: `./install.sh`
4. Run update all to have all the code up-to-date: `./bin/upgrade_odoo --logfile=/home/cgstudiomap/updateall.log -d cgstudiomap`
5. restart the service: `service odoo start`

### Settings
#### Proxyserver settings
Settings of the apache proxyserver as by default gevent_odoo send signals to port 8072.
``` sh
file: /etc/apache2/sites-available/000-default.conf
<VirtualHost *:*>
	ProxyRequests 		Off
	ProxyPreserveHost	On
	ProxyVia		On
	ProxyPass		/ http://127.0.1.1:8072/
	ProxyPassReverse	/ http://127.0.1.1:8072/
</VirtualHost>
```

#### Database dump
A dump is performed everyday under the user postgres.
``` sh
# Daily dump of the database:
# the dump of the main database (cgstudiomap) is saved into
# the folder ~/backups of the user postgres
# into the file cgstudiomap.YYYY-MM-DD.dump
0 0 * * * pg_dump cgstudiomap > ~/backups/cgstudiomap.`date +%F`.dump
```

#### Server launch server
Command used to launch the process of the server:
``` sh
/home/cgstudiomap/virtualenvs/cgstudiomap/bin/python2 ./bin/gevent_odoo -c etc/odoo_server.cfg --unaccent --logfile=/home/cgstudiomap/file.20151203.log -d cgstudiomap
```