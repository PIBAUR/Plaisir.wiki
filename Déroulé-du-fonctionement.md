# descriptif des convention de numérotation --- 

////////////////////////////////////////////////////////////////////////////////////

**si " 6'ABC " 6= C'est l'étape**

////////////////////////////////////////////////////////////////////////////////////

**' ou " = Cela veut dire une autre version lancée**

////////////////////////////////////////////////////////////////////////////////////

**ABC indique les programmes lancés parallèlement par le programme précédent (exemple si "C" cela veut dire qu'il y a au total 3 programmes lancé parallèlement)**

////////////////////////////////////////////////////////////////////////////////////

# Topic :   /robotxx/cmd_vel
### donne : Les vitesses linéaires et angulaires en mètres  par seconde et  en radiant par secondes
### Ecrit part :
/robotxx/rplidar_watche_dog...............une vitesse nul
/robotxx/path_follower_chorégraphic...................la vitesse à jouer
/robotxx/robot_manager....................depuis les info de front_obstacle les vitesses corigées en cas d'obstacle
/robotxx/path_follower....................Si ne reçoit rien de choregraphic, la vitesse à jouer
### Lu part :
/robotxx/MD25
////////////////////////////////////////////////////////////////////////////////////

/**"Notre_Bon_Plaisir.sh"** sur le serveur général
/"Notre_Bon_Plaisir.sh" sur le serveur pour chaques robots
/_"Notre_Bon_Plaisir.sh"_ sur les robots

////////////////////////////////////////////////////////////////////////////////////

# 1er programme **"Notre_Bon_Plaisir.sh"**
chemin : Bureau
NODE ou PROGRAMME NAME = **"Notre_Bon_Plaisir.sh"**
main = lance l'interface
import 
### Ce qu'il fait : lance l'interface python ~/catkin_ws/run/Notre_Bon_Plaisir/__init__.py
////////////////////////////////////////////////////////////////////////////////////

# 2em programme **"Notre_Bon_Plaisir/__init__.py"** lancé par 1 
chemin : /home/artlab/catkin_ws/run/Notre_Bon_Plaisir
NODE ou PROGRAMME NAME = **"Notre_Bon_Plaisir"  __init__.py**
main = 
import 
### Ce qu'il fait : interface fonctions d'interface de démarrage de l'installation. Lance "gui/gui_Notre_Bon_Plaisir" ou modifier ou kill
////////////////////////////////////////////////////////////////////////////////////


# 3em programme **"gui_Notre_Bon_Plaisir"** lancé par 2
chemin : /home/artlab/catkin_ws/run/gui/
NODE ou PROGRAMME NAME = **"gui_Notre_Bon_Plaisir"**
main = 
import 
### Ce qu'il fait : programme qui lance rosrun installation_manager __init__.py
////////////////////////////////////////////////////////////////////////////////////


# 4Aem programme  **installation_manager/src/__init__.py** lancé par 3
chemin : /home/artlab/catkin_ws/src/installation_manager/src
NODE ou PROGRAMME NAME = **installation_manager/ __init__.py**
main = 
import 
### Ce qu'il fait : programme et lance  ping des robots pour voir ceux présents.
Lance 5AA: "python", "/home/artlab/catkin_ws/src/gui_execution_diagram/src/__init__.py"
lance 5AB: launch_robots.sh
////////////////////////////////////////////////////////////////////////////////////


# 4A'em programme **installation_manager/src/__init_info__.py** lancé par 3
chemin : /home/artlab/catkin_ws/src/installation_manager/src
NODE ou PROGRAMME NAME =  **installation_manager/__init_info__.py**
main = 
import 
### Ce qu'il fait : programme et lance  identique  à 4A installation_manager __init__.py mais avec la video en petit et l'affichage des infos
ping des robots pour voir ceux présents.
Lance 5AA: "python", "/home/artlab/catkin_ws/src/gui_execution_diagram/src/__init__.py"
lance 5AB: launch_robots_info.sh
////////////////////////////////////////////////////////////////////////////////////


# 5AA em programme **"gui_execution_diagram/src/__init__.py"** lancé par 4
chemin : /home/artlab/catkin_ws/src/gui_execution_diagram/src
NODE ou PROGRAMME NAME = **"gui_execution_diagram/__init__.py"**
main = ExecutionDiagram(fileToOpen, switchToMultiRobots, start)
import src.launch_utils.src as launch_utils
### Ce qu'il fait : programme qui lance 
Lance 6AA:lance le fichier d'exe si tout va bien"gui_execution_diagram/src/ui/__init__.py"

////////////////////////////////////////////////////////////////////////////////////

# 6AAem programme **"gui_execution_diagram/src/ui/__init__.py"** lancé par 5A 
chemin : /home/artlab/catkin_ws/src/gui_execution_diagram/src/ui
NODE ou PROGRAMME NAME = **"gui_execution_diagram/src/ui/__init__.py"**
main = ExecutionDiagram(fileToOpen, switchToMultiRobots, start)
import from src.scenario_lib.src.items.nodes.playNode import PlayNode 
from src.scenario_lib.src.items.robot import Robot 
from canvas import Canvas
### Ce qu'il fait : generateur d'états permet de créer sauvegarder et exécuter un diagramme
////////////////////////////////////////////////////////////////////////////////////


# 5AB em programme **launch_robots.sh** lancé par 4
chemin : /home/artlab/catkin_ws/run/robot
NODE ou PROGRAMME NAME =  **launch_robots.sh**
main = 
import 
### Ce qu'il fait : programme et lance 
Lance 6ABA : bash~/catkin_ws/run/robot/script_before_launch_for_robot.sh XX
Lance 6ABB : pour chaque robots et init_robots.launch pour tous

////////////////////////////////////////////////////////////////////////////////////

# 6ABA em programme  "script_before_launch_for_robot.sh" lancé par 5AB
chemin : /home/artlab/catkin_ws/run/robot
NODE ou PROGRAMME NAME =  "script_before_launch_for_robot.sh"
main = 
import 
### Ce qu'il fait : programme prépare les robots
ssh odroid@$ROBOTS_BASE_IP$robot 'echo odroid|sudo -S service ntp stop; echo odroid|sudo -S ntpdate $ROS_MASTER_IP;export DISPLAY=:0;xset s off -dpms;xdotool mousemove 1920 1080;rm -rf /home/odroid/.ros/log' (netoyage)

////////////////////////////////////////////////////////////////////////////////////

# 6ABB em programme "init_robots.launch" lancé par 5AB ??????????????????
chemin : /home/artlab/catkin_ws/src/robot/launch
NODE ou PROGRAMME NAME =  "init_robots.launch"
main = 
import 
### Ce qu'il fait :  programme et lance
Lance 7ABB : celui du pluriel lance ceux du singulier init_robot.launch

////////////////////////////////////////////////////////////////////////////////////

# 7ABB em programme _**"init_robot.launch"**_ lancé par 6ABB
chemin : /home/artlab/catkin_ws/src/robot/launch
NODE ou PROGRAMME NAME =  _**"init_robot.launch"**_
main = 
import 
### Ce qu'il fait :  programme et lance ?????????????
prépare les robots dans leurs divers fonctions
<!-- MACHINES  → Préparation d'un environnement :  catkin_ws/devel/env.sh
<!-- PATH_VIZ →     route_topic ????????
<!-- HARDWARE → launch/robot_hardware.launch
<!-- SCENARIO →    name="robot_manager" pkg="robot" type="__init__.py"
<!-- MEDIA PLAYER →   "media_player""__init__.py" avec ou sans affiche_info
<!-- MOVING AND OBSTACLES → name="path_follower" pkg="path_follower" type="path_follower_node"
<!-- WATCH DOG → name="rplidar_watch_dog" pkg="rplidar_watch_dog" type="__init__.py"
<!-- LOCALISATION --><!-- TO BYPASS LOCALISATION → ???????????????????????????????

////////////////////////////////////////////////////////////////////////////////////

# 8ABBE em programme _**"media_player/__init__.py"**_ lancé par 7ABB ??????????????????????????_**"media_player/__init__.py"**_
chemin : /home/artlab/catkin_ws/src/media_player/src
NODE ou PROGRAMME NAME = 
main = 
import =from std_msgs.msg import Float64 as Float64Msg 
from scenario_msgs.msg import Scenario as ScenarioMsg 
from scenario_msgs.msg import PathFeedback as PathFeedbackMsg
### Ce qu'il fait :  programme et lance ?????????????
prépare les robots dans leurs divers fonctions
 ???????????????????????????????
