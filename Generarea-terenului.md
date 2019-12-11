# Generarea initiala
Cand clasa `TerrainInfo` e initalizata si se apeleaza `TerrainInfo.generateTerrain()` e populata matricea cu valori random intre 15 si 20. **Momentan terenul e generat cu rand() dar ar trebui implementat ceva zgomot organic (eg. Perlin Noise) ca sa para a teren si nu a cuburi aruncate aiurea**

# Rendering limitat la pozitie
Initial e generata o harta foarte mare dar sunt desenate doar cuburile din vecinatatea dronei (din campul vizual), ca daca le punem pe toate innebuneste placa grafica. Pozitia dronei e transformata in indexul cubului deasupra careia se afla, si in jurul acelui indice desenam un anume numar de cuburi pe adancime si pe latime. In functie de indexul cubului e pusa si pozitia lui, ca sa nu se miste si terenul odata cu drona si sa dea impresia de element static.

# Colorarea
Culorile sunt nuante de verde in functie de inaltimea blocurilor: bloc mai inalt inseamna verde mai deschis si invers.

# Imbunatatiri

- e nevoie sa se implementeze ceva zgomot organic
- viteza de randare scade semnificativ, poate ar fi mai bine daca nu s-ar desena fata inferioara a cuburilor, care oricum nu se vede