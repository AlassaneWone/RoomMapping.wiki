# Bilan des implémentations individuelles d'US

***

## US n°5: Bonheure Antoine

### 1. Analyse de la US individuelle


### 2. Présentation de la US individuelle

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
- L'utilisateur peut ajouter des descriptions, des annotations et des notes aux modifications pour une meilleure compréhension.=
- L'utilisateur peut ajouter des zones spécifiques et leur attribuer des noms (par exemple, "Zone A", "Camp de l'équipes rouges").
- Les propriétaires peuvent indiquer les emplacements des camps des équipes en ajoutant des icônes ou des repères spécifiques sur la carte.
- L'utilisateur peut nommer des points de contrôle, des zones de respawn, des caches d'armes, etc., pour améliorer la planification du jeu.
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

Les tables de la base de données sont conçues pour stocker des informations relatives aux cartes, aux propriétaires de terrain, aux objets de jeu, aux zones spécifiques, aux emplacements des camps, aux points de contrôle, aux marquages, ainsi qu'à l'historique des modifications apportées aux cartes.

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

## US perso INSERER_NOM

### 1. Analyse de la US individuelle


### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso INSERER_NOM

### 1. Analyse de la US individuelle


### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso INSERER_NOM

### 1. Analyse de la US individuelle


### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  
