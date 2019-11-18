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

***
## Desenarea dronei
``` C++
void Drone3D::drawCube(float* pos, float* size, float* rot, Color * color)
``` 
este functia elementara care deseneaza primitivele dronei (deseneaza individual cele 6 fete ale cuburilor folosind `GL_QUADS`); functia genereaza o matrice noua de treansformari, face mai intai translatia si apoi scalarea (altfel translatia o sa depinda de scalarea pe fiecare axa), iar in final rotatiile. Fetele cubului sunt desenate in ordinea: top -> botton -> front -> back -> left -> right; pozitia se refera la centrul de masa al cubului iar totatiile sunt facute in jurul aceluiasi punct.