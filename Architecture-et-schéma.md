> Cette page explique comment notre projet est construit  

# A. Schémas de fonctionnement, réseaux, électronique, DB, UML, etc...  

# B. Explication de la structure de notre application  

# C. Structure de notre DB  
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
        - games (collection)
          - [game_id] (document)
            - date
            - name
            - teams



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


# E. Expliquer tout fonctionnement intéressant au sein de votre projet …  

# F. Configurations  
## Fichier environnement .env :   
Nous utilisons un fichier d'environnement pour notre interface client et opérateur, regroupant les clés nécessaires au fonctionnement du bucket AWS. Ce fichier, souvent appelé '.env', centralise les paramètres sensibles tels que les clés d'accès au bucket AWS, assurant ainsi une gestion sécurisée et un accès contrôlé à ces informations cruciales.

## Fichier de configuration Firebase : 
Le fichier de configuration Firebase est stocké dans un fichier local nommé 'keys' et est référencé dans le fichier .env. Cette approche permet de séparer clairement les informations liées à Firebase, telles que la clé d'identifiant du projet et le jeton d'accès, dans un fichier dédié, simplifiant ainsi la gestion et renforçant la sécurité en évitant les fuites potentielles d'informations sensibles.

# G. Expliquer le déploiement de votre application. (Comment est-ce hébergé, quelles configuration, comment la mettre en place, ...)

## Technique de déploiement

### 1. On sélectionne un repository Git

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/c714dc9a-ee75-49bc-9603-02bf7cf5a8bf)

### 2. Une fois le repo sélectionné on arrive sur la page de configuration de projet

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/0b3b9c71-9527-4ad4-9224-a460a5edcac0)

## Déploiement du Frontend:

### 3. Pour le Frontend nous choisissons la root directory du Frontend

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/cb1825b7-4409-441c-9060-c3c21e133a1f)

### 4. Déployer  

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/5b2740e3-a12e-45ee-99fd-34d97543bc5d)


## Déploiement du Backend:

### 3. Pour le Backend nous choisissons la root directory du Backend
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/879f7ffd-0c9c-433a-857a-eeef58eb2d0c)

### 4. Il faut rajouter nos variables d'environnement pour que le backend puisse se connecter à la Database  
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/9d8a6e3b-25af-40d6-9540-4c94722fca57)

### 5. Déployer   
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/5b2740e3-a12e-45ee-99fd-34d97543bc5d)

## Mise a jour du Déploiement:

Vercel vas automatiquement redéployer à chaque push sur le main du git  

Il y a une page on l'on voit tout les déploiement. Il leur attribue une url unique à chaque mais le dernier déploiement peut être appelé avec une url personnalisée. Pour notre projet l'url personnalisée du site est `https://equimanagement.vercel.app/`
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/fee85511-0aaa-491f-9b2c-502ad9fcc6e9)
