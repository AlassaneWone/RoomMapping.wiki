## US n° 15: Alassane Wone - Possibilité d’annoter une carte (dessin)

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