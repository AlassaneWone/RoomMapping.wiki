Pour notre backend nous avons choisi de travailler en python. Nous allons l'utiliser principalement pour le traitement des mesures pris par le lidar et il nous semble donc intéressant d'utiliser le langage le plus populaire pour ce sujet.

### Choix framework backend [^1]

Les quatre grands choix de framework de backend qui permettent du développement web son Django, Flask, Cherrypy et Turbo Gears.

TurboGears et Cherrypy ne sont pas suffisamment documentés alors nous les évitons. Le choix se fait donc entre Django et Flask. Django permet un développement rapide et est documenter d'une façon adapter au débutant. La courbe d'apprentissage est abrupte par contre.

Flask ne permet pas un développement aussi rapide de MVP mais est adapter au projet de petite envergure tout en étant évolutif (scalable).

Nous allons utiliser Django pour le développement rapide de MVP ainsi que l'intérêt éducatif.

[^1] https://code.pieces.app/blog/the-top-4-python-back-end-frameworks-for-your-next-project#:~:text=The%204%20following%20backend%20web,pros%2C%20and%20cons%20for%20each.