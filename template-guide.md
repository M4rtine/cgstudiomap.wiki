Cette page décrit la philosphie des templates utilisées pour construire les pages de frontend de cgstudiomap

### Présentation
Les modules travaillant sur le frontend ont comme préfixe frontend.
frontend_base est le module ayant l'ensenble des templates pouvant servir à plusieurs pages.

Par convention, le nom du module décrit quelle page il construit.

### Structure d'un module frontend

* les templates sont sauvés dans le répertoire template
   * le nom du fichier est construit par rapport au bloc dans lequel les templates seront utilisées: `template_head` pour les templates qui sont dans le head de la page
* Si besoin, Les controleurs sont sauvés dans le répertoire `controllor` et importés dans le `__init__.py` du répertoire.
* Si besoin, Les models sont sauvés dans le répertoire `model` et importés dans le `__init__.p`y du répertoire
* Les fichiers `CSS` sont sauvés dans le répertoire `static/src/css` du module dans lequel il est utilisé. Ils devraient être sauvé dans le module `frontend_base` si le fichier est utilisé entre plusieurs modules.
* Les fichiers `js` sont sauvés dans le repertoire `static/src/js` du module dans lequel il est utilisé. Ils devraient être sauvé dans le module `frontend_base` si le fichier est utilisé entre plusieurs modules.

Les fichiers `__init__.py` de `controllor` et `models` sont importés dans le `__init__.py` du module.