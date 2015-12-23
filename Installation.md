* clone cgstudiomap repository

  git clone https://github.com/cgstudiomap/cgstudiomap

* go to main directory of the project

  cd cgstudiomap/main

* build of the environment

    ./install.sh

* set up the database

    createdb {database_name}

* set up the database

    ./upgrade.py -d {database_name}

* Start Odoo

    ./bin/start_odoo.sh -d {database_name}

* and connect to your local instance at:

    http://localhost:8069