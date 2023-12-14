# 1. Analyse de la US individuelle

## Description

En tant que joueur d'airsoft, je souhaite avoir la capacité de dessiner en temps réel sur la carte du terrain sur lequel je me trouve afin de mieux communiquer avec mon équipe.

Cette fonctionnalité permettra aux joueurs d'avoir à disposition un outils de dessin des cartes préalablement créées.
Ils pourront dessiner et effacer les dessins du canva.

## Critères d'Acceptation

- L'utilisateur peut créer une session.
- L'utilisateur peut se connecter à une session.
- L'utilisateur peut dessiner sur une carte.
- L'utilisateur peut effacer les annotations.

## Dépendances Techniques

`Prérequis` :

Une base de donnés est créée et contient les cartes de jeu.


`Endpoints API` :

- Récupérer la carte d'un terrain donné :

> Endpoint : GET /api/session/{sessionId} (cette appel permet de récupérer l'id de session qui renverra un url de la carte.
> 
> 
> Description : Récupère une carte spécifique d'un terrain d'airsoft spécifique en fonction de la session de jeu.


`Connexion socket.io` :

But: Mettre à jour les nouvelles annotations de l'utilisateur et des autres joueurs de sa session.

Description : Une connexion à un serveur express contenant des paramètres socket.io permet de se connecter à une même session, rejoindre une session existance et mettre à jour les annotations sur la carte , y compris celles des autres joueurs.

<details>

<summary><ins>Maquettes</ins></summary>

### Home page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/b3658ab9-b26a-4da4-872e-6f29c6a30213' width='200'></img>

### Create session page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/6c1978c2-9460-4ae7-8990-c61e028dca51' width='200'></img>

### Join session page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/062fd7b0-8b8b-496f-a094-c0cf4a46503d' width='200'></img>

### Canva page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/ed97b939-3891-4f56-82e8-3c388c236697' width='200'></img>

</details>

## Poids de l'us:

Estimé: 15h

réel: 25h 

# 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec.sharepoint.com/:v:/s/Projetdintgrationtudiants2023-G5-RoomMapping/EeUlN-zCGqdEp5V8y-YhWOcBWV6tbPBSYbTtWtv8GPeW3g?e=AzMc3B)

# 3. Bilan

**Qualité de la réalisation**

J'aurais souhaité consacrer moins de temps à cette US. Bien que la MVP satisfasse les exigences de base, divers problèmes techniques ont entravé ma progression. Ces défis ont eu un impact sur mon efficacité, tant dans la réalisation de l'US que dans l'ensemble du projet. La motivation a également été affectée, préférant consacrer du temps à des projets moins bloqués rendant le travail peut-être un peu moins qualitatif qu'il aurait pu l'être.

**Principales difficultés techniques rencontrées**

_Détection continue d'erreurs dans le code :_

La découverte constante de petites erreurs dans le code a nécessité des corrections progressives, suscitant des doutes quant à la mise en œuvre complète de l'US.

_Problèmes de partage de session entre utilisateurs :_
    
La transmission des chemins des dessins entre les utilisateurs s'est révélée problématique. Des investigations approfondies ont révélé la nécessité de sérialiser et désérialiser les données, les transmettre sous forme de suite de commandes pour assurer un partage correct.

_Lignes superflues lors du partage des dessins :_
 
Après le partage des dessins entre les utilisateurs, des lignes indésirables (horizontales et une venant du coin haut gauche) sont apparues de manière persistante. Une analyse approfondie a révélé que la première commande sérialisée envoyait des coordonnées inappropriées, provoquant un affichage incorrect.

**Bilan global**

Malgré les difficultés, la version MVP de l'US n° 15 a été satisfaisante, répondant aux critères d'acceptation de base. Cependant, la mauvaise répartition du temps de travail et les problèmes techniques ont eu un impact sur la réalisation complète de l'US et sur le projet dans son ensemble. Des leçons importantes ont été tirées de ces obstacles, soulignant l'importance d'une gestion efficace du temps et de la résolution rapide des problèmes techniques pour garantir le succès global du projet.

# Ressources

## Ressources utilisées

[React-Native-Skia](https://shopify.github.io/react-native-skia/docs/getting-started/installation)

[Socket.io](https://socket.io/docs/v4/)

## Ressources non utilisées

[Konva](https://konvajs.org/docs/react/Intro.html)

[Github - BenJeau/react-native-draw](https://github.com/BenJeau/react-native-draw)

[Doumentation - BenJeau/react-native-draw](https://www.npmjs.com/package/@benjeau/react-native-draw)