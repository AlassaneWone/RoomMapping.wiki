# Description textuelle

Le projet RoomMapping vise à améliorer l’expérience de jeu des joueurs d’airsoft en ajoutant un élément proche du jeu vidéo à la vie réel : la mini-map. En effet, cela est un élément omniprésent dans les jeux de tirs en ligne populaire tels que Counter-Strike ou Call of Duty pour en citer deux grands. Pour ce faire nous allons mettre à disposition des propriétaires de terrain d’airsoft un moyen de générer des mini-maps et de les rendre accessibles par après à leurs joueurs.

La solution comprendra une interface web pour le client, un accès aux cartes sur un site web pour les joueurs et une interface pour l'opérateur du robot.
Le client aura accès à travers son interface aux cartes créées par le robot et pourras les mettre à disposition de ses joueurs. L'opérateur aura une interface de contrôle du robot, une vue en temps réel du scan réalisé par le LiDAR et une façon de manipuler les cartes créées afin de les peaufiner.

# Maquette  

![Maquette RoomMapping](https://github.com/AlassaneWone/RoomMapping/assets/115146900/76951870-20c3-4454-b51c-ed6f00655a69)

# Objectif et valeur ajoutée  

L'objectif principal de ce projet est de permettre au propriétaire d'une société d'Airsoft de cartographier de manière dynamique des zones potentielles pour des parties d'Airsoft. Cette cartographie doit être utilisée pour la planification efficace des jeux, en particulier dans des endroits où il n'existe pas de plans préexistants. En fournissant une cartographie 2D précise et dynamique, le propriétaire souhaite améliorer l'expérience de jeu pour ses joueurs. La cartographie sera effectuée grâce à un chien robot (Mini Pupper) que le client pourra contrôler à distance et qui pourra potentiellement se déplacer tout seul.

# Comparaison marché    
## Airsoft Minimap   
Airsoft minimap est une des applications du marché visant à créer des maps pour des parties d'airsoft. Cette application utilise des images satellites pour afficher une vue d'ensemble qui peu être ensuite annotée à la main afin de créer la map.

## Airsoft run   
L'application Airsoft Run utilise aussi des vues satellites et permet de simplifier l'organisation d'événements Airsoft en permettant aux utilisateurs de créer des parties, localiser des terrains et communiquer en temps réel.  

## Conclusion   
Nous avons trouvé plusieurs projet voulant faire des cartes mais qui au final utilisent des vues satellites. Notre projet ce démarque donc des autres alternatives possibles dans le marché actuel en offrant une map plus précise aux utilisateurs.    

# Liste de contrainte  

**Contraintes Techniques :**  
* Pour que les joueurs puissent avoir accès a la carte en temps réel sur le terrain, celui ci devra être muni d'un réseau donnant accès a l'internet.    

**Contraintes de Mobilité du Robot :**   
* Le robot devra pouvoir se déplacer sur des terrains accidenté.
* La vitesse et la manière de déplacement du robot doivent pouvoir s'adapter à la cartographie de la zone.   

**Contraintes de Sécurité :**
* Les données collectées a propos des terrains doivent êtres protégées par un accès restreint.
