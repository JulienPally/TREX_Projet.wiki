Welcome to the TREX_Projet wiki!

![](https://image.noelshack.com/fichiers/2019/25/4/1561017650-20190619-104230.jpg)

L'objectif du projet est de contrôler le Robot tank T'Rex contrôlé par la carte contrôleur T'Rex.
Le robot dialogue avec une Raspberry Pi 3 en I²C.
La Raspberry est connecté en tant que Serveur dans un réseau local grâce à un Cisco.
Une caméra Theta Rheta V permet de visualiser le déplacement du robot en 360°.
Cette vidéo 360° est traitée puis envoyé au casque VR HTC Vive.
Les manettes du casque VR permettent de contrôler le robot à distance en Wi-Fi, elles sont clients dans notre réseau local.
On envoi des trames TCP que l'on traitent avec la raspberry et envoi les différentes instructions au robot.

![](https://image.noelshack.com/fichiers/2019/25/4/1561016909-synopsis.png)
