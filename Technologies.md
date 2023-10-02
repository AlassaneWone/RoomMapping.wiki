Pour chaque technologie utilisée, la citer, expliquer son intérêt, justifier son choix. 
 
Et donc lister, expliquer et comparer en indiquant directement vos sources les alternative envisageables (des tableaux roisés peuvent s'avérer efficace).  

Par exemple: backend, frontend, db, techno intégrée, capteurs, matériel électronique, serveurs, outils devops, outils testing,  etc…

# Frontend

Nous allons utiliser React pour la creation du frontend. C'est un framework javascript qui nous permettra de facilement creer une webapp disponible non seulement sur pc mais aussi sur mobile.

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
Dans le cadre d'un projet à petite échelle, 
le choix de Kafka se justifie par sa popularité et sa fiabilité industriellement reconnue. 
Opter pour une solution largement utilisée garantit un accès facile à une expertise communautaire.
Contrairement à d'autres alternatives, 
Kafka offre un équilibre parfait entre la simplicité d'utilisation pour des projets de 
petite envergure et la possibilité d'évoluer facilement vers des scénarios plus complexes à l'avenir, 
assurant ainsi la pérennité et la flexibilité de notre infrastructure de données.


