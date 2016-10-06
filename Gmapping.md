>Il existe différentes méthodes sous ROS pour réaliser un SLAM. Le SLAM (Simultaneous
Localization And Mapping) est un algorithme permettant donc de construire une carte de
l'environnement perçu par le robot en même temps qu'il se localise dans celle-ci.

Les 2 principales méthodes sont : HectorSlam et Gmapping. La grande différence entre
ces 2 méthodes est que Gmapping construit la carte en utilisant les données du laser mais
aussi l'odométrie calculée par le robot, ce qui n'est pas le cas de HectorSlam. Même si il
est possible d'utiliser laser_scan_matcher pour simuler une odométrie. Les résultats avec
l'une ou l'autre des solutions varient en fonction du type d'application dans lesquelles on
les applique.

Dans le cas de digitalarti, l'odométrie devant être rigoureuse pour connaître à tout instant
sa position dans le monde, il me semble pertinent d'être capable de créer une carte avec
Gmapping.

J'ai créé un nouveau package navigation_complete contenant un fichier README.txt
résumant le fonctionnement de ce package, un dossier config contenant des fichiers de
config pour les différentes applications ainsi qu'un dossier launch contenant les launch
files.

Ce package contient gmapping.launch, un fichier permettant de lancer gmapping avec des
paramètres adaptés à notre utilisation.

Pour lancer gmapping, il suffit de taper dans un terminal du master :

$ roslaunch navigation_complete gmapping.launch robot:=00

si on utilise le robot00 par exemple.

On peut ensuite télé-opérer le robot en utilisant

$ roslaunch gui_controller run.launch robot:=00

Une fois que la carte semble complète il n'y a plus qu'à la sauvegarder en tapant :

$ rosrun map_server map_saver -f ~/catkin_ws/maps/expo104

ou 'expo104' , par exemple, est le nom du fichier que l'on va créer.
Normalement à ce point, deux fichiers viennent d'être enregistrés dans le dossier
~/catkin_ws/maps. Le premier est expo104.pgm qui est un fichier image représentant la
carte. Et le second est expo104.yaml qui est un fichier de config contenant principalement
l’échelle de conversion pixel/mètre et la position d'origine du robot dans la carte.
Vous pouvez alors couper gmapping en faisant un Ctrl+C dans le terminal où
gmapping.launch a été lancé.

Si vous souhaitez que cette nouvelle carte soit utilisée par le master comme
environnement de travail alors il faut taper dans un terminal :

$ rosrun map_server map_server ~/catkin_ws/maps/expo104.yaml

Ou alors relancer le master avec la commande :

$ bash ~/catkin_ws/run/robot/launch_master.sh

en faisant attention que arg « map » corresponde bien à votre nom de carte « expo104 »,
par exemple, dans le fichier ~/catkin_ws/src/robot/launch/init_global.launch