# descriptif des convention de numérotation --- 

////////////////////////////////////////////////////////////////////////////////////

**si " 6'ABC " 6= C'est l'étape**

////////////////////////////////////////////////////////////////////////////////////

**' ou " = Cela veut dire une autre version lancée**

////////////////////////////////////////////////////////////////////////////////////

**ABC indique les programmes lancés parallèlement par le programme précédent (exemple si "C" cela veut dire qu'il y a au total 3 programmes lancé parallèlement)**

////////////////////////////////////////////////////////////////////////////////////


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
 MACHINES  → Préparation d'un environnement :  catkin_ws/devel/env.sh
 PATH_VIZ →     route_topic ????????
 HARDWARE → launch/robot_hardware.launch
 SCENARIO →    name="robot_manager" pkg="robot" type="__init__.py"
 MEDIA PLAYER →   "media_player""__init__.py" avec ou sans affiche_info
 MOVING AND OBSTACLES → name="path_follower" pkg="path_follower" type="path_follower_node"
 WATCH DOG → name="rplidar_watch_dog" pkg="rplidar_watch_dog" type="__init__.py"
 LOCALISATION --><!-- TO BYPASS LOCALISATION → ???????????????????????????????

////////////////////////////////////////////////////////////////////////////////////

# 8ABBA em programme _**"media_player/__init__.py"**_ lancé par 7ABB
chemin : /home/artlab/catkin_ws/src/media_player/src
NODE ou PROGRAMME NAME = 
main = 
import =from std_msgs.msg import Float64 as Float64Msg 
from scenario_msgs.msg import Scenario as ScenarioMsg 
from scenario_msgs.msg import PathFeedback as PathFeedbackMsg
### Ce qu'il fait : ?????????????

////////////////////////////////////////////////////////////////////////////////////

# 8ABBE em programme _**"media_player/__init__.py"**_ lancé par 7ABB
chemin : /home/artlab/catkin_ws/src/media_player/src
NODE ou PROGRAMME NAME = 
main = 
import =from std_msgs.msg import Float64 as Float64Msg 
from scenario_msgs.msg import Scenario as ScenarioMsg 
from scenario_msgs.msg import PathFeedback as PathFeedbackMsg
### Ce qu'il fait : ?????????????

