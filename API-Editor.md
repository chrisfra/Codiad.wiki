## [codiad.editor](https://github.com/Codiad/Codiad/blob/master/components/editor/init.js#L27)

Composant editor pour Codiag.


***
Gère le cycle de vie des instances de l'éditeur.
***

## **Méthodes :**

* **getSettings**

Récupère les paramètres de l'éditeur dans le stockage local.

* **addInstance**

Créer une nouvelle instance de l'éditeur attaché à session donnée.

**Paramètres :**

<table>
    <tr>
        <td>Paramètres</td>
        <td>Type</td>
        <td>Détails</td>
    </tr>
    <tr>
        <td>session</td>
        <td>EditSession</td>
        <td>Session à utiliser pour une nouvelle instance Editor</td>
    </tr>
<table>

* **exterminate**

Supprime toutes les instances Editor et nettoie le DOM.

* **removeSession**

Détache les sessions EditSession de toutes les instances de l'éditeur en le remplaçant alors par replacementSession.

* **forEach**

Fonction de commodité à itérer sur les instances de l'éditeur.

**Paramètres :**

<table>
    <tr>
        <td>Paramètres</td>
        <td>Type</td>
        <td>Détails</td>
    </tr>
    <tr>
        <td>fn</td>
        <td>fonction</td>
        <td>Retour d'appel avec chaque membre comme argument</td>
    </tr>
<table>

* **getActive**

Obtenez l'instance de l'éditeur actuellement actif dans un multi-panneau d'administration qui correspondrait à l'éditeur de l'utilisateur qui est actuellement en train de travailler dessus.

* **setActive**
