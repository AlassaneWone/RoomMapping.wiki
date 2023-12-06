# 1. Analyse de la US individuelle
## Description, intérêt et objectif

En tant que propriétaire de terrain d'airsoft, je souhaite pouvoir créer des matchs pour les terrains que je possède, 
afin de pouvoir organiser des matchs d'airsoft. 
Je souhaite aussi que chaque équipe participante soit attribué un code afin de pouvoir plus tard accéder 
à une carte interactive du terrain.

Note: Dans cette US nous ne faisont qu'attribuer une id de session de carte à chaque équipe. 
Ces id de session de carte seront utilisées pour se connecter à une carte interactive du terrain propre à chaque équipe via l'US n°15.

## Critères d'Acceptation

* Un bouton est présent dans le menu affichant la liste des matchs
* Le bouton renvoie l'utilisateur vers le popup de création de match
* Le popup de création de match possède un formulaire et un bouton de retour pour revenir à la liste des matchs
* Le formulaire possède les champs suivants:
    * Le nom du match
    * La date du match
    * L'heure du match
    * Les équipes participantes
* Le formulaire vérifie que les valeurs encodées sont correctes
* Un message est affiché à l'utilisateur si les valeurs encodées sont incorrectes
* Lorsque l'on soumet le formulaire, un match est créé et les informations sont envoyées é l'api
* Lors de l'appel à l'api le l'api vérifie que les informations sont correctes avant de créer le match en db
* Lorsque le match est créé, un message de confirmation est affiché à l'utilisateur

### Valeurs attendures pour les champs du formulaire

* Le nom du match:
    * Doit être une chaine de caractères
    * Doit être compris entre 1 et 300 caractères
* La date & heure du match:
    * Doit être une date valide
    * Doit être supérieure à la date actuelle
* Les équipes participantes:
    * Doit être un array d'équipes
    * Doit contenir au moins 2 équipes
    * Doit contenir un nom d'équipe et un id de session de carte pour chaque équipe
    * Chaque nom d'équipe doit être une chaine de caractères
    * Chaque nom d'équipe doit être compris entre 1 et 100 caractères
    * Chaque id de session de carte doit être une chaine de 6 caractères

Lorsqu'une donnée invalide est envoyée à l'api, un message d'erreur est renvoyé à l'utilisateur lui indiquant quels champs étaient mauvais et pourquoi.

## Dépendances Techniques
### Prérequis

* L'utilisateur doit être authentifié
* L'utilisateur doit posséder une carte d'un terrain dans la db

### Endpoints API :

Requète POST:
* 'api/game/' Permet d'ajouter un match à la db

### Impact sur la DB

Utilisation de la db en écriture avec un POST pour ajouter un match en db

## Apparence / Layout

### Emplacement

Il sera accessible depuis le menu popup Matchs via un un bouton "Créer un nouveau match"

<image src="https://github.com/AlassaneWone/RoomMapping/assets/93406828/449b2e2c-4c98-428f-858b-86c65bb62045" width="700"></image>

### Maquettes

<image src="https://github.com/AlassaneWone/RoomMapping/assets/93406828/55bccd4b-0397-42ea-b6b3-e6f4ff5d83a9" width="500"></image>

# 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec.sharepoint.com/:v:/r/sites/Projetdintgrationtudiants2023-G5-RoomMapping/Documents%20partages/G5-RoomMapping/Vid%C3%A9o%20US%20perso/Us%20Perso-Justin-Hespel-Louis.mp4?csf=1&web=1&e=5FUaBb)


# 3. Bilan

## Qualité de la réalisation

Je suis satisfait de la réalisation de cette US car elle est fonctionnelle et répond aux critères d'acceptation.

## Difficultés rencontrées

Je n'ai pas eu de difficultés particulières lors que la création de cette US