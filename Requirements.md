1. Dependencies 

  sudo apt-get install git python-pip postgresql python-dev postgresql-server-dev-9.3 libldap2-dev
    libsasl2-dev libjpeg-dev libxml2-dev libxslt1-dev zlib1g-dev postfix libgeoip-dev

  _Note that python dependencies are automatically installed using the `eggs section` of `buildout.cfg`. file._

1. PostgreSQL 

* add a new user
  
  sudo -s
  
  su - postgres -c "createuser --superuser --createdb --username postgres --no-createrole -w odoo8dev"
* and change its password 
  
  su - postgres -c "psql -c \"ALTER USER odoo8dev WITH PASSWORD 'odoo'\""
  
  exit
  
  _this guide might help you to understand better the configuration of your server: http://www.theopensourcerer.com/2014/09/how-to-install-openerp-odoo-8-on-ubuntu-server-14-04-lts/_

* In order to user geolocation with postgres, postgis is required

  sudo apt-get install postgis

  _Issues can be experienced with installing postgis, this post mught help to fix it: http://stackoverflow.com/questions/18696078/postgresql-error-when-trying-to-create-an-extension_
  (For ubuntu 14.04. You might have to use a different version of postgres tho on your distribution)
  Extracted from the post:

  * echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" | sudo tee /etc/apt/sources.list.d/postgis.list
  * wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -
  * sudo apt-get update
  * sudo apt-get install postgresql-9.3 postgresql-9.3-postgis-2.1 postgresql-client-9.3
  * sudo -u postgres psql -c 'create extension postgis;'

#### 

 