### Initializarea contextului
Functia principala e `initWindow` unde se genereaza cu GLFW un context nou si sunt setati niste parametri ca sa arate totul frumos. <p>
In principiu ce e important e asta: <p>
``` C++
glClearDepth(1.0f);
glEnable(GL_DEPTH_TEST);
glDepthFunc(GL_LEQUAL);
glShadeModel(GL_SMOOTH);
glHint(GL_PERSPECTIVE_CORRECTION_HINT, GL_NICEST);
```
<p>
Pe langa ```initWindow```, mai e un callback fara de care nu se afiseaza nimic:<br>
```void Drone3D::reshape(GLFWwindow* window, int width, int height)```<br>
Aici se seteaza dimensiunea viewport-ului si matricea perspectivei. Acum ca merge n-ar trebui sa mai modificam nimic la ea, eventual z-far sau z-near daca sunt ceva probleme cu taierea imaginii in departare