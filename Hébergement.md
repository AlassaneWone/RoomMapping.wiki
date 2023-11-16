# Frontend et backend  

L'hébergement du frontend et du backend se fera sur [Vercel](https://vercel.com/). Nous utilisons les frameworks Reactjs et Nodejs, Vercel propose d'heberger des sites et serveurs utilisant ces technologies sans devoir se soucier de l'infrastructure. Cet hebergeur integre aussi fluidement l'utilisation du gestionnaire de source git.

# Authentification d'utilisateurs  

La sécurité des données et des fonctionnalités au sein de notre environnement web est cruciale, et c'est pourquoi nous avons choisi Firebase pour gérer l'authentification des utilisateurs. Firebase offre une solution complète et sécurisée pour l'identification et la gestion des utilisateurs, simplifiant ainsi l'intégration de mécanismes d'authentification robustes dans notre application RoomMapping. Avec Firebase Authentication, nous mettons en place des processus d'inscription, de connexion et de gestion des sessions utilisateur de manière transparente et sécurisée. Cette approche garantit la protection des données sensibles tout en offrant une expérience utilisateur fluide et sécurisée au sein de notre plateforme.   

# Stockage

Notre projet exploite Amazon S3 pour le stockage sécurisé des images, tandis que les données associées sont gérées grâce à Cloud Firestore de Firebase. Cette approche offre une gestion efficace des fichiers et des informations, améliorant la performance et la facilité de maintenance de notre application.   