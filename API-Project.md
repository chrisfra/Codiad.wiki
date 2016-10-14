## Sommaire : 

Les projets sont les conteneurs de base pour tous les fichiers et dossiers et sont créés au niveau du répertoire de `l'espace de travail` de la racine. L'objet `projet` est utilisé pour interagir avec les projets sur le système.

## Méthodes : 

**init**

`project.init()`

Chargé au démarrage, appelle d'autres fonctions liées à des projets.

**load_current**

`project.load_current()`

Accède aux sessions utilisateurs et charge les projets actifs actuellement.

**open**

project.open({path})

Ouvre les projets basés sur le chemin (from workspace/).

**list**

project.list()

Ouvre le gestionnaire de projet et liste tous les projets.

**create**

project.create()

Ouvre la fenêtre "Nouveau projet" et gère les réponses.

**delete**

project.delete({name},{path})

Ouvre la fenêtre "Supprimer un projet" et gère les réponses.

**get_current**

project.get_current();

Retourne le projet actuellement ouvert.