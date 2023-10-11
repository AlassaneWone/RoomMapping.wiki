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

* #### **React** :    
React est un framework JavaScript développé par Facebook. Il est très populaire en raison de sa flexibilité, de sa réutilisabilité des composants et de sa communauté active. Pour un projet de petite taille, React offre un excellent équilibre entre performance et simplicité.   

Nous allons utiliser React pour la creation du frontend. C'est un framework javascript qui nous permettra de facilement creer une webapp disponible non seulement sur pc mais aussi sur mobile. React a une courbe d'apprentissage simple et certains membres du groupe sont déjà familier avec ce qui va nous aider pour notre projet.   

## Operator frontend

### Alternatives Possibles :

* #### **Python**: 
Python est un langage informatique hyper-polyvalent ce qui permet d'importer beaucoup de bibliothèques et autres Frameworks. Donc la création d'une application locale, il y a la possibilité de faire énormément de choses. C'est aussi un langage de haut niveau ce qui définit sa facilité a s'en servir. 
Par contre Python n'est pas le meilleur en ce qui concerne de traitements à hautes vitesses ce qui peut limiter le performances de son utilisation.

* #### C++
C++  est un langage informatique qui est très polyvalent. Il permet d'avoir un contrôle plus étendu sur la mémoire. Il permet une programmation orienté objet. C++ est difficile à prendre en main. Il a aussi une gestion manuelle de la mémoire ce qui peut provoquer beaucoup de problèmes de fuites de mémoire et d'erreurs de segmentation.

# Backend

## Framework de traitement de flux de données en temps réel : 

### Alternatives Possibles :

* #### Apache Kafka :   
Solution robuste et populaire pour la gestion de flux de données en temps réel. Malgré la taille du projet, Kafka offre une fiabilité reconnue, une intégration aisée et une documentation abondante grâce à sa large adoption dans l'industrie.

* #### Apache Spark Streaming : 
Spark Streaming offre un traitement de données en temps réel avec une API conviviale. Cependant, il peut être complexe à configurer pour de petits projets et nécessite une expertise spécifique en Spark.

* #### Apache Flume : 
Flume est conçu pour l'ingestion de données à grande échelle, mais peut également être configuré pour des projets plus modestes. Il offre une grande flexibilité pour le traitement des données, mais peut être surdimensionné pour un petit projet, ce qui peut entraîner une complexité inutile.

### Justification du choix posé :
Dans le cadre d'un projet à petite échelle, le choix de Kafka se justifie par sa popularité et sa fiabilité industriellement reconnue. Opter pour une solution largement utilisée garantit un accès facile à une expertise communautaire. Contrairement à d'autres alternatives, Kafka offre un équilibre parfait entre la simplicité d'utilisation pour des projets de petite envergure et la possibilité d'évoluer facilement vers des scénarios plus complexes à l'avenir, assurant ainsi la pérennité et la flexibilité de notre infrastructure de données.


