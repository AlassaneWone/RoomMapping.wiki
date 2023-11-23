# Bilan des implémentations individuelles d'US

***

## US n°5: Bonheure Antoine - Afficher les données du lidar dans un radar sur l'interface opérateur.

### 1. Analyse de la US individuelle

<details>

<ins>**Description**</ins>
En tant que opérateur je souhaite avoir une vue de ce que voit le lidar afin de visualiser l'environnement. Cette étape permet de mettre en graphique les données du lidar et d'avoir une vue sur ce qu'il y a autour. Les données ont 3 variables (degrés, distance, confiance) qui doivent être représenter dans une graphique à 360°, avec une distance de maximum 12 mètres et une palette de couleur pour représenté la confiance du lidar en ces données. Cette étape prend en compte qu'on a un exemple de données qui viennent du lidar. La connexion entre le lidar et l'interface ce fait dans une autre user stories. 


<ins>**Critères d'Acceptation**</ins>
- Accéder à la page du graphique
- Afficher le graphique ( le radar sans les points)
- Afficher un point sur le radar
- Afficher les points de l'exemple
- Afficher un à un les paquets de points. 

<ins>**Dépendances Techniques**</ins>

`Prérequis` :
- La découverte des données du lidar.

`Endpoints API` :
- Il y a pas d'appel car tout ce fait en local

`Impact sur la DB` :  
- Il y a pas d'impact car tout ce fait en local

`Librairies Utilisées` :
- python
- numpy
- tkinter
- tkinter.ttk
- mathplotlib
- json
- websocket  

<ins>**Apparence / Layout**</ins>

`Emplacement`

- Accès: Il sera disponible depuis le menu "Table de contrôle" dans l'onglet "Radar".
- Emplacement : La position du radar n'a pas encore été décidé. Pour le moment, le radar est au milieu de l'écran.


`Maquettes`

> Image maquette initial:
<img src="https://github.com/AlassaneWone/RoomMapping/assets/114523210/489109da-5d6a-4ad4-9a11-83b55d6c33d3" width="600" height="700">  

  
  
> Image maquette final:
<img src="https://github.com/AlassaneWone/RoomMapping/assets/114523210/8cec3829-8bdc-4327-b0d6-2e78c55b7e13" width="600" height="600">

<ins>**Découpage en taches**</ins>
- [x] Accéder à la page du graphique
- [x] Afficher le graphique ( le radar sans les points)
- [x] Afficher un point sur le radar
- [x] Afficher les points de l'exemple
- [x] Afficher un à un les paquets de points. 

</details>


### 2. Présentation de la US individuelle
![test](https://www.youtube.com/watch?v=qw_XHRJP-vc&ab_channel=CodeWorked)

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US n°11: Maxence Demaiffe

### 1. Analyse de la US individuelle


### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US n°13: Julien Claerhout - Donner la possibilité au client (propriétaire de terrain d'airsoft) de modifier une carte via l'application web

### 1. Analyse de la US individuelle

<details>

<ins>**Description**</ins>

En tant que propriétaire de terrain d'airsoft, je souhaite avoir la capacité de modifier et personnaliser les cartes de mon terrain via l'application web. Cette fonctionnalité permettra aux propriétaires de terrain d'airsoft de créer des scénarios uniques, d'ajouter des informations clés telles que l'emplacement des camps des équipes, des noms de zones spécifiques, des points de contrôle, et donc d'apporter des modifications pour optimiser l'expérience des joueurs.

<ins>**Critères d'Acceptation**</ins>

- L'utilisateur peut se connecter à l'application web en utilisant ses identifiants de propriétaire.
- L'utilisateur a accès à une liste des cartes de son terrain existant dans l'application.
- L'utilisateur peut sélectionner une carte spécifique à modifier.
- L'interface de modification de carte offre des outils conviviaux pour ajouter, déplacer, ou supprimer des objets, des obstacles, des structures, des zones et des marqueurs.
- L'utilisateur peut ajouter des descriptions, des annotations et des notes aux modifications pour une meilleure compréhension.
- L'utilisateur peut ajouter des zones spécifiques et leur attribuer des noms (par exemple, "Zone A", "Camp de l'équipes rouges").
- Les propriétaires peuvent indiquer les emplacements des camps des équipes en ajoutant des icônes ou des repères spécifiques sur la carte.
- L'utilisateur peut nommer des points de contrôle, des zones de re spawn, des caches d'armes, etc., pour améliorer la planification du jeu.
- L'interface permet de choisir des couleurs, des icônes et des symboles pour personnaliser les éléments ajoutés à la carte.
- Les modifications sont automatiquement synchronisées avec la base de données

<ins>**Dépendances Techniques**</ins>

`Prérequis` :

L'application web "RoomMapping" doit être installée et opérationnelle.
Les propriétaires de terrain d'airsoft doivent avoir des comptes d'utilisateur spécifiques avec des rôles de propriétaire pour accéder à cette fonctionnalité.

`Endpoints API` :

* Récupérer les cartes existantes pour un terrain donné :  
> Endpoint : GET /terrain/{terrainId}/cartes  
> Description : Récupère la liste des cartes existantes pour un terrain d'airsoft spécifique.  

* Mettre à jour les détails d'une carte existante :  
> Endpoint : PUT /carte/{carteId}  
> Description : Permet de mettre à jour les détails d'une carte existante, y compris les noms de zones, les emplacements des camps, les points de contrôle, etc.  

`Table de la DB` :  

La base de données de "RoomMapping" est utilisée en mode écriture et lecture-écriture :

* Lorsque qu'aucune information n'existe pour une carte, les données rentrées sont simplement écrites dans la base de données pour créer la carte.

* Lorsque des informations ont déjà été entrées pour une carte, mais que la personnalisation est incomplète, la base de données est utilisée en lecture pour afficher les informations déjà enregistrées, puis en écriture pour ajouter les nouvelles informations entrées par le propriétaire de terrain.  

`Librairies Utilisées` :  

Utilisation de librairies de cartographie ou de dessin pour faciliter la modification des cartes, par exemple Leaflet ou OpenLayers.  

<ins>**Maquettes**</ins>  

</details>

### 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](#)

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US n° 15: Alassane Wone - Possibilité d’annoter une carte (texte, dessin)

<details>
<summary>Description et aspects techniques</summary>

### Description, intérêt et objectif

En tant que joueur d'airsoft, je souhaite avoir la capacité d'annoter et de dessiner sur les cartes des terrains afin de mieux communiquer avec mon équipe.

Cette fonctionnalité permettra aux joueurs de d'avoir à disposition un outils de dessin et d'insertion de texte des cartes préalablement créées.
Ils pourront dessiner et/ou écrire en différentes couleurs et tailles, effacer et afficher ou non les dessins/textes des autres joueurs.

### Critères d'Acceptation

- L'utilisateur peut choisir une couleur d'annotation.
- L'utilisateur peut choisir la taille d'écriture ou de dessin.
- L'utilisateur peut dessiner sur une carte.
- L'utilisateur peut écrire sur une carte.
- L'utilisateur peut effacer ses annotations.
- L'utilisateur peut afficher/cacher les annotations des autres joueurs.

### Dépendances Techniques

`Prérequis` :

- L'utilisateur doit appartenir à un groupe de partie.
- L'utilisateur avoir accès à la carte.


`Endpoints API` :

- Récupérer la carte d'un terrain donné :

> Endpoint : GET /carte/{carteId}
> 
> 
> Description : Récupère une carte spécifique d'un terrain d'airsoft spécifique.
> 
- Mettre à jour les nouvelles annotations de l'utilisateur et des autres joueurs de son équipe :

> Endpoint : PUT /carte/{carteId}
> 
> 
> Description : Permet de mettre à jour les annotations sur la carte , y compris des autres joueurs.

<ins>**Maquettes**</ins>  

(inséré une maquette ici)

</details>

### 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](#)

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso Euan Cockburn

### 1. Analyse de la US individuelle
# Description, interet et objectif
Une fois que le client aura upload une carte sur le backend il devra pouvoir le mettre a disposition de ses joueurs.
Pour ce faire il aura la possibilite de rendre chacune de ses cartes accessible en les liants a un QRCode qu'il pourra
distribuer a ses joueurs ou l'imprimer pour l'afficher dans son terrain.

L'interet de rendre les cartes accesbible via un QRCode au lieu d'une application dedier est que cela les rends plus facile
d'acces vu que tout smartphones moderne ont un navigateur installer dessus. Cela veut dire que les joueurs ne doivent pas
s'embeter a telecharger une appli et peuvent plus vite etre pret a jouer. Un obstacle en moins a l'utilisation fera
en sorte que plus de joueurs l'utilise.

Sur la page liste de carte, chaque carte a un bouton menu, une des options de ce menu est "Publier". En cliquant 
dessus l'utilisateurs aura acces a un dialogue qui lui permettra de parametrer la publication de la carte (ecrire us pour
, map statique/dynamique/groupe etc). A la fin de ce dialogue il pourra valider la publication. Par la suite, l'option
publier sera remplacer par "option publication". Cette option lui permettra de consulter le qrcode, le telecharger et
mettre cette carte hors-ligne.



### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso Justin Hespel Louis

### 1. Analyse de la US individuelle
<details>

<ins>**Description**</ins>

Créer des matchs et attribuer des id de session de cartes interractives pour chaque équipe participante

En tant que propriétaire d'un terrain d'airsoft, je souhaite pouvoir créer des matchs et attribuer des id de session de cartes interractives pour chaque équipe participante afin de pouvoir organiser des matchs d'airsoft et
que chaque équipe aie accès à une carte interactive du terrain.

L'intéret est de pouvoir organiser des matchs d'airsoft et que chaque équipe aie accès à une carte interactive du terrain afin de préparer leurs stratégies.


<ins>**Critères d'Acceptation**</ins>
- Accéder au menu de création de matchs
- Remplir les informations du match et les équipes participantes
- Soumettre le formulaire
- Afficher à l'utilisateur si le match a bien été créé
- Afficher une erreur si le match n'a pas pu être créé

<ins>**Dépendances Techniques**</ins>

`Prérequis` :
- L'utilisateur doit être authentifié
- L'utilisateur doit posséder une carte du terrain dans la db

`Endpoints API` :
- Post 'api/game/'

`Impact sur la DB` :
- Une requete Post lors de la création d'un match

<ins>**Apparence / Layout**</ins>

`Emplacement`

- Accès: Il sera accessible depuis le menu Matchs
- Emplacement : Il sera situé dans un popup


</details>

### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  