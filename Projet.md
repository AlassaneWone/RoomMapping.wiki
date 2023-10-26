# Description textuelle

Le projet RoomMapping vise à améliorer l’expérience de jeu des joueurs d’airsoft en ajoutant un élément proche du jeux vidéo a la vie réel : la mini-map. En effet, cela est un élément omniprésent dans les jeux de tirs en ligne populaire tels que Counter Strike ou Call of Duty pour en citer deux grands. Pour ce faire nous allons mettre à disposition des propriétaires de terrain d’airsoft un moyen de générer des mini-maps et de les rendre accessible par après à leur joueur.

La solution comprendra une interface web pour le client, un accès aux cartes sur un site web pour les joueurs et une interface pour l'opérateur du robot.
Le client aura accès à travers son interface aux cartes créer par le robot et pourra les mettre à disposition de ses joueurs. L'opérateur aura une interface de controle du robot, une vue en temps réel du scan réaliser par le LiDAR et une facon de manipuler les cartes creer afin de les paufiners.

# Maquette  

![Maquette-integration](https://github.com/AlassaneWone/RoomMapping/assets/115146900/38b2f0ba-5f31-4294-ab98-9d71a8d4e4dd)  

# Objectif et valeur ajoutée  

L'objectif principal de ce projet est de permettre au propriétaire d'une société d'Airsoft de cartographier de manière dynamique des zones potentielles pour des parties d'Airsoft. Cette cartographie doit être utilisée pour la planification efficace des jeux, en particulier dans des endroits où il n'existe pas de plans préexistants. En fournissant une cartographie 2D précise et dynamique, le propriétaire souhaite améliorer l'expérience de jeu pour ses joueurs. La cartographie sera effectuée grâce à un chien robot(Mini Pupper) que le client pourra contrôler à distance et qui pourra potentiellement se déplacer tout seul.

# Comparaison marché 
Nous n'avons pas trouvé de comparaison marchée qui corresponde à notre projet.    

# Liste de contrainte  

**Contraintes Techniques :**  
* Pour que les joueurs puissent avoir acces a la carte en temps reel sur le terrain, celui ci devra etre muni d'un reseau donnant acces a l'internet.    

**Contraintes de Mobilité du Robot :**   
* Le robot devra pouvoir se deplacer sur des terrains accidenté.
* La vitesse et la manière de déplacement du robot doivent pouvoir s'adaptées à la cartographie de la zone.   

**Contraintes de Sécurité :**
* Les données collectées a propos des terrains doivent etre proteger par un acces restreint.
