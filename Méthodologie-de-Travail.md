# Méthodologie

## Agile/scrum
Sprint d'une semaine. Sprint review chaque mercredi a 13h.
Répartion des taches le jeudi.

## Rôles
### Product owner

Euan Cockburn

### Scrum Master

Tournante par semaine sur base de cet ordre :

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
Nous avons monter un server "Projet d'intégration". Ce qui nous permet d'avoir des channels de discutions pour différents sujets et autres problématiques.

## Organisation du code
Le code est organisé de manière à que chaque épics soit représenté par un dossier et dans ces épics nous y retrouvons d'autres sous-catégories qui définisse dans des parties de l'épics.

* Linter:
   * React: ESLint
   * Python: PyLint

* Paramétrages :

## Git

### Branches

Nous avons la branche `main` qui est une la branche principale du projet. Elle est la plus stable de tous et la plus aéré. Tout est fonctionnel sur cette branche.

Puis nous avons 3 branches qui représentent nos 3 épics.
Ensuite à partir de ces 3 branches nous pouvons créer des sous branches en fonction de nos besoins (US, TT, ...). Ce sont des sous branches qui sont de petite ou de moyenne ampleur.

### Pull Resquest

A chaque fois que l'on voudra merge une branche dans l'autre branche. Nous devrons effectuer une pull request pour qu'au moins que l'un d'entre nous la vérifie. Ce qui peut arriver est que plusieurs personnes peuvent vérifier une pull request.
Pour merge dans la branche `main`, il faut qu'au moins 2 personnes fasse une review de  la pull request avant de la merge.

### Commits

Les noms des commits 

## Convention de Nommages

#### Variables
   * Python: _
   * Javascript : Commence par une minuscule puis CamelCase

#### Fonctions: 
   * Python: _
   * Javascript : Commence par une minuscule puis CamelCase

#### Class : 
   * Python : Commence par une Majuscule puis CamelCase
   * Javascript : Commence par une Majuscule puis CamelCase

#### Fichier: 
   * Python : Commence par une minuscule puis CamelCase
   * Javascript: Commence par une minuscule puis CamelCase 
                 Sauf les Component :Commence par une Majuscule puis CamelCase
#### Dossier : 
   * All : Commence par une Majuscule puis CamelCase






