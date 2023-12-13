# Sprint 1
<details>

## Sprint Planning Meeting

![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/fbeedc97-f687-4e86-bcf2-3c58d4afdbec)

Quand une tache avec la fonction `wiki` ou `TT` n'est pas assigné. Cela signifie que la tache a été réalisée par tout le monde. Tout le monde a modifié ou au moins une fois le document.

Quand une `Us` n'est pas assignée. Cela signifie que la US n'a pas été assigné à une personne. La US sera assigné lors du Sprint planning.

## Weekly Scrum Meeting

Mercredi 04/10/2023
- Faire en sorte que les veilles données disparaisse dans le temps
- Cleaner l'app 
- Rajouter des tests
- Rajouter des boutons 
- Rajouter la connexion au frontend
- Faire en sorte d'ajouter des fonctionnalités pour la beauté de la chose et la praticité
- Mettre en transparence en fonction de la confiance donné du lidar
- Faire des comparaisons de différentes technologies et autres
- Finir la partie 5 et 6 du wiki

  ### Pour le Sprint 2 :
- Mettre quelques-uns sur l'espace client
- Taper les cartes vers un site distant pour stocker les maps pour afficher 
- Améliorer l'apparence de l'affichage du frontend
- Carte en SVG(Scalable Vector Graphics)
- Avoir un robot fonctionnel 

## Sprint Review

Pour le sprint review:
* Nous avons expliqué que nous avons mis en place les différents éléments de communication et les outils pour le projet.
* Nous avons expliqué notre projet devant la classe et devant les professeurs. 
* Nous avons montré la communication entre le lidar et le frontend par le biais d'un web socket. Cette démonstration a tourné en local. 
* Nous avons expliqué que nous allions avoir une partie opérateur qui tournera en local. Ce qui donnera que l'opérateur manipulera le robot dans un réseau local. Ensuite, nous avons une partie utilisateur ou le client pourra consulter les plans sur un site web ou une application web dans le futur. 

## Sprint Retrospective
Ce que nous devons modifier :
- Après le sprint review, nous avons réfléchis à ce qu'il se passait entre le lidar et le frontend opérateur. Nous passions sur un serveur ou il y avait kafka puis passion dans le frontend pour les données étant afficher. Tout ces transmission était effectué avec du web socket.
Mais vu que nous avons changés d'avis pour le faire tourner l'espace opérateur en local. Le système de passer par un serveur externe est complètement obsolète. Une raison pour laquelle nous avons décidé de changer étant que sur les terrains de airsoft nous n'avons pas à tout moment de réseau. 
Ce qui nous pousse à  créer un réseau local par une antenne qui serai placé sur le robot afin de transmettre les données et les informations au robot.

Ce que nous avons réfléchis à changer:
- Pour le frontend opérateur, nous avons décidés de mettre l'interface en python pour garder une homogénéité avec ce qu'il y a dans le robot. Tout l'interface sera effectué dans une environnement local. La raison étant que le réseau, il n'y en a pas partout particulièrement dans le bâtiments isolés. 

</details>

# Sprint 2   
<details>
  
## Sprint Planning Meeting
![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/2d9b7fc7-53af-465f-b16b-c533f401d43b)

Quand une tache avec la fonction `wiki` ou `TT` n'est pas assignée. Cela signifie que la tache a été réalisée par tout le monde. Tout le monde a modifié au moins une fois le document.

Quand une `Us` n'est pas assignée. Cela signifie que la US n'a pas été assigné à une personnes. La US sera assigné lors du Sprint planning. 

## Weekly Scrum Meeting

Il n'y pas eu de réunion avec tout le groupe mais certaines personnes se sont réunies pour discuter des différents éléments à poursuivre. Chaque personne s'est réunis au moins une fois avec une autre personne.

## Sprint Review

Pour le sprint review: 
* Nous avons expliqué notre projet devant les professeurs. 
* Nous avons montré le robot monté et la jambe réparé. Ce qui signifie que la hanche a été imprimé en 3D. 
* On a assemblé le robot avec ces différentes pièces vu qu'il était totalement dépourvu de pièces.
* Nous avons effectué une première esquisse du site internet de notre projet. Il y a une page qui montre la liste des cartes. 
* Il y a eu un changement de langage pour le coté opérateur. Donc une refonte totale de l'application de l'opérateur afin de pouvoir l'utiliser dans un environnement local.
* Nous avons aussi démontré qu'il y a eu une avancée sur le bucket avec les images.
* Il y a eu des recherches qui ont été faite sur les différentes taches ou US. 


## Sprint Rétrospective

* La réflexion de kafka est qu'on abandonne cette technologie pour une autre qui s'appelle ROS. C'est aussi un choix car au niveau opérateur nous sommes passés en local. Ce qui change la vision du programme et de son implémentation. Il y a encore des recherches à effectuer pour voir si nous savons l'utiliser de manière à implémenter la connexion entre le robot/lidar et l'espace opérateur.
* Les recherches ont donné des résultats pour les parties en difficultés. Les personnes doivent coder pour avoir un avancement de leur cotés.
* Certaines personnes ont eu des difficultés dans leurs taches ou US. Elles ont été réassignées à d'autres taches et d'autres personnes ont été assignées à leurs taches.


</details>


# Sprint 3   
<details>
  
## Sprint Planning Meeting

![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/2d9b7fc7-53af-465f-b16b-c533f401d43b)

Quand une tache avec la fonction `wiki` ou `TT` n'est pas assigné. Cela signifie que la taches a été réalisé par tout le monde. Tout le monde a modifié ou au moins une fois le documents.

Quand une `Us` n'est pas assignées. Cela signifie que la US n'a pas été assigné à une personnes. La US sera assigné lors du Sprint planning.  

## Weekly Scrum Meeting  

Lundi 30/10/2023

Il y a eu une répartition des taches pour les vacances et un daily scrum meeting avec les membres pouvant y assister afin d'avoir une meilleure idée de l'avancement de chacun. Après les vacances nous en avons déduit que le daily scrum meeting était trop dur à tenir avec l'emploi du temps de chacun. Finalement nous préférons nous tenir à une réunion par semaine ce qui est plus productif, permet aux personnes à travailler à leur aise et de ne pas être mis sous pression.   

  ### Pour le Sprint 4 :
 - Finalisation du robot
 - Authentification sur l'interface client
 - Finalisation du radar
 - Transformation des données du lidar en maps
 - Intégrer les images dans un stockage

## Sprint Review

Pour le sprint review: 
* Nous avons expliqué notre projet devant les professeurs. 
* Nous avons montré le robot avec sa hanche réparé. Il est possible de le faire bouger et marcher mais il y a une petite faiblesse sur l'un des cerveau moteur qui devra être remplacer.
* Après la première esquisse du site internet, une partie de l'authentification a été mise en place. La création d'utilisateur et les différents bouton de connexion.
* Du côté opérateur, nous avons pu remontré la démonstration que nous avions faire en fin de sprint 1 sans faire la connexion avec le lidar mais avec un mock de données du lidar. Un professeur nous à conseiller de modifier les couleurs pour que cela soit plus visuelle et plus clair.
* Il y a eu des recherches qui ont été faite sur les différentes taches ou US.

## Sprint Rétrospective

* Nous avons réfléchis à l'hébergement du site internet. Nous avons voulu hébergé notre site sur une hébergeur Vercel que nous connaissons bien mais il était difficile d'hébergé avec du Réact Native donc nous devons modifier notre interface pour le faire en Réact.
* La mise en œuvre de l'implémentation de la création d'image de maps est encore très complexe. Nous utilisons Ross qui est un système complexe qui nous demande plus de temps à comprendre et à implémenter.
* Explication des difficultés sur la configuration du bucket à tout le groupes. (Résolu peu après)   

</details>


# Sprint 4   
<details>
  
## Sprint Planning Meeting

![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/2c143351-5ac8-42ec-aaf2-fc7be9583954)

Quand une tache avec la fonction `wiki` ou `TT` n'est pas assigné. Cela signifie que la taches a été réalisé par tout le monde. Tout le monde a modifié ou au moins une fois le documents.

Quand une `Us` n'est pas assignées. Cela signifie que la US n'a pas été assigné à une personnes. La US sera assigné lors du Sprint planning. 

## Weekly Scrum Meeting

Nous n'avons pas fait de Weekly scrum. Avec la communication de tout les jours nous avons vu que tout le monde avance bien. Donc chacun à avancer de son coté qui a donné un bon résultat.

## Sprint Review

Nous avons présenté ce que chacun a fait pendant ce sprint qui a globalement bien avancer.

- Julien a terminé plusieurs US et doit terminer sa US perso. La gestion des utilisateurs est terminé (création, connexion, suppression). Tout ce qui est modification se trouvera dans d'autres US non prioritaire. 
- Maxence a terminer l'upload des images de l'espace opérateur dans le bucket et des données dans la database. De plus, il a mis en place la connexion bucket et database pour l'Epic Client. La structure de la database et du bucket ont été terminé et fonctionne avec toutes les US.
- Justin s'est concentré sur Ross qui est un système complexe. Il a fait beaucoup de tests de Ross. Il a aussi commencé sa US perso et doit la terminer.
- Alassane est sur sa US perso. Il a fait la moitié de sa Us mais il a encore des difficultés sur les traits et la connexion entre les users d'une même session et la liaison avec le backend.
- Antoine a terminé des US complémentaires et sa US perso. Il se concentre sur la connexion entre le lidar et l'espace opérateur.
- Euan 

## Sprint Retrospective

- Ross est un système complexe. Justin a eu très peu de réussites.
- Alassane a eu des problème sur des paquets de données des traits. Doit continuer son US perso pour la finir.
- Julien, globalement le sprint à bien été. Terminer sa US Perso. Va aider Justin pour l'implémentation de Ross(création de map).
- Maxence avance bien sur son US perso et sur le bucket  et dois finaliser sa US
- Antoine a terminer des US complémentaires à sa US perso et va faire la connexions entre le lidar et l'interface opérateur.
- Euan

- Mauvaise communication sur la structure de la database Firestore
   Solution: Demander plus d'explication aux autres membres du groupes sur une composante du projet quand elle n'est pas bien défini avant de se lancer dans une implémentation
- Urgent : Compléter Wiki (testing, sécurité, hébergement, GDPR, Déploiement et devops, RSE, A mettre en avant, manuel d'installation, ressources)
- Cloturer l'implémentation US perso pour jeudi 30/11
- Cloturer les wikis et vidéos des US perso pour le weekend du 2/12  

### En terme de vélocité

`63 points` avaient étaient attribué lors du sprint planning meeting.  
L'équipe a été capable de réaliser réellement `94 points` durant le sprint.

</details>

# Sprint 5   
<details>
  
## Sprint Planning Meeting

![image](https://github.com/AlassaneWone/RoomMapping/assets/114523210/012efc60-6c71-44fc-b2e6-ecd4460fcd9a)


Quand une tache avec la fonction `wiki` ou `TT` n'est pas assigné. Cela signifie que la taches a été réalisé par tout le monde. Tout le monde a modifié ou au moins une fois le documents.

Quand une `Us` n'est pas assignées. Cela signifie que la US n'a pas été assigné à une personnes. La US sera assigné lors du Sprint planning.  

## Weekly Scrum Meeting


## Sprint Review

Chaque personne a complété et réorganisé le wiki. 
* Julien a continué les fonctionnalités du front end. Il a terminé l'implémentation du téléchargement des carte, son US perso, la refonde du profil des utilisateurs et les test end-to-end.
* Maxence et Antoine ont intégré leurs deux parties (l'upload et le radar). 
* Justin a terminé sa US perso
* Alassane a terminé d'implémenté l'US Perso.
* Euan a commencé l'implémentation d'une démo pour la connexion entre le robot et l'espace opérateur.

## Sprint Retrospective

* La connexion via ROS entre le robot et l'espace opérateur et la création map via ROS est dans un domaine de compétences supérieur aux nôtres. Donc il faudrait implémenter la connexion d'un autre moyen pour pouvoir avoir une démo fonctionnel. Nous avons pensé de le faire via WebSocket.

* L'hébergement pose un problème pour le moment mais des personnes sont dessus pour résoudre ce problème. 

### En terme de vélocité

`135 points` avaient étaient attribué lors du sprint planning meeting.  
L'équipe a été capable de réaliser réellement `115 points` durant le sprint.

</details>  

# Vélocité  

`1 crédit -> 1 heure`

![image](https://github.com/AlassaneWone/RoomMapping/assets/115146900/0cd520d0-0d22-460a-91a7-e066fc58d1b7)

En faisant la moyenne de nos vélocités par sprint, la **quantité de travail qui peut être accomplie par notre équipe en 1 sprint** est de :

### **71 crédits**
