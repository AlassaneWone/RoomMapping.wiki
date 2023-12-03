# US n°11: Demaiffe Maxence - Stockage d’une carte avec description depuis le frontend de l’interface opérateur.   

## 1. Analyse de la US individuelle

### Description

En tant qu'opérateur je souhaite pouvoir envoyer mes images avec des informations complémentaires. L'image sera stockée dans un bucket s3 et les informations complémentaires(nom,date,lieu,url) seront stockés dans un Cloud Firestore, offrant ainsi une solution complète pour la gestion des données. Cette fonctionnalité facilite la récupération ultérieure des cartes enregistrées, répondant ainsi à divers besoins opérationnels.      

### Critères d'Acceptation

- Avoir un onglet dans l'interface opérateur dédié à l'upload.
- Pouvoir remplir un formulaire avec les données et la map.
- Pouvoir envoyer la map sur le bucket et le cloud Firestore afin de les récupérer ultérieurement.

### Dépendances Techniques

   <ins>**Dépendances à d'autres US**</ins>  

Cette US dépend de l'US 10 pour récupérer les maps traitées avant de les upload. Cet US récupère aussi l'interface opérateur de l'US 5.  

   <ins>**Endpoints API**</ins> 
 
Il y a pas d'appel à l'API car tout ce fait en local

   <ins>**Impact sur la DB**</ins> 

Création de nouvelles maps pour l'utilisateur dans cloud firestore et ajout de nouveau fichier map dans le bucket.

   <ins>**Librairies Utilisées**</ins> 

- os
- tkinter
- tkinter.ttk
- tkinter
- tkcalendar
- tkinter
- PIL
- boto3
- dotenv
- google.cloud.firestore_v1   

### Apparence / Layout
   <ins>**Emplacement**</ins>

Vous pouvez retrouver l'onglet upload dans `Upload`. Ce qui vous amènera dans un autre onglet.   

   <ins>**Maquettes**</ins>  

> Image maquette :   
![image](https://github.com/AlassaneWone/RoomMapping/assets/115147258/fc5a74f6-6605-41be-af9d-07b24de9e04d)   


### Poids de l'US  

`Estimé` : 10  
`Réel` : 15 

### Découpage en taches
- [x] Création de l'onglet Upload.
- [x] Création d'un formulaire dans l'interface graphique.
- [x] Récupération des données du formulaire.
- [x] Afficher l'image choisie dans la partie de droite de l'interface.   

## 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec-my.sharepoint.com/:v:/g/personal/he202160_students_ephec_be/Eff1WUgPObNBjWmSYE_ditsB0jtP_avXEOvQvwaLgQzvGQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=XBw3At)

## 3. Bilan

### Qualité de la réalisation

l'US à bien été réaliser. J'ai bien utiliser les librairies choisies ce qui à aider dans sa conception. L'US est fonctionnelle et peu être implémentée. Pour améliorer la qualité dans le futur, je pourrais retravailler l'interface afin d'avoir quelque chose de plus propre mais ce n'est pas du tout une priorité dans le moment.   

### Difficultés rencontrées

La complexité de l'US se trouvait pour moi dans le réapprentissage de python qui m'a pris un certain temps d'adaptation n'en ayant pas fait depuis longtemps. Mais également dans l'upload même de l'image et la gestion des credentials avec aws et cloud firestore qui m'ont posé quelques problèmes.
Mais dans l'ensemble je n'ai jamais été bloqué longtemps sur un même point.