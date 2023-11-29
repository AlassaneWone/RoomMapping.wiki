## US n°13: Julien Claerhout - Donner la possibilité au client (propriétaire de terrain d'airsoft) de modifier une carte via l'application web

### 1. Analyse de la US individuelle

<ins>**Description**</ins>

En tant que propriétaire de terrain d'airsoft, je souhaite avoir la capacité de modifier et de personnaliser les cartes de mon terrain via l'application web. Cette fonctionnalité permettra aux propriétaires de terrain d'airsoft de créer des scénarios uniques, d'ajouter des informations clé telles que l'emplacement des camps des équipes, des noms de zones spécifiques, des points de contrôle, et donc d'apporter des modifications pour optimiser l'expérience des joueurs.

<ins>**Critères d'Acceptation**</ins>

- L'utilisateur peut se connecter à l'application web en utilisant ses identifiants de propriétaire.
- L'utilisateur a accès à une liste des cartes de son terrain existant dans l'application.
- L'utilisateur peut sélectionner une carte spécifique à modifier.
- L'interface de modification de carte offre des outils conviviaux pour ajouter et supprimer des formes et des zones de texte, dessiner ce qu'il souhaite.
- L'utilisateur peut ajouter des zones spécifiques et leur attribuer des noms (par exemple, "Zone A", "Camp de l'équipe rouges").
- L'utilisateur peut nommer des points de contrôle, des zones de re spawn, des caches d'armes, etc., pour améliorer la planification du jeu.
- L'interface permet de choisir des couleurs pour personnaliser les éléments ajoutés à la carte.
- Les modifications sont automatiquement synchronisées avec la base de données.

<ins>**Dépendances à d'autres US**</ins>  

Cette us dépend de l'us n°34 **->** Afficher les cartes personnelles de l’utilisateur connecté.  

En effet, les cartes affichées sur l'application web doivent appartenir à l'utilisateur connecté pour pouvoir visualiser les modifications.  
Sans quoi, il est nécessaire de passer par la base de données pour voir les modifications de carte.

<ins>**Dépendances Techniques**</ins>

`Prérequis` :

L'application web "RoomMapping" doit être installée et opérationnelle.
Les propriétaires de terrain d'airsoft doivent avoir des comptes d'utilisateur pour accéder à cette fonctionnalité.

`Endpoints API` :  

* Mettre à jour les détails d'une carte existante :  
> Endpoint : POST /api/${uid}/upload  
> Description : Permet d'enregistrer une nouvelle carte avec toutes les modifications apportées sur celle-ci.

`Table de la DB` :  

La base de données de "RoomMapping" est utilisée en mode écriture :

* Lorsque que l'on modifie une carte, il est nécessaire "d'écrire" la nouvelle carte modifiés dans la base de données 

`Librairies Utilisées` :  

Utilisation de la librairie de dessin Konva pour faciliter la modification des cartes. Voici la documentation : [React Konva](https://konvajs.org/docs/react/index.html)

<ins>**Maquettes**</ins>  

![Maquette](https://github.com/AlassaneWone/RoomMapping/assets/115146900/5ab1cbf3-4c18-473c-9b2d-58b1465700f9)

<ins>**Poids de l'US**</ins>  

`Estimé` : 15  
`Réel` : 24  

### 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec.sharepoint.com/:v:/s/Projetdintgrationtudiants2023-G5-RoomMapping/Ecs8q9TBXblNgIefXqG1uWcBOFkDxJ3gRRSZorz6STHTBw?e=FtaXe9&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### 3. Bilan

**Qualité de la réalisation**  

Dans l'ensemble, je suis satisfait de la qualité de réalisation de mon US personnelle. En effet, il est maintenant possible de modifier une carte en dessinant ce que l'on souhaite dessus, en ajoutant des formes et des zones de texte.
Je pense que l'US a plus de potentiel en termes d'implémentation de petite fonctionnalité, mais par manque de temps et parce qu'il faut avancer sur le reste du projet, j'ai décidé d'en rester là.

**Difficultés rencontrées**  

Le plus compliqué a été de choisir la bonne librairie de dessin pour implémenter mon US.  
Encore maintenant, après l'implémentation, je ne suis pas sûr d'avoir fais le bon choix en termes de performance et d'intégration.  
La librairie m'a permis de faire ce dont j'avais besoin et de couvrir les critères d'acceptations de ma description donc c'est le principal.