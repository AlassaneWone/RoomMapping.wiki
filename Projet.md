# Description textuelle
## Texte  

Le projet RoomMapping vise à créer une solution complète de cartographie dynamique pour des terrains destinés à des activités d'airsoft. L'élément central de cette solution est un module LiDAR, un dispositif électronique capable de mesurer la distance dans un rayon de 360 degrés jusqu'à une distance de 12 mètres. L'objectif ultime est d'intégrer ce module sur un robot qui se déplacera de manière autonome dans un lieu désiré.

La solution comprendra une interface web pour le client et une interface web pour l'operateur du robot. Le client aura acces a travers son interface aux cartes creer par le robot. L'operateur aura une interface de controle du robot, une vue en temps reel du scan realiser par le LiDAR et une facon de manipuler les cartes creer afin de les paufiners.

## Maquettes  

![Maquette-integration](https://github.com/AlassaneWone/RoomMapping/assets/115146900/38b2f0ba-5f31-4294-ab98-9d71a8d4e4dd)  

# Objectif / valeur ajoutée + comparaison marché
## Objectif  

L'objectif principal de ce projet est de permettre au propriétaire d'une société d'Airsoft de cartographier de manière dynamique des zones potentielles pour des parties d'Airsoft. Cette cartographie doit être utilisée pour la planification efficace des jeux, en particulier dans des endroits où il n'existe pas de plans préexistants. En fournissant une cartographie 2D précise et dynamique, le propriétaire souhaite améliorer l'expérience de jeu pour ses joueurs. La cartographie sera effectuée grâce à un chien robot(Mini Pupper) que le client pourra contrôler à distance et qui pourra potentiellement se déplacer tout seul.

## Comparaison marché 
Nous n'avons pas trouvé de comparaison marchée qui corresponde à notre projet.    

# Liste de contrainte  

**Contraintes Techniques :**  
* Le robot est contrôler par un Raspberry Pi, on devra donc s'adapter afin de l'implémenter dans le projet.  
* Les données du LiDAR doivent être traitées en temps réel pour permettre une cartographie en direct de la zone.     
* L'affichage sur le frontend doit être mis à jour en temps réel afin d'avoir une meilleure vue d'ensemble de l'environnement.     

**Contraintes de Mobilité du Robot :**   
* Le robot doit être capable de se mouvoir et connaitre sa position malgré différents obstacles.   
* Le robot doit être capable de se déplacer de manière autonome dans le terrain d'Airsoft.(potentiel)   
* La vitesse et la manière de déplacement du robot doivent être adaptées à la cartographie de la zone.(potentiel)     

**Contraintes de Sécurité :**
* Les données collectées, en particulier celles des différents terrains, doivent être correctes et sécurisées.     

**Contraintes Budgétaires :**  
* Un membre du groupe possède déjà une grande partie des appareils requis pour le projet, on ne devrait pas avoir de problèmes à ce niveau la.   