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



# D. Présenter votre API (s'il y en a), avec lien vers la documentation  

# E. Expliquer tout fonctionnement intéressant au sein de votre projet …  

# F. Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)  

# G. Expliquer le déploiement de votre application. (Comment est-ce hébergé, quelles configuration, comment la mettre en place, ...)