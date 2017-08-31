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
A env-loader="/home/odroid/catkin_ws/devel/env.sh"
B launch/robot_hardware.launch">
C node name="init_robot/src/__init__.py"
D node name="boussole" 
E node name="robot_manager/src/__init__.py"
F node name="topic_router/src/__init__.py" 
G node name="pose_to_twist" pkg="bezier_curve" 
H node name="media_player/src/__init__.py"
I node name="affiche_info" pkg="affiche_info" 
J node name="path_follower"
K node name="path_scenario" 
L node name="obstacle_laserscan" 
M node name="rplidar_watch_dog/src/__init__.py"
N node name="tf_watch_dog" 
O node pkg="tf" 
P node name="switch_localisation_config/src/__init__.py" 
Q node name="cmd_vel_manager"

////////////////////////////////////////////////////////////////////////////////////

# 8ABBC em programme _**"init_robot/src/__init__.py"**_ lancé par 7ABB
chemin : /home/odroid/catkin_ws/src/init_robot/src
NODE ou PROGRAMME NAME = _**"init_robot/src/__init__.py"**_
main = 
import =
### Ce qu'il fait : 
publie le topic: "init_robot_msg" qui par default est a "False" ce qui veut dire que la boussole n'est pas initialisée
publie le topic: "heading.publish" relève les données de la boussole et les publie en continue
////////////////////////////////////////////////////////////////////////////////////

# 8ABBD em programme _**"boussole"**_ lancé par 7ABB
chemin : /home/odroid/catkin_ws/src/boussole/src
NODE ou PROGRAMME NAME = _**"boussole"**_
main = 
import =
### Ce qu'il fait : 
publie le topic: "init_robot_msg" qui par default est a "False" ce qui veut dire que la boussole n'est pas initialisée
publie le topic: "heading.publish" relève les données de la boussole et les publie en continue

////////////////////////////////////////////////////////////////////////////////////

# 8ABBH em programme _**"media_player/__init__.py"**_ lancé par 7ABB
chemin : /home/odroid/catkin_ws/src/media_player/src
NODE ou PROGRAMME NAME = 
main = 
import =from std_msgs.msg import Float64 as Float64Msg 
from scenario_msgs.msg import Scenario as ScenarioMsg 
from scenario_msgs.msg import PathFeedback as PathFeedbackMsg
### Ce qu'il fait : Difuse les vidéos

////////////////////////////////////////////////////////////////////////////////////

# 8ABBQ em programme _**"cmd_vel_manager"**_ lancé par 7ABB
chemin : /home/artlab/catkin_ws/src/cmd_vel_manager/src
NODE ou PROGRAMME NAME = 
main = 
import =
### Ce qu'il fait : choisit dans l'ordre d'urgence les commandes de vitesses envoyés par différents programmes
