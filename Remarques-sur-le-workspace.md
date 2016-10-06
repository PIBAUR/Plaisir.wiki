##1) Remarques sur le workspace  /Sébastien Dignoire, 

>Pour compiler le workspace du git la première fois, on est obligé de compiler le package
scenario_msgs avant de compiler le reste, car beaucoup de package dépendent de celui-ci.

>```
$ catkin_make –pkg scenario_msgs
$ catkin_make
>```
>La prise en main du projet n'est pas évidente, car il n'existe aucune documentation
expliquant la structure mise en place.
>Il faudrait un document expliquant le fonctionnement du réseau comprenant le master et
les robots. Comment l'adressage des IP est-elle faite?
Si des variables d'environnement n'existant pas dans ROS sont ajoutées, il faut veiller à
expliquer leur usage et utilité pour faciliter la prise en main du projet par un utilisateur
lambda de ROS.

>En fonction des tâches à réaliser : création d'une carte, création d'un scénario,
planification, suivi de trajectoire, il faut expliquer la configuration à utiliser, les paramètres
permettant que cela fonctionne, les commandes à lancer et ce qu'elles font.



