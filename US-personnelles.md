# Bilan des implémentations individuelles d'US

***

## US n°5: Bonheure Antoine - Afficher les données du lidar dans un radar sur l'interface opérateur.


[Description complète de l'us](https://github.com/AlassaneWone/RoomMapping/wiki/US-n%C2%B05:-Bonheure-Antoine-%E2%80%90-Afficher-les-donn%C3%A9es-du-lidar-dans-un-radar-sur-l'interface-op%C3%A9rateur.)    

***

## US n°11: Maxence Demaiffe - Stockage d’une carte avec description depuis le frontend de l’interface opérateur.


[Description complète de l'us](https://github.com/AlassaneWone/RoomMapping/wiki/US-n%C2%B011:-Maxence-Demaiffe)   

***

## US n°13: Julien Claerhout - Donner la possibilité au client (propriétaire de terrain d'airsoft) de modifier une carte via l'application web

[Description complète de l'us](https://github.com/AlassaneWone/RoomMapping/wiki/US-n%C2%B013:-Julien-Claerhout)  

***

## US n° 15: Alassane Wone - Possibilité d’annoter une carte (texte, dessin)

<details>
<summary>Description et aspects techniques</summary>

### Description, intérêt et objectif

En tant que joueur d'airsoft, je souhaite avoir la capacité d'annoter et de dessiner sur les cartes des terrains afin de mieux communiquer avec mon équipe.

Cette fonctionnalité permettra aux joueurs de d'avoir à disposition un outils de dessin et d'insertion de texte des cartes préalablement créées.
Ils pourront dessiner et/ou écrire en différentes couleurs et tailles, effacer et afficher ou non les dessins/textes des autres joueurs.

### Critères d'Acceptation

- L'utilisateur peut choisir une couleur d'annotation.
- L'utilisateur peut choisir la taille d'écriture ou de dessin.
- L'utilisateur peut dessiner sur une carte.
- L'utilisateur peut écrire sur une carte.
- L'utilisateur peut effacer ses annotations.
- L'utilisateur peut afficher/cacher les annotations des autres joueurs.

### Dépendances Techniques

`Prérequis` :

- L'utilisateur doit appartenir à un groupe de partie.
- L'utilisateur avoir accès à la carte.


`Endpoints API` :

- Récupérer la carte d'un terrain donné :

> Endpoint : GET /carte/{carteId}
> 
> 
> Description : Récupère une carte spécifique d'un terrain d'airsoft spécifique.
> 
- Mettre à jour les nouvelles annotations de l'utilisateur et des autres joueurs de son équipe :

> Endpoint : PUT /carte/{carteId}
> 
> 
> Description : Permet de mettre à jour les annotations sur la carte , y compris des autres joueurs.

<ins>**Maquettes**</ins>  

(inséré une maquette ici)

</details>

### 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](#)

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso Euan Cockburn

### 1. Analyse de la US individuelle
# Description, interet et objectif
Une fois que le client aura upload une carte sur le backend il devra pouvoir le mettre a disposition de ses joueurs.
Pour ce faire il aura la possibilite de rendre chacune de ses cartes accessible en les liants a un QRCode qu'il pourra
distribuer a ses joueurs ou l'imprimer pour l'afficher dans son terrain.

L'interet de rendre les cartes accesbible via un QRCode au lieu d'une application dedier est que cela les rends plus facile
d'acces vu que tout smartphones moderne ont un navigateur installer dessus. Cela veut dire que les joueurs ne doivent pas
s'embeter a telecharger une appli et peuvent plus vite etre pret a jouer. Un obstacle en moins a l'utilisation fera
en sorte que plus de joueurs l'utilise.

Sur la page liste de carte, chaque carte a un bouton menu, une des options de ce menu est "Publier". En cliquant 
dessus l'utilisateurs aura acces a un dialogue qui lui permettra de parametrer la publication de la carte (ecrire us pour
, map statique/dynamique/groupe etc). A la fin de ce dialogue il pourra valider la publication. Par la suite, l'option
publier sera remplacer par "option publication". Cette option lui permettra de consulter le qrcode, le telecharger et
mettre cette carte hors-ligne.



### 2. Présentation de la US individuelle

### 3. Bilan

**Qualité de la réalisation**

**Difficultés rencontrées**  

***

## US perso Justin Hespel Louis

### 1. Analyse de la US individuelle
[Description complète de l'us](https://github.com/AlassaneWone/RoomMapping/wiki/US-n%C2%B017-Justin-HESPEL-LOUIS-%E2%80%90-Donner-la-possibilit%C3%A9-au-client-de-cr%C3%A9er-des-matchs) 

### 2. Présentation de la US individuelle

[Lien de la vidéo de présentation de l'us](https://ephec.sharepoint.com/:v:/r/sites/Projetdintgrationtudiants2023-G5-RoomMapping/Documents%20partages/G5-RoomMapping/Vid%C3%A9o%20US%20perso/Us%20Perso-Justin-Hespel-Louis.mp4?csf=1&web=1&e=5FUaBb)


### 3. Bilan

## Qualité de la réalisation

Je suis satisfait de la réalisation de cette US car elle est fonctionnelle et répond aux critères d'acceptation.

## Difficultés rencontrées

Je n'ai pas eu de difficultés particulières lors que la création de cette US