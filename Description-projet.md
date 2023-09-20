# Description Bref

Le projet se base principalement autour d'un module LiDAR. Ce module permet de mesurer la distance dans un rayon de 360 degrés autour de lui a une distance de 12 metres. Ce module nous permetra de créer de facon dynamique des cartes 2d d'environnement. Le but final serait d'avoir ce module monter sur un robot qui se promenerait sur le lieu en question.

# Problématique

Le proprietaire d'une société d'airsoft souhaiterais pouvoir créer, de manière dynamique, des plans de zones désaffectées dans le but de pouvoir cartographier un possible terrain d'airsoft. Son besoin serait de pouvoir planifier dans un premier temps efficacement une future zone de jeu dans des lieux n'ayant pas de plan existant et ensuite de pouvoir fournir a ses joueurs un plan 2d du terrain pour améliorer leur expérience de jeu.

# Technologie Intégrer

* Electronique
LiDAR, Micro controlleur (raspberry pi)

* Backend
Recevoir et traiter données LiDAR, génerer rendu visuelle, stocker map deja creer

* Frontend
Afficher données en temps réel, consulter map créer, controler robot
