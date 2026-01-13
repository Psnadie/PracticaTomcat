# Práctica Tomcat y Maven

## Autor
Nicolas Esteban Lopez Novoa

## Contenido

Se hace el contenido mencionado en el contenido de la practica, junto con la tarea de Rock Paper Sicsors

## Configuración Realizada

### Usuarios de Tomcat
- **alumno**: acceso a interfaz gráfica de administración
- **deploy**: usuario para despliegues automatizados con Maven

## Capturas de Pantalla

Primero se crea el vagrant file con un portforward hacia el 8080 del host para hacer el testeo, luego se instala openJDK junto a tomcat y se configuran los grupos:

![](./imgs/groups_tomcat_active.png)

Ahora vamos a editar el context.xml y reiniciamos el tomcat
![](./imgs/context.png)

Editamos el tomcat users y creamos los usuarios y contraseñas:
![](./imgs/tomcat_users.png)

Instalamos el tomcat9-admin y revisamos que funcione tanto el manager como el host-manager
![](./imgs/manager.png)
![](./imgs/host_manager.png)

Ahora subimos el war que viene con la practica y comprobamos que aparezca:
![](./imgs/tomcat1.png)
![](./imgs/desplegar.png)

### Despliegue con Maven
Instalamos maven y editamos el settings.xml 
![](./imgs/conf_maven.png)

generamos la aplicacion y ahora entramos al pom y lo editamos
![](./imgs/pom.png)

Ahora revisamos que el despliegue haya sido correcto
![](./imgs/miapp.png)

### Despliegue del Rock Paper Scissors
Ahora para la tarea instalamos git y clonamos el repositorio, despues cambiamos de rama con el "git checkout patch-1" y editamos el pom.
![](./imgs/rock_pom.png)

Reiniciamos y revisamos que funcione correctamente.
![](./imgs/rock_build.png)





