# US n°5: Bonheure Antoine - Afficher les données du lidar dans un radar sur l'interface opérateur.

## 1. Analyse de la US individuelle

### Description

En tant que opérateur je souhaite avoir une vue de ce que voit le lidar afin de visualiser l'environnement. Cette étape permet de mettre en graphique les données du lidar et d'avoir une vue sur ce qu'il y a autour. Les données ont 3 variables (degrés, distance, confiance) qui doivent être représenter dans une graphique à 360°, avec une distance de maximum 12 mètres et une palette de couleur pour représenté la confiance du lidar en ces données. Cette étape prend en compte qu'on a un exemple de données qui viennent du lidar. La connexion entre le lidar et l'interface ce fait dans une autre user stories.

### Critères d'Acceptation

- Accéder à la page du graphique
- Afficher le graphique ( le radar sans les points)
- Afficher les points de l'exemple
- Afficher un à un les paquets de points.

### Dépendances Techniques

   <ins>**Dépendances à d'autres US**</ins>  

Cette us dépend de la TT n°4 **->** Prendre en main le LiDAR.  

Cette tache technique dois être effectué avant au vu des des besoins. Prendre en main le lidar à pour objectifs de voir comment fonctionne le lidar mais aussi de créer un mock (exemple de données). C'est cette dernière partie qui nous intéresse. Les données vont permettre de faire un exemple et de démontrer que cette US fonctionne.
Dans le cas présent, la connexion entre le lidar et l'ordinateur (programme) n'est pas utile et peut se faire dans une autre US.

   <ins>**Endpoints API**</ins> 
 
Il y a pas d'appel à l'API car tout ce fait en local

   <ins>**Impact sur la DB**</ins> 

Il y a pas d'impact sur la base de données car tout ce fait en local

   <ins>**Librairies Utilisées**</ins> 

- python
- numpy
- tkinter
- tkinter.ttk
- mathplotlib

### Apparence / Layout
   <ins>**Emplacement**</ins>

Vous pouvez retrouver le radar dans l'onglet `Radar`. Ce qui vous amènera vers une autre page. Celle-ci comprendra le radar et le bouton `Exemple` qui vous donne un exemple de données. 

   <ins>**Maquettes**</ins>  

> Image maquette initial:
<img src="https://github.com/AlassaneWone/RoomMapping/assets/114523210/489109da-5d6a-4ad4-9a11-83b55d6c33d3" width="600" height="700">  

  
  
> Image maquette final:
<img src="https://github.com/AlassaneWone/RoomMapping/assets/114523210/fde09b45-dd18-4ed9-a21d-44804344012c" width="600" height="600">

### Poids de l'US  

`Estimé` : 20  
`Réel` : 30  

Il y a eu un changement de technologie qui n'est pas compter dans le poids de l'US.

### Découpage en taches
- [x] Accéder à la page du graphique
- [x] Afficher le graphique ( le radar sans les points)
- [x] Afficher un point sur le radar
- [x] Afficher les points de l'exemple
- [x] Afficher un à un les paquets de points. 

## 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec-my.sharepoint.com/:v:/g/personal/he202146_students_ephec_be/EWx4Om99NtxMkKs-slT7oQ8Bl3_7EM69vhucrPzRNgLHhg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=EM2grc)

## 3. Bilan

### Qualité de la réalisation

Dans l'ensemble, l'US a bien été réalisé. J'ai réussi à comprendre les différentes modules et librairies utilisés. Le rendu est fonctionnel et prêt à être implémenter. J'ai mis en place un fonction pour rendre l'utilisation plus facile et la manipulation des données pour celui qui fait en sorte de faire la connexion entre le lidar et le programme. 

### Difficultés rencontrées

Le plus compliqué dans cette US était d'intégrer la librairie matplotlib dans une fenêtre tkinter. Ce qui rend la tache plus difficile était que je devais passer par une autre librairie canvas qui intègre les deux. Pour cette réflexion, j'ai du comprendre ce que me renvoyait exactement en détails matplotlib pour le modifier en canvas et l'afficher dans tkinter. 
Un deuxième point complexe était de prendre les données et de les traiter pour qu'il corresponde au format que prend la fonction dans maplotlib. 