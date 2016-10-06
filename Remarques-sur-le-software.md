##Remarques sur le software  /Sébastien Dignoire,

>Au lancement de launch_robots.sh, il peut y avoir des problèmes de synchronisation dus
à ntpdate qui ne fonctionne pas toujours.
Si la synchronisation ne fonctionne pas ou si le réseau wifi sature, la fréquence
d'échange de messages entre les robots et le master varie et dépasse les attentes des
programmes qui les utilisent.
Typiquement, si la partie de création de carte (hector_slam ou gmapping) tourne sur le
master et qu'il y a un retard sur le topic /scan envoyé par le robot, qui contient les données
du laser, alors le nœud fonctionnera moins bien, voir même se mettra en attente d'un
message ayant moins de retard.
Il est possible de jouer sur les valeurs de tolérance de ce retard. Si on souhaite continuer
à faire tourner un nœud malgré un retard du message d'une seconde par exemple.