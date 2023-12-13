Pour chaque technologie utilisée, la citer, expliquer son intérêt, justifier son choix. 
 
Et donc lister, expliquer et comparer en indiquant directement vos sources les alternative envisageables (des tableaux roisés peuvent s'avérer efficace).  

Par exemple: backend, frontend, db, techno intégrée, capteurs, matériel électronique, serveurs, outils devops, outils testing,  etc…

# Frontend
## User frontend 

### Alternatives Possibles :

* #### Vue.js :   
Vue.js est un framework progressif pour la construction d'interfaces utilisateur. Il est très flexible et offre un système de composants similaire à React. Vue.js est souvent considéré comme plus simple à apprendre et à utiliser pour les petits projets en raison de sa syntaxe concise et de sa documentation claire.   

* #### Angular :   
Angular est un framework développé par Google. Il offre un ensemble complet d'outils pour construire des applications web dynamiques. Cependant, Angular peut sembler un peu lourd pour un petit projet en comparaison avec React ou Vue.js. Cependant, si ont prévois/voulons étendre notre projet à l'avenir, Angular peut être un bon choix en raison de sa robustesse.   

* #### **React Native** :    
React Native est un framework JavaScript basé sur Réact développé par Facebook. Il est très populaire en raison de sa flexibilité, de sa réutilisabilité des composants et de sa communauté active. Pour un projet de petite taille, React Native offre un excellent équilibre entre performance et simplicité.   

### Justification du choix :

Nous allons utiliser React Native pour la création du frontend. C'est un framework javascript qui nous permettra de facilement créer une webapp disponible non seulement sur pc mais aussi sur mobile. React Native a une courbe d'apprentissage simple et certains membres du groupe sont déjà familier avec ce qui va nous aider pour notre projet.   

## Operator frontend

### Alternatives Possibles :

* #### **Python**: 
Python est un langage informatique hyper-polyvalent ce qui permet d'importer beaucoup de bibliothèques et autres Frameworks. Donc la création d'une application locale, il y a la possibilité de faire énormément de choses. C'est aussi un langage de haut niveau ce qui définit sa facilité a s'en servir. 
Par contre Python n'est pas le meilleur en ce qui concerne de traitements à hautes vitesses ce qui peut limiter le performances de son utilisation.

* #### C++
C++  est un langage informatique qui est très polyvalent. Il permet d'avoir un contrôle plus étendu sur la mémoire. Il permet une programmation orienté objet. C++ est difficile à prendre en main. Il a aussi une gestion manuelle de la mémoire ce qui peut provoquer beaucoup de problèmes de fuites de mémoire et d'erreurs de segmentation.

### Justification du choix :

L'utilisation de Python dans un petit projet est justifiée pour sa facilité d'utilisation, sa polyvalence et son écosystème riche en bibliothèques. Ces caractéristiques permettent une mise en œuvre rapide des fonctionnalités et une intégration fluide, assurant ainsi l'efficacité du développement. De plus C++ n'est pas adapté à notre projet car il s'agit d'un language à trop bas niveau.

# Backend

## API

### Alternatives Possibles :


* #### Node.js/Express.js :
Node.js est un environnement d'exécution JavaScript côté serveur, construit sur le moteur V8 de Chrome. Il est extrêmement rapide et efficace pour les applications en temps réel, en raison de son modèle asynchrone basé sur les événements. Express.js est un framework minimal et flexible construit sur Node.js, ce qui en fait un excellent choix pour les petites applications et les API RESTful. Il est également extensible, permettant d'ajouter des fonctionnalités au fur et à mesure que le projet se développe.

* #### Django :
Django est un framework Web Python hautement performant et robuste. Il suit le principe du "batteries-included", offrant de nombreuses fonctionnalités intégrées telles qu'une administration automatique, une ORM puissante et un système de routage élégant. Django est idéal pour les projets de taille moyenne à grande, offrant une structure organisée et des fonctionnalités de sécurité avancées.

* #### Flask :
Flask est un micro-framework Web Python qui se concentre sur la simplicité et la facilité d'utilisation. Il offre une grande flexibilité aux développeurs et permet de construire des applications Web légères et rapides. Flask est idéal pour les petites applications et les prototypes en raison de sa simplicité et de sa rapidité de mise en œuvre.

### Justification du choix :

Nous avons choisi Node.js/Express.js pour le backend utilisateur en raison de sa rapidité, de son extensibilité et de son efficacité pour les applications en temps réel. Node/Express ont une courbe d'apprentissage simple et certains membres du groupe sont déjà familier avec Node.

## Database

### SQL ou NOSQL :

Pour notre projet, nous n'avons pas besoin de travail relationnel, car nous n'avons pas de structures de données complexes nécessitant des relations sophistiquées. Dans ce contexte, l'utilisation d'une base de données NoSQL serait plus appropriée. 

###  Choix de la Database :
Les bases de données NoSQL, telles que MongoDB ou Firebase, offrent une flexibilité accrue en termes de stockage de données non structurées ou semi-structurées. Cela simplifie le processus de stockage et de récupération des données, ce qui est idéal pour les projets de petite envergure avec des besoins de données simples et évolutifs. Pour notre projet, nous avons choisi d'utiliser Firebase, une plateforme de développement d'applications mobiles et web de Google, en raison de sa simplicité, de sa facilité de mise en œuvre et de ses fonctionnalités en temps réel, ce qui répond parfaitement à nos besoins.

# Robotique
## LiDAR
Le lidar utiliser pour le projet est un lidar que nous avions deja a disposition : le LD06. Nous n'avons pas chercher d'autre solution parce qu'il repondait au critere necessaire pour le projet. Ces criteres sont : La taille, il est assez compact et leger pour etre porter par le robot que nous utilisons ; Portée/résolution, le lidar a une portee de 12 metres avec une resolution de 3cm. Ce sont une portee et une resolution adaptee a la cartographie de salle.

## Robot
Le robot que nous utilisons est un quadrupède qui est issue d'un projet open source qui s'appelle mini-pupper. Nous avons choisis d'utiliser un quadrupède et non une plateforme sur roue pour que le robot puisse naviguer des terrains potentiellement accidenté comme ceux retrouver dans les terrains d'airsoft.