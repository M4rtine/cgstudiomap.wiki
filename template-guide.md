Cette page décrit la philosphie des templates utilisées pour construire les pages de frontend de cgstudiomap

### Présentation
Le moteur de template utilisé par odoo, le framework de cgstudiomap, est QWeb: https://www.odoo.com/documentation/8.0/reference/qweb.html

Les principaux modules qui utilisent les templates sont les module qui interagissent sur le frontend.
Les modules travaillant sur le frontend ont comme préfixe frontend.
frontend_base est le module ayant l'ensenble des templates pouvant servir à plusieurs pages.

Par convention, le nom du module décrit quelle page il construit.

### fonctions de base

#### Création d'une template
Pour créer une template, il suffit de lui donner une id et un nom.
```xml
<template id='ma_template' name='Ma Template'>
</template>
```
L'id de la template permettra de l'appeler au niveau du controlleur mais aussi pour de l'[imbrication](https://github.com/cgstudiomap/cgstudiomap/wiki/template-guide#imbrication) ou de l'[héritage](https://github.com/cgstudiomap/cgstudiomap/wiki/template-guide#h%C3%A9ritage).
Le nom lui sera affiché dans le menu de customisation des templates dans la barre d'edition des templates (visible uniquement pour ceux qui ont les droits.)

### Structure d'un module frontend

* les templates sont sauvés dans le répertoire template
   * le nom du fichier est construit par rapport au bloc dans lequel les templates seront utilisées: `template_head` pour les templates qui sont dans le head de la page
* Si besoin, Les controleurs sont sauvés dans le répertoire `controllers` et importés dans le `__init__.py` du répertoire.
* Si besoin, Les models sont sauvés dans le répertoire `model` et importés dans le `__init__.p`y du répertoire
* Les fichiers `CSS` sont sauvés dans le répertoire `static/src/css` du module dans lequel il est utilisé. Ils devraient être sauvé dans le module `frontend_base` si le fichier est utilisé entre plusieurs modules.
* Les fichiers `js` sont sauvés dans le repertoire `static/src/js` du module dans lequel il est utilisé. Ils devraient être sauvé dans le module `frontend_base` si le fichier est utilisé entre plusieurs modules.

Les fichiers `__init__.py` de `controllers` et `models` sont importés dans le `__init__.py` du module.

### Utilisation des templates imbriquées
La structure des templates incite à utiliser l'imbrication et l'héritage.
* Imbrication veut dire qu'une template peut contenir d'autres templates et qu'une template peut être incluse dans une autre template.
* Héritage veut dire qu'une template peut prendre les propriétés d'une autre template pour ce les approprier et voir les modifier. Les modifications ne se faisant que dans la template héritante, pas dans la template mère.

#### Imbrication
Deux outils sont liés a l'imbrication:
* les call de template: `<t t-call="frontend_base.full_head"/>` permet d'appeller la template `full_head` du module `frontend_base`. Cela veut dire qu'à l'éxécution, le code présent dans `frontend_base.full_head` sera mis a la place de la ligne `<t t-call="frontend_base.full_head"/>`
* l'ajout dans la template appelée: si la template appélée a `<t t-raw="0"/>` alors il est possible de rajouter des lignes de code durant l'appel même. 
Par exemple:  
``` xml
<!--Permet d'ajouter le fichier style.css dans la template frontend_base.full_head-->
<t t-call="frontend_base.full_head">
    <link rel="stylesheet" href="/current_module/static/src/css/style.css" type="text/css"/>
</t>
```
Plusieurs lignes de code peuvent être ajouter de cette facon.
La ligne `<t t-raw="0"/>` est changé en par les lignes présente entre les deux balises `<t>` avant que la template soit appelée.
Les lignes ajouter ne sont présente que pour cette appel, et ne sont pas distrubuées dans les autres appels de la template qui subit l'ajout.

Pour un exemple live, voir [frontend_homapage.template_body](https://github.com/cgstudiomap/cgstudiomap/blob/develop/main/local_modules/frontend_homepage/templates/template_body.xml) qui est la template principale de la page d'accueil.

#### Héritage
Grâce au moteur QWeb, il est possible de faire hériter une template d'une autre.
Cela voudra dire que la template héritant aura tout le code de la template mère. Les code de la template héritante sera éxecuté après que le code de la template parente soit importé.
Example:
```xml
<template id='template_mere' name='Template Mere'>
    <head>
        <title>cg Studio Map</title>
        <meta charset="utf-8" />
    </head>
</template>


<template id='template_fille' name='Template Fille' inherit_id='template_mere>
    <xpath expr='//title' position='after'>
        <link rel="stylesheet" href="/shared_web_theme/static/src/css/base.css" type="text/css"/>
    </xpath>
</template>
```
L'appel de la template `template_fille` donnera:
```html
<head>
    <title>cg Studio Map</title>
    <link rel="stylesheet" href="/shared_web_theme/static/src/css/base.css" type="text/css"/>
    <meta charset="utf-8" />
</head>
```

