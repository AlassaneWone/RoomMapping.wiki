# 1. Analyse de la US individuelle

## Description

En tant que joueur d'airsoft, je souhaite avoir la capacité de dessiner en temps réel sur la carte du terrain sur lequel je me trouve afin de mieux communiquer avec mon équipe.

Cette fonctionnalité permettra aux joueurs d'avoir à disposition un outils de dessin des cartes préalablement créées.
Ils pourront dessiner en différentes couleurs et tailles, effacer et afficher ou non les dessins/textes des autres joueurs.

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

<ins>**Maquettes**</ins>  

### Home page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/b3658ab9-b26a-4da4-872e-6f29c6a30213' width='200'></img>

### Create session page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/6c1978c2-9460-4ae7-8990-c61e028dca51' width='200'></img>

### Join session page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/062fd7b0-8b8b-496f-a094-c0cf4a46503d' width='200'></img>

### Canva page:

<img src='https://github.com/AlassaneWone/RoomMapping/assets/93404848/ed97b939-3891-4f56-82e8-3c388c236697' width='200'></img>

## Poids de l'us:

Estimé: 15h

réel: 25h 

# 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](#)

# 3. Bilan

**Qualité de la réalisation**


**Difficultés rencontrées** 