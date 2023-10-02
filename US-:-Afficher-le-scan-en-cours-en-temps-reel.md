# Description, intérêt et objectif

Sur l'interface operateur il y aura une vue qui permettra de voir en temps reel ce que scan le LiDAR. Cela permettra a l'operateur de detecter des potentiels probleme de scan (vision bloquer, surface trop reflechissante, etc).

Ces donnees seront puiser sur le backend et seront presenter sous forme d'un graphe de radar. Les axes du graphe s'adapteront au donnees pour que les donnees soit lisible. (un cercle representant au max 12m et au plus petit 1m)

# Critères d'acceptation
[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US
[Par exemple :

Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.

Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire :

Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.
]
## Validations génériques
[Les critères choisis par votre équipe et applicables à toutes vos US.

Par ex :

La US est couverte par plusieurs tests unitaires, et tous les tests passent
Le taux de couverture de test de la US est de min XX %
Le client a testé lui-même la US et l'a validée
Au moins un autre développeur a fait une "review de code"
Le code de la US est déployé sur la branche production
La documentation de la US est réalisée
... ]
# Apparence / Layout
## Emplacement
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

### Maquettes
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques
## Prérequis
Au niveau edge, il faudra que le LiDAR prennent des scans et que ses donnees soit stream au backend. Cela est fait dans la TT : prise en main du lidar

Au niveau backend, il faudra une pipeline pour accepter ces donnees et puis un serveur pour redistribuer ces donnees.

## Utilisation de l'API
[Liste des endpoints de l'API utilisés]

## Librairies
[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB
[Utilisation de la DB en lecture? En écriture? Sur quelles tables?]

# Découpage en tâches
Tâche 1
Tâche 2 ...
Estimation du temps de réalisation