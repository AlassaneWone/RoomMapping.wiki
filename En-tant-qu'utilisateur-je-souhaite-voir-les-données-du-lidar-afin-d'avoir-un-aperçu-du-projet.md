# Description, intérêt et objectif
Afficher les donner du lidar ce qui signifie que les données partent du lidar pour aller jusqu'au serveur vps du backend. 
Ensuite du serveur, elles iront jusqu'au serveur frontend où la elle seront afficher sur une page web au moyen d'un radar simple ( un cercle avec des points). Le radar simple signifie qu'il n'y a pas encore de données qui reste en stockage ou afficher (autre Us). Il y a un affichage par paquet de données reçues.  

# Critères d'acceptation
* Données du lidar transmis du lidar au backend
* Données du lidar transmis du backend au frontend
* Affichage du Radar dans le frontend
* Affichage des données dans le radar 

## Validations fonctionnelles spécifiques à la US
Pas de Validation fonctionnelles mise à part la mise en route du serveur backend, frontend et du lidar

## Validations génériques

La US est couverte par plusieurs tests unitaires, et tous les tests passent
Le taux de couverture de test de la US est de min XX %
Le client a testé lui-même la US et l'a validée
Au moins un autre développeur a fait une "review de code"
Le code de la US est déployé sur la branche production
La documentation de la US est réalisée

# Apparence / Layout
## Emplacement
Affichage du Radar en plein milieu de l'écran 
Ceci est une démonstration de la transmission de données entre le lidar jusqu'au radar

### Maquettes
![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/489109da-5d6a-4ad4-9a11-83b55d6c33d3)

# Dépendances techniques
## Prérequis
* La découverte des données du lidar
* La TT de la mise en place du Backend, Frontend

## Utilisation de l'API
Il n'y pas encore API utiliser dans cette US. C'est un simple affichage sur une page html.

## Librairies
Nous avons utilisé différentes librairies pour effectuer cette US:
1. react-expo-app
2. victory
3. json
4. botsocket



## Impact sur la DB
Il n'y pas pas d'impact sur la DB vu que les données ne sont pas encore stocker. Cette partie se trouve dans une autre US.

# Découpage en tâches
* Données du lidar transmis du lidar au backend
* Données du lidar transmis du backend au frontend
* Affichage du Radar dans le frontend
* Affichage des données dans le radar 