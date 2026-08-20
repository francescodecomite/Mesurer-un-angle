# Mesurer un angle

Premier tutorial utilisé : 
https://howtomechatronics.com/tutorials/arduino/how-to-track-orientation-with-arduino-and-adxl345-accelerometer/
ça me donne toujours zéro, mais c'est les branchements qui ne sont pas bons.
avec le Arduino Uno R4, il faut brancher les deux SCL (sur le capteur et sur l'Arduino) ensemble et les deux SDA ensemble. 
(Voir photo1.jpg)
le deuxième programme calcule les angles (j'ai pas vérifié).
Il faut encore calibrer proprement les capteurs, c'est expliqué dans le tuto.
Plus propre encore ce serait de mettre la captation des mesures dans une interruption périodique, et créer une interruption quand la valeur de l'angle dépasse un seuil.
Comme ça y a plus rien dans le programme principal. Les mesures et l'alertes deviennent comme des réflexes qui alertent le
programme principal.
