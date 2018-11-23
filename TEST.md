Para testear el sistema CACIC 2018 se debe realizar lo siguiente.

Requisitos:
Java 8 - MySql - Tomcat 9

### Base de Datos:
1. Crear un usuario en MySql de nombre **_cacic_** y password **_cacic_** con todos los privilegios.

### Proyecto:
1. Correr el proyecto en Tomcat (Optimizado para versión 9)
2. Correr como Junit el archivo ServiceTest.java - Este ingresa datos base (Roles, algunos usuarios y trabajos)
3. Correr como Junit el archivo UserRESTTest.java.
4. Correr como Junit el archivo WorkRESTTest.java.