Sébastien Dignoire,

>Les algorithmes de contrôle pour calculer un chemin tout en évitant des obstacles mobiles fonctionnent, cependant pour que >le résultat soit parfait il faut que le robot est une connaissance parfaite de sa position dans la carte à tout instant. >Sur ce point quelques problèmes persistent. A ce jour ce calcul de la position est réalisé par le serveur à l'aide d'un >algorithme appelé AMCL. Cet algorithme dépend de beaucoup de paramètres pas toujours simple à régler. 

>Les différentes pistes pour améliorer ce point sont donc de régler comme il faut les paramètres d'AMCL, ou alors d'utiliser >Gmapping à la place si il est possible de lancer uniquement la partie localisation et pas mapping, ou encore de migrer le >calcul de localisation AMCL sur les robots pour éviter des problèmes de communication liés au wifi saturé par les 7 robots.



 