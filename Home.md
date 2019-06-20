Welcome to the TREX_Projet wiki!

![](https://image.noelshack.com/fichiers/2019/25/4/1561017815-robottrex.png)

L'objectif du projet est de contrôler le Robot tank T'Rex avec le casque virtuel HTC Vive.
Le robot dialogue avec une Raspberry Pi 3 en I²C.
Sur la raspberry, nous avons implémenté un serveur TCP en Python qui sera chargé de traiter les commandes envoyées par les mannettes HTC vive, à l'aide de visual studio et du SDK "OpenVR". Nous avons donc implémenté un client TCP pour communiquer avec la raspberry et envoyer des ordres au robot.
Une caméra ricoh Theta V permet de visualiser le déplacement du robot en 360°.
Cette vidéo 360° est envoyée à un serveur de Streaming local. Pour le serveur, nous avons utilisé NGINX. Puis à l'aide du plugin vlc pour Unreal Engine 4 (V 4.20.3), nous récupérons le flux vidéo afin de l'afficher dans le casque virtuel.


![](https://image.noelshack.com/fichiers/2019/25/4/1561019772-synopsis.png)


