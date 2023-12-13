# [ENCORE A COMPLETER]

> Cette page explique comment notre projet est construit  

# A. Schémas de fonctionnement, réseaux, électronique, DB, UML, etc...

## Schéma de fonctionnement:

![Diagramme de fonctionnement](https://github.com/AlassaneWone/RoomMapping/assets/114523210/e04ae5bd-1c19-44b7-9fc0-b2fa16f24fa2)


## Schémas DB:
- users (collection)
  - [user_id] (document)
    - email
    - firstname
    - lastname
    - uid
    - maps (collection)
      - [map_id] (document)
        - date
        - lieu
        - nom
        - url
        - published
        - qrcode
        - games (collection)
          - [game_id] (document)
            - date
            - name
            - teams
## Electronique

Le robot est composé d'un châssis, de quatre sous-ensemble de jambes, d'un LiDAR et d'un cerveau sous forme de Raspberry pi. Les douzes servos moteur des jambes sont connectés au Raspberry pi à travers une extension board qui se branche sur les headers du Raspberry pi. Le LiDAR lui, s'y connecte par USB et est fixé sur le dos du châssis.

Voici les plans du robot.

![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/6960918c-cd90-468b-a030-f513926b83aa)

La motricité du robot est établie grâce à 4 sous-ensembles de pièces qui représente les jambes. Chaque sous ensemble est composé de trois servos moteurs. Un servo moteur qui fait effet de hanche et deux qui actionnent la jambe.

Les quatres sous ensemble
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/ad60546b-ca2e-44bc-a575-62d22a66e067)


Le cerveau moteur de hanche tourne l'ensemble de jambe sur un axe horizontal comme le montre la photo ci-dessous.
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/5833a80d-f6d3-4e4d-ba7e-e9067bb70bcf)

Les deux servos moteur de la jambe permettent de mouvoir la jambe, comme l'illustrent les deux photos suivantes.
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/a5984488-eb7a-462e-bda3-85964e7d10ce)
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/87d88605-524d-461e-81cb-72bbdfe087e8)


# B. Explication de la structure de notre application  

Notre application se divise en trois parties : la partie destinée aux gérants de la société d'airsoft ; la partie destinée à l'opérateur qui gère la création d'une carte ; la partie destiné aux joueurs d'airsoft.

## La partie du gérant :

La partie du gérant est une interface disponible sur navigateur qui permet de consulter les cartes qui ont été créées pour lui ainsi que de les modifier et de les rendre accessibles à ses joueurs.

## La partie de l'opérateur :

La partie de l'opérateur est une interface qui tourne sur une machine locale. Elle vise à permettre à l'opérateur de visualiser en temps réel la création d'une carte afin de pouvoir revenir sur des endroits qui n'ont pas bien été scanner ou remédier a des problèmes de visibilité au niveau du lidar. L'interface permet aussi dans un second temps d'upload la carte créée sur les serveurs afin de le rendre disponible à travers l'interface du gérant.

## La partie du joueur :

Une fois que le gérant rend une carte disponible à ses joueurs, ces derniers peuvent y accéder en scannant un qrcode qui leur renverra soit sur un navigateur web où ils pourront consulter la carte, soit sur une application qui leur permettra non seulement de consulter la carte mais aussi de dessiner dessus afin de communiquer des stratégies à leur coéquipier.

# C. Conception de notre DB  

## Collections et Documents
- `sessions` (collection) : Contiens les sessions des cartes interractives.
  - `[sessions_id]` : Identifiant unique de chaque session.
    - `url` : Url de la carte.
- `users` (collection) : Contient les informations des utilisateurs.
  - `[user_id]` (document) : Identifiant unique de l'utilisateur, créé automatiquement.
    - `email` : Adresse e-mail de l'utilisateur.
    - `firstname` : Prénom de l'utilisateur.
    - `lastname` : Nom de famille de l'utilisateur.
    - `uid` : Identifiant unique pour l'authentification.
    - `maps` (collection) : Cartes associées à l'utilisateur.
      - `[map_id]` (document) : Identifiant unique de la carte, créé automatiquement.
        - `date` : Date de création ou de mise à jour de la carte.
        - `lieu` : Adresse du terrain
        - `nom` : Nom de la carte.
        - `url` : URL d'accès ou de téléchargement de la carte.
        - `published` : Statut de publication de la carte.
        - `qrcode` : Code QR associé à la carte.
        - `games` (collection) : Matchs associés à l'utilisateur.
          - `[game_id]` (document) : Identifiant unique du jeu, créé automatiquement.
            - `date` : Date de création ou de déroulement du jeu.
            - `name` : Nom du jeu.
            - `teams` : Informations sur les équipes, nom et id de session.

## Détails
- Les identifiants `user_id`, `map_id` et `game_id` sont générés automatiquement pour assurer l'unicité.
- Chaque utilisateur peut avoir plusieurs cartes et matchs associés, organisés en collections imbriquées.
- Les champs comme `email`, `firstname`, et `lastname` permettent d'identifier et de contacter l'utilisateur.
- Les champs `date`, `lieu`, `nom`, `url`, et `published` dans les documents de carte fournissent des détails sur chaque carte.
- Les champs `date`, `name`, et `teams` dans les documents de jeu offrent des informations sur les matchs organisés

# D. API

## Documentation Postman avec exemples

https://documenter.getpostman.com/view/26106358/2s9YeN2UJu#intro

## Choix de conception de l'api 

```
RoomMapping/Backend-user-interface/
                                  ├── 📂controllers
                                  |    ├── 📜cl_game.js
                                  |    ├── 📜cl_map.js
                                  ├── 📂routes
                                  |    ├── 📜r_game.js
                                  |    ├── 📜r_map.js                                   
                                  ├── 📜app.js
                                  ├── 📜db.js
                                  ├── 📜s3.js
                                  └── 📜server.js
```

Pour l'api nous utilisons un système de routes contrôleurs.

/api pour aller vers l'api

/nom_du_contrôleur

/nom_de_la_requete   

# E. Configurations  
## Fichier environnement .env :   
Nous utilisons un fichier d'environnement pour notre interface client et opérateur, regroupant les clés nécessaires au fonctionnement du bucket AWS. Ce fichier, souvent appelé '.env', centralise les paramètres sensibles tels que les clés d'accès au bucket AWS, assurant ainsi une gestion sécurisée et un accès contrôlé à ces informations cruciales.

## Fichier de configuration Firebase : 
Le fichier de configuration Firebase est stocké dans un fichier local nommé 'keys' et est référencé dans le fichier .env. Cette approche permet de séparer clairement les informations liées à Firebase, telles que la clé d'identifiant du projet et le jeton d'accès, dans un fichier dédié, simplifiant ainsi la gestion et renforçant la sécurité en évitant les fuites potentielles d'informations sensibles.

# F. Technique de déploiement

### 1. On sélectionne un repository Git

![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/76a91740-de2a-43c8-8168-de75f20664b8)

### 2. Une fois le repo sélectionné on arrive sur la page de configuration de projet

On peut y definir : la commande de build du projet pour les projets qui sont ecrits avec un framework ; le dossier ou le html/js/css sera deposer par la commande de build ; la commande d'installation des packets necessaire au fonctionnement de l'application ; les variables d'environnements utiliser dans le code.

![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/2d6a1108-2dea-4309-b3f6-ff0dbc4a8318)

### Déploiement du Frontend:

Le root directory du Frontend est ./Frontend-user-interface.

Nous y mettons les variables d'environnements pour les appels a l'API.

Il suffit ensuite d'appuyer sur "Deploy".


### Déploiement du Backend:

Le root directory du backend est ./Backend-user-interface.

Nous y mettons les variables d'environnement pour la connection a notre base de donnees sur Firebase ainsi que la configuration de l'acces au bucket aws ou sont stocker nos images de carte.

Il suffit ensuite d'appuyer sur "Deploy".

## Mise a jour du Déploiement:

Vercel vas automatiquement redéployer à chaque push sur la branche E-Client du git  

Il y a une page on l'on voit tout les déploiement. Il leur attribue une url unique à chaque mais le dernier déploiement peut être appelé avec une url personnalisée. Pour notre projet l'url personnalisée du site est `https://room-mapping.vercel.app/`
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/35986916-03a3-408b-ac7d-692198d8741e)
