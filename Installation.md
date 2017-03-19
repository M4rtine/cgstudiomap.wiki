The following guide assume you are under Ubuntu 14.04

* install postgresql

```sudo apt-get install postgresql```

* start postgres service

```sudo service postgresql start```

* install POSTGIS (for geo data)

```
sudo apt-get install -y postgis postgresql-9.3-postgis-2.1
Sudo service postgresql restart
```
* clone cgstudiomap repository

```git clone https://github.com/cgstudiomap/cgstudiomap```

* go to main directory of the project

```cd cgstudiomap/main```

* set up the postgresql odoo8dev user 

```createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo8dev```

> You might face the error message: 
> ```createuser: could not connect to database postgres: FATAL:  Peer authentication failed for user "postgres"```
> To solve it, see:
> * http://stackoverflow.com/questions/18664074/getting-error-peer-authentication-failed-for-user-postgres-when-trying-to-ge
> * http://askubuntu.com/questions/413585/postgres-password-authentication-fails

_Password has to be odoo for the user_

* odoo8dev needs to be superuser to set up properly the databases for odoo.

```ALTER USER odoo8dev WITH SUPERUSER```

* set up the database

```createdb {database_name}```

* Need to set up geolocation extensions:

```
sudo su - postgres
psql -d {database_name}
CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;
\q
exit
```

* set up a `.openerp_serverrc` file in your `$HOME`

```
[options]
admin_passwd = admin
db_password = odoo
```

* Start Odoo

```./bin/start_odoo --workers=0 -d {database_name} -u all```

* and connect to your local instance at `http://localhost:8069`
