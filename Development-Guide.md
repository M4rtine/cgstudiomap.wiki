This page describe the way, once the server is [[installed|installation]], how to develop for cgstudiomap.

### Git

It is assumed that you know how to pull, commit and push your work, but here is a great tutorial if you are not familiar with the awesome tool git: http://onlywei.github.io/explain-git-with-d3/

The project has 3 main branches:
* [develop](https://github.com/cgstudiomap/cgstudiomap/tree/develop): The branch were works in progress live. The pull requests have to be done against this branch
* [release](https://github.com/cgstudiomap/cgstudiomap/tree/release): The branch were to approved code is. It lives here in waiting an update on the production server occurs.
* [master](https://github.com/cgstudiomap/cgstudiomap/tree/master): The branch that represents the state of the production server. This code is the code running on the website.

### Odoo scripts

_For more details on odoo:_
* _[odoo.com](https://www.odoo.com/) or [odoo on github](https://github.com/odoo)_
* _[Odoo Community Association](https://odoo-community.org/) and [OCA on github](https://github.com/OCA)_
* _[Great doc on Odoo API](http://odoo-new-api-guide-line.readthedocs.org/en/latest/index.html)_
* _[Odoo buildout recipe](https://github.com/anybox/anybox.recipe.odoo) from [Anybox](http://anybox.fr/). Great blog from these guys btw_

Here is the list of script we got for the project:
* [`install.sh`](https://github.com/cgstudiomap/cgstudiomap/blob/master/main/install.sh): Install all the dependency of the project. Used to initiate the project or to update it. The script creates the following scripts
* scripts in bin folder:
    * `start_odoo`: start the instance on the port 8069. Use `--help` for more details. Typically, for development, the command is used as `start_odoo --workers=0 -d {database_name} -u {module_to_update}`
    * `gevent_odoo`: start the instance with allowing internal chat. It then uses the port 8072 instead of the the typical 8069

### Development
When you want to develop something for the project:
1. `install.sh`
2. update your code
3. launch the instance with the new code using `start_odoo`. You don't really need `gevent_odoo` for local stuff.