## Initializarea contextului
Functia principala e `initWindow` unde se genereaza cu GLFW un context nou si sunt setati niste parametri ca sa arate totul frumos. <p>
In principiu ce e important e asta: <p>
``` C++
glClearDepth(1.0f);
glEnable(GL_DEPTH_TEST);
glDepthFunc(GL_LEQUAL);
glShadeModel(GL_SMOOTH);
glHint(GL_PERSPECTIVE_CORRECTION_HINT, GL_NICEST);
```
Pe langa `initWindow`, mai e un callback fara de care nu se afiseaza nimic:<br>
`void Drone3D::reshape(GLFWwindow* window, int width, int height)`<br>
Aici se seteaza dimensiunea viewport-ului si matricea perspectivei. Acum ca merge n-ar trebui sa mai modificam nimic la ea, eventual z-far sau z-near daca sunt ceva probleme cu taierea imaginii in departare<br>
> ### Viteza de rulare a OpenGL - chestie importanta
> Daca aveti placa grafica **AMD** sau folositi integrata de la **Intel** nu e nevoie sa modificati nimic.<br>
> Daca aveti doar **Nvidia** trevuie sa mergeti in Nvidia control panel -> Manage 3D settings -> Vertical Sync **OFF**. Daca nu faceti asta o sa mearga foarte incet refresh rate-ul ferestrei si o sa va intrebati de ce nu mai merge.<br> **EDIT:** daca se poate din optiuni dati VSync **Fast ** in loc de **Off** ca sa mearga mai repede si sa nu aveti nici screen tearing cand folositi in rest calculatorul

## Desenarea dronei
``` C++
void Drone3D::drawCube(float* pos, float* size, float* rot, Color * color)
``` 
- functia elementara care deseneaza primitivele dronei (deseneaza individual cele 6 fete ale cuburilor folosind `GL_QUADS`); functia genereaza o matrice noua de treansformari, face mai intai translatia si apoi scalarea (altfel translatia o sa depinda de scalarea pe fiecare axa), iar in final rotatiile. Fetele cubului sunt desenate in ordinea: top -> botton -> front -> back -> left -> right; pozitia se refera la centrul de masa al cubului iar totatiile sunt facute in jurul aceluiasi punct.<p>

``` C++
void Drone3D::drawBody()
``` 
- functia va desena corpul dronei in functie de dimensiunile din `globals.h` . Corpul o sa fie mereu desenat in (0, 0, 0), explic mai jos de ce.
``` C++
void Drone3D::drawRotor(int index)
```
- functia deseneaza fiecare rotor al dronei individual, pozitia fiind cea relativa la corpul dronei in (0, 0, 0).

``` C++
void Drone3D::drawDrone()
```
- functia incarca o matrice noua de transformari si deseneaza mai intai corpul dronei apoi rotoarele; in final scoate matricea de pe stack

## Bucla de randare
``` C++
void Drone3D::updateView()
{
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT); // Clear color and depth buffers
	glMatrixMode(GL_MODELVIEW);     // To operate on model-view matrix

	coords->update();

	//Rotatie pt camera
	glLoadIdentity();                 // Reset the model-view matrix
	glRotatef(20, 1.0f, 0.0f, 0.0f); //Rotatie pe X
	glRotatef(0, 0.0f, 1.0f, 0.0f); //Rotatie pe Y
	glRotatef(0, 0.0f, 0.0f, 1.0f); //Rotatie pe Z
	glTranslatef(0.0f, -13.0f, -25.0f);  // Move right and into the screen
	//Atat a fost pentru setarea perspectivei
	glPushMatrix();
	glTranslatef(coords->x, coords->y, coords->z);
	drawDrone();
	glPopMatrix();
	glfwSwapBuffers(GLFW_WINDOW);
	glfwPollEvents();
}
```
- primul pas este sa goleasca bufferul OpenGL de culori si adancime ca sa se pregateasca de o noua desenare, apoi trece in `GL_MODELVIEW` pentru a functiona cum ne asteptam transformarile.
- urmatoarele 5 instructiuni incarca o matrice de transformari identitate pe stack si aplica 3 rotatii (momentan doar pe x nu e 0) si o translatie pentru a aduce modelul in campul vizual al camerei si de a avea o perspectiva de deasupra
- pentru a putea misca modelul dronei ca un corp unitar, nu sa calculam transformarile pentru fiecare primitiva in parte, se va incarca o matrice noua de transformari, pe care se vor face operatiile pentru miscarea dronei(care e independenta de transformarile aplicate individual fiecarui cub); momentan avem doar treanslatie, trebuie implementata si rotatia
- in final inversam buffer-ele (OpenGL trebuie sa functioneze cu double buffering) ca sa punem noua imagine pe ecran si verificam daca a aparut vreun apel la callback-urile pentru evenimente
## Documentatie
[Translatie](https://www.khronos.org/registry/OpenGL-Refpages/gl2.1/xhtml/glTranslate.xml)<br>
[Rotatie](https://www.khronos.org/registry/OpenGL-Refpages/gl2.1/xhtml/glRotate.xml)<br>
[Stack-ul de matrici](https://community.khronos.org/t/glpushmatrix-glpopmatrix/20189)<br>
[OpenGL reference manual](https://www.glprogramming.com/blue/)<br>
