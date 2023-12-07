# 1. Analyse
## Description
Une fois que le client aura upload une carte sur le site il devra pouvoir le mettre à disposition de ses joueurs. Pour ce faire, il aura la possibilité de rendre chacune de ses cartes accessibles en les liant à un QRCode qu'il pourra distribuer à ses joueurs ou l'imprimer pour l'afficher dans son terrain.

L'intérêt de rendre les cartes accessible via un QRCode au lieu d'une application dédiée est que cela les rend plus facile d'acces vu que tout smartphone moderne ont un navigateur installé dessus. Cela veut dire que les joueurs ne doivent pas s'embêter à télécharger une appli et peuvent plus vite être prêts à jouer. Un obstacle en moins à l'utilisation fera en sorte que plus de joueurs l'utilisent.

Sur la page liste de cartes, chaque carte a un bouton menu, une des options de ce menu est "Publier". En cliquant dessus l'utilisateur aura accès a un dialogue qui lui permettra de paramétrer la publication de la carte (écrire us pour, map statique/dynamique/groupe etc). A la fin de ce dialogue, il pourra valider la publication. Par la suite, l'option publiée sera remplacée par "option publication". Cette option lui permettra de consulter le qrcode, le télécharger et mettre cette carte hors-ligne.

En scannant le qrcode le joueur sera amener a un siteweb qui affiche la carte selon les parametres de la publication. Ces parametres sont le type d'affichage : statique ; dynamique/groupe.

## Maquette:
Menu Popup de la US 27 qui contient le bouton publier qui deviendra ensuite "parametres publication"
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/6ea3712b-da92-492a-8f1f-6989ca124a12)

Menu popup des parametres de publication
![image](https://github.com/AlassaneWone/RoomMapping/assets/116933854/10245092-e3aa-4c0f-95ad-c242cff00290)

## Critères d'acceptation
### Validation fonctionnelles
Lorsque l'utilisateur connecté clique sur le bouton "publier" dans le menu d'une carte sur la page "Mes cartes", un menu popup s'affiche dans lequel il peut selectionner des options de publication de sa carte. Une fois qu'il a selectionner les options necessaire et qu'il clique sur "Valider", le popup se ferme et le bouton publier dans le menu de cette carte sera maintenant un bouton "option publication". 

En cliquant sur le boutou "option publication", l'utilisateur verra un popup avec deux onglets. Un onglet "QRCode" qui affichera le QRCode de la publication et un onglet "Parametre" qui lui redonnera les options de parametres de la publication et qui lui permettra de mettre cette carte hors-ligne.

En scannant le QRCode, un utilisateur sera renvoyer vers une page affichant la carte selon les parametres specifier.

Dépendances Techniques
Prérequis
L'utilisateur doit être authentifié
L'utilisateur doit posséder une carte d'un terrain dans la db
Endpoints API :
Requète POST:

'api/qrcode/' Permet d'ajouter un qrcode à une carte dans la db
Impact sur la DB
Utilisation de la db en écriture avec un POST pour ajouter un qrcode en db ainsi que de changer le flag published à true

Requète PUT:

'api/qrcode/' Permet de changer un qrcode d'une carte dans la db
Impact sur la DB
Utilisation de la db en écriture avec un PUT pour changer un qrcode en db

Requète DELETE:

'api/qrcode/' Permet de mettre hors-ligne une carte en changeant le flag published a false dans la db