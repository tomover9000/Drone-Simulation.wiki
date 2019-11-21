# Axele
## Axele OpenGL
In OpenGL, axele vin in felul urmator:
- oX e orizontala cu 0 in centrul ferestrei
- oY e verticala cu 0 in centrul ferestrei
- oZ e perpendiculara pe ecran, negativa spre tine, pozitiva in adancimea ecranului

## Axele dronei
Axele dronei vin in felul urmator:
- OY: sus-jos, in jurul ei e yaw
- OZ: fata-spate, in jurul ei e roll
- OX: stanga-dreapta, in jurul ei e pitch<br>
![](https://imgur.com/i5Sg4fa.png)
## Vectorul de directie al fortei
Pana acum s-a implementat calcularea descompunerii fortei dupa cele 3 unghiuri ale axei de coordonate. Drona noastra poate sa isi calculeze inclinatiile, **NU** unghiurile fata de sistemul de coordonate global.<br> Pentru asta, trebuie sa calculam cum transforma rotatiile in jurul axelor (roll, pitch, yaw) directia vectorului unitate vertical din drona, pe care il scalam apoi cu magnitudinea. Pentru asta folosim 3 matrici de rotatie 3D, asa cum explica [raspunsul asta](https://math.stackexchange.com/questions/1637464/find-unit-vector-given-roll-pitch-and-yaw) in final, la varianta cu transformarea vectorului (0, 0, 1).