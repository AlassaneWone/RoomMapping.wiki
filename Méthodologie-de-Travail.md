# Méthodologie

## Agile/scrum
Nous nous organisons en sprint d'une semaine et réalisons des sprints reviews chaque mercredi a 13h.
Le jeudi, nous répartissons les taches entre les membres du groupe et travaillons en présentiel.
Durant les congés, nous organisons des daily scrum meeting.

## Rôles
### Product owner

Euan Cockburn

### Scrum Master

Tournante par sprint sur base de cet ordre :

1. Alassane Wone
2. Antoine Bonheure
3. Euan Cockburn
4. Florian Scalais
5. Julien Claerhout
6. Tony Tran Thi
7. Maxence Demaiffe
8. Justin Hespel Louis

## Communication 
En terme de communication, nous sommes en cours et nous parlons beaucoup à la volée.
Nous avons monter un server "Projet d'intégration". Ce qui nous permet d'avoir des channels de discutions pour différents sujets et autres problématiques (Analyse, prise de notes, liens, pull request, planification scrum, ...).

## Organisation du code
Le code est organisé de manière à ce que chaque épic soit représenté par un dossier et dans ces épics, nous y retrouvons les différentes features.

* Linter:
   * React: ESLint
   * Python: PyLint

## Git

### Branches

Nous avons la branche `main` qui est une la branche de production du projet. Elle est la plus stable de tous et la plus aéré. Tout est fonctionnel sur cette branche.

Puis nous avons 3 branches qui représentent nos 3 épics.
Ensuite à partir de ces 3 branches nous pouvons créer des sous branches en fonction de nos besoins (US, TT, ...). Ce sont des sous branches qui sont de petite ou de moyenne ampleur.

### Pull Resquest

Pour chaque merge de branche, nous devrons effectuer une pull request pour qu'au moins l'un d'entre nous la vérifie. Il est possible d'avoir plusieurs reviewers pour une pull request.
Pour merge dans la branche `main`, il faut qu'au moins 2 personnes fassent une review de la pull request avant de la merge.

### Commits

Les noms des commits doivent être représentatifs de leurs implémentations.
Nous respectons les [conventions](https://github.com/Julien00859/teaching-git/wiki/explain-commit-message) apprises en deuxième années.

## Convention de Nommages

#### Variables
   * Python: Séparer les mot par des "_" (expemple_de_variable)
   * Javascript : camelCase _**sans**_ première majuscule (exempleDeVariable)

#### Fonctions: 
   * Python: Séparer les mot par des "_" (expemple_de_variable)
   * Javascript : camelCase _**sans**_ première majuscule (exempleDeVariable)

#### Class : 
   * Python : CamelCase _**avec**_ première majuscule (exempleDeVariable)
   * Javascript : CamelCase _**avec**_ première majuscule (exempleDeVariable)

#### Fichier: 
   * Python : camelCase _**sans**_ première majuscule (exempleDeVariable)
   * Javascript: camelCase _**sans**_ première majuscule (exempleDeVariable) 
                 Sauf les Component : CamelCase _**avec**_ première majuscule (exempleDeVariable)
#### Dossier : 
   * All : CamelCase _**avec**_ première majuscule (exempleDeVariable)






