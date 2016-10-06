1) Introduction

Maintenant que la carte est créée et que le robot arrive à se repérer dans celle-ci, il est
possible de se déplacer d'un point à un autre dans le monde. Pour cela nous allons utiliser
le nœud move_base.

Pour lancer move_base il suffit de taper dans un terminal :
$ roslaunch navigation_complete move_base_digitalarti.launch robot:=00

2) Description

Ce nœud utilise des fichiers de config présents dans navigation_complet/config. Pour
l'instant ces fichiers .yaml possède en dur les paramètres du robot00, par exemple
/robot00/scan. Il faudrait donc remaper ces paramètres pour que cela fonctionne avec tous
les robots.

Dans les fichiers de config il y a tout d'abord move_base.params.yaml qui contient
quelques paramètres sur le contrôleur.

Il y a aussi global_costmap_params.yaml et costmap_params.yaml qui respectivement
définissent les paramètres de la costmap global, c'est à dire, les obstacle fixent
appartenant à la carte tout entière, et les parmètres de la costmap local, c'est-à-dire, les
obstacle appartenant à la carte dans un petit rayon autour du robot. Dans la local, les
obstacle dynamiques telle qu'une personne se déplaçant devant lui vont être pris en
compte, alors que la global, elle, ne met pas à jour les obstacles vus par le laser en temps
réel.

Ici, on peut voir footprint : [ [-0,28, 0,18], [-0,28, -0,18], [0,28, -0,18], [0,28, 0,18] ] qui
correspond à la taille de l'écran du robot, exprimé en m dans le repère base_link.
Il y a aussi un expected_update_rate : 0,30 dans le plugin obstacles. Cela permet de
limiter le retard autorisé sur le topic /scan, comme j'en parlais précédemment.
Pour résumer : la costmap global est statique, identique quelle que soit la position du robot
et la présence ou non d'obstacle. Alors que la costmap local est dynamique, elle dépend
de la position du robot et de la présence de nouveaux obstacles qui n'appartiendraient pas
à la carte d'origine.

Il est possible de visualiser dans rviz les différentes costmaps. J'ai ajouté pour cela un
fichier dans navigation_complete/config navigation.rviz

Pour le lancer il faut taper dans un terminal :

$ roslaunch navigation_complete view_navigation.launch

On peut voir en jaune, la global costmap qui correspond à la carte d'origine, et en bleu la
local costmap qui représente les obstacles dynamiques situés dans un rayon de 3m
autour du robot.

3) Envoie d'une consigne de position

Maintenant il est possible d'envoyer une consigne de destination dans la carte au robot.
Dans rviz on peut cliquer sur « 2D Nav Goal », on choisit la destination en cliquant dans la
carte et en orientant la flèche dans la direction souhaitée pour le robot.
On peut alors voir la trajectoire trouvée s'afficher sur la carte. Si l'on se place en cours de
route sur la trajectoire du robot, celui-ci doit réussir à nous éviter en recalculant un
nouveau chemin.

Sur cette image on peut voir le chemin trouvé qui évite les obstacles statiques mais ne
prend pas en compte le footprint du robot. Dès que le robot sera trop proche d'un
obstacle, il recalculera son chemin pour les éviter.
Il est évidemment possible d'envoyer une consigne de position dans la carte sans utiliser
rviz. Il suffit de publier un MoveBaseGoal sur le topic /move_base/goal.

J'ai mis un exemple dans navigation_complete/src/move_base_example.cpp, que l'on
peut tester en tapant :

$ rosrun navigation_complete move_base_example