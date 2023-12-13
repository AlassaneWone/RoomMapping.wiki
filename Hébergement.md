# Frontend et backend  

## Choix du type d'hébergement
### Type d'hébergement
* **Hébergement partagé:**   
Les hébergements partagés permettent un déploiement abordable et facile à mettre en place et convient généralement aux sites web de petite à moyenne taille avec un trafic modéré. Nous pouvons citer comme exemple Heroku, Hostinger ou Vercel.

* **Serveur dédié ou VPS:**  
Les serveurs dédiés ou serveur privé virtuel (VPS) permettent un contrôle complet et une personnalisation avancées, mais nécessitent une configuration et une maintenance plus compliquée. 
Nous pouvons citer comme exemple: AWS, Google Compute Engine et Microsoft Azure.

* **Plateformes d'hébergement cloud**:   
Les plateformes d'hébergement cloud permettent une évolutivité et une flexibilité supérieures, adaptées aux applications nécessitant une mise à l'échelle rapide et des fonctionnalités avancées. Nous pouvons citer comme exemple: AWS Elastic Beanstalk, La Google Cloud Platform et Microsoft Azure. Neanmoins, la plupart des Platformes cloud requièrent un Certain niveau de connaissance dans le domaine et ont un coût non négligeable.

## Choix du serveur d'hébergement

### solutions possibles

#### Heroku (backend):
Heroku un hébergeur fournissant un type d'hébergement partagé et permet donc un déploiement abordable et facile à mettre en place. Il permet de lier un repository git pour se mettre à jour. Il reste malheureusement payant et ne permet de faire que du backend.

#### AWS Elastic Beanstalk
AWS Elastic Beanstalk est plateforme d'hébergement cloud qui se concentre sur la mise en place de grosse infrastructure web, esperant acceuillir beacoup de trafic. Ce service est payant et destiné aux entreprises.

#### Microsoft Azure
Microsoft Azure est un hebergeur cloud mais fournis aussi un hébergement VPS. Ce service reste compliqué à utiliser et propose beacoup de fonctionnalités (suffisamment pour se sentir perdu si on a pas trop de connaissance de la plateforme)mais l'infrastructure se paye en fonction des service que l'on utilise et à donc un certain coût clairement non négligeable sur le loong terme.

#### Vercel
Vercel est une plateforme d'hébergement spécialisée dans l'hébergement de sites web statiques et d'applications web front-end. Cependant, elle ne se limite pas seulement au front-end.  Contrairement à d'autres hébergeurs, Vercel se concentre sur la simplicité et la performance, les déploiements sont gérés via des référentiels Git.Elle offre une infrastructure cloud optimisée qui permet un déploiement facile et rapide de sites web. Il existe une version gratuite de Vercel et des versions payantes sont disponible mais n'offre pas d'avantage pour des infrastructures plus petites.

#### Kamatera:
Kamatera est un fournisseur de plateforme de services cloud, fournissant des produits d'infrastructure cloud de niveau entreprise aux organisations de tous types. L'infrastructure se paye en fonction des service que l'on utilise et à donc un certain coût clairement non négligeable sur le loong terme.

#### AWS: 
Amazon Web Services fournit des plates-formes de cloud computing et des API aux particuliers, aux entreprises et aux gouvernements, sur une base de paiement à l'utilisation.

### Présentation du choix
Nous avons donc choisi Vercel comme serveur d'hébergement car il est très simple d’utilisation, implémentable via notre repository Git, mettant le site à jour en fonction de notre branche _main_, qu’il est compatible en frontend et en backend avec notre infrastructure (même si cet hébergeur est plus basé sur le frontend) et possède une version gratuite suffisamment complète pour notre utilisation (La fonctionnalité Git,  un HTTPS/SSL automatique, …).


# Authentification d'utilisateurs  

La sécurité des données et des fonctionnalités au sein de notre environnement web est cruciale, et c'est pourquoi nous avons choisi Firebase pour gérer l'authentification des utilisateurs. Firebase offre une solution complète et sécurisée pour l'identification et la gestion des utilisateurs, simplifiant ainsi l'intégration de mécanismes d'authentification robustes dans notre application RoomMapping. Avec Firebase Authentication, nous mettons en place des processus d'inscription, de connexion et de gestion des sessions utilisateur de manière transparente et sécurisée. Cette approche garantit la protection des données sensibles tout en offrant une expérience utilisateur fluide et sécurisée au sein de notre plateforme.   

# Stockage

### Stockage

Notre système de stockage est conçu pour garantir la sécurité, l'efficacité et la disponibilité des données dans l'application RoomMapping. Nous avons choisi une approche hybride qui utilise Amazon S3 (Simple Storage Service) et Cloud Firestore de Firebase pour gérer respectivement les fichiers et les données associées.

#### Amazon S3 (Simple Storage Service)

**Objectif :** Le stockage sécurisé des images.

**Fonctionnalités :**

1. **Sécurité :** Amazon S3 offre des fonctionnalités de sécurité avancées, y compris le contrôle d'accès, le chiffrement des données au repos, et la gestion des clés.

2. **Performance :** La nature hautement évolutive de S3 garantit une récupération rapide des images, quelle que soit la taille du stockage.

3. **Facilité de maintenance :** La gestion automatisée de l'infrastructure permet une maintenance facile, réduisant les coûts opérationnels.

#### Cloud Firestore de Firebase

**Objectif :** Gestion efficace des données associées aux images.

**Fonctionnalités :**

1. **Base de données NoSQL :** Firestore offre une base de données NoSQL, permettant un stockage flexible et rapide des informations associées à chaque image.

2. **Intégration avec Firebase :** La synergie entre Firestore et Firebase simplifie la gestion des données, offrant des solutions transparentes pour les opérations CRUD (Create, Read, Update, Delete).

3. **Synchronisation en temps réel :** Firestore prend en charge la synchronisation en temps réel, garantissant que les données sont constamment à jour pour tous les utilisateurs.

4. **Évolutivité :** La capacité d'évolutivité de Firestore s'adapte à la croissance de l'application sans compromettre les performances.

En combinant Amazon S3 et Cloud Firestore, notre approche de stockage offre une solution complète qui répond aux besoins spécifiques de RoomMapping, assurant une expérience utilisateur optimale et sécurisée.  