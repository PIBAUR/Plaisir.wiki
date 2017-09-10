Les films sont dans le dossier "films_notre_bon_plaisir" sur le bureau

Les scénarios sont dans le dossier ".notrebonplaisir" dans le dossier personnel
la construction des scénarios se répartie entre les dossiers "gui_scenario_builder" , "guiscenario_bd", "scenario_lib" et "scenario_msgs"
dans "scénario_lib/src/item" par exemple, sont les outil qui servent à la sauvegarde partiel des éléments des scénarios


Media_player.html et media_player/__iniy__.py travaillent enssemble pour diriger le media player eyt envoyer des infos à affiche_info.py

/home/artlab/catkin_ws/src/scenario_lib/src/items/nodes/**completeScenarioNode.py**  semble fabriquer le chemin intermédiaire pour rejoindre un point de démarage du prochain scénario

/home/artlab/catkin_ws/src/scenario_lib/src/items/**robot.py** semble crer le message topic **scenarioMsg**

/home/artlab/catkin_ws/src/scenario_lib/src/items/nodes/**playNode.py**: outil de lencement de la publication et de la lecture des scénarios.

**path_feedback** ne sert que bà donner le numéro uid de la séquence joué et la fraction de scénario joué

