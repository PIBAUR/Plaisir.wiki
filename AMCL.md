Une fois que la carte de l'environnement a été créée, le robot doit être capable de se
repérer dans cette carte. Le nœud AMCL permet cela. A partir du calcul de l'odométrie et
et du scan retourné par le laser, cette algorithme utilisant un filtre à particule permet
d'estimer la pose du robot dans la carte.

Le fichier ~/catkin_ws/src/robot/launch/server_localisation.launch lancé normalement par
init_robot.launch qui est lui même lancé par init_robots.launch, permet de configurer les
parmètres d'AMCL.

Dans ce fichier afin d'améliorer les résultats j'ai modifié différents paramètres comme le
nombre de particules max ( que j'ai passé de 500 à 5000) ou l'odom-model_type ('diff'
plutôt que 'omni').

On peut visualiser les particules d'AMCL dans RVIZ en ajoutant le topic /particulecloud
En temps normal on doit voir plusieurs flèches réparties sur la carte autour de la position
d'origine donner dans ~/catkin_ws/params/amcl_start_pose_00.yaml par exemple. La
position dans ce fichier dépend de la position d'origine de la carte définie dans
expo104.yaml dont je parlais plus haut.

Il serait donc plus efficace pour amcl si chaque robot avait une position bien connu dans la
carte lorsque l'on démarre amcl qui serait définie dans amcl_start_pose. Si amcl est lancé
alors que le robot est très loin de la position définie dans ce fichier (dans notre cas 0 0 0),
il trouvera une solution mais qui risquera de ne pas être la bonne.

Je conseille donc de lancer tous les robots d'un même point de départ (0 0 0) qui serait la
position d'origine lorsque l'on a construit la carte. On peut ajouter un repère au sol pour
faciliter son placement en position mais aussi en orientation.

Lorsque le robot se déplace, si l'écart entre la position retournée par amcl et la position
réelle est trop important alors l'algorithme va normalement tenter de relancer des
particules un peu partout dans la carte pour vérifier si il ne se serait pas perdu.