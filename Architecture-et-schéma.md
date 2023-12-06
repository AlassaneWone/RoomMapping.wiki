> Cette page explique comment notre projet est construit  

# A. Schémas de fonctionnement, réseaux, électronique, DB, UML, etc...  

# B. Explication de la structure de notre application  

# C. Explication de la structure de notre DB  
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

# F. Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)  
## Fichier environnement .env :   
Nous utilisons un fichier d'environnement pour notre interface client et opérateur, regroupant les clés nécessaires au fonctionnement du bucket AWS. Ce fichier, souvent appelé '.env', centralise les paramètres sensibles tels que les clés d'accès au bucket AWS, assurant ainsi une gestion sécurisée et un accès contrôlé à ces informations cruciales.

## Fichier de configuration Firebase : 
Le fichier de configuration Firebase est stocké dans un fichier local nommé 'keys' et est référencé dans le fichier .env. Cette approche permet de séparer clairement les informations liées à Firebase, telles que la clé d'identifiant du projet et le jeton d'accès, dans un fichier dédié, simplifiant ainsi la gestion et renforçant la sécurité en évitant les fuites potentielles d'informations sensibles.

# G. Expliquer le déploiement de votre application. (Comment est-ce hébergé, quelles configuration, comment la mettre en place, ...)