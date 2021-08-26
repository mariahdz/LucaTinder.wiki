INCOMPLETO JEJE

## Instalación en Windows
**1.**  [Descargar Docker Desktop for Windows](https://docs.docker.com/docker-for-windows/install/)

Hay dos formas de virtualización, la más actual y recomendada es WSL2

## WSL2
**2.** Descargar WSL2

## HYPER-V (Me rayé y como WSL2 me daba problemas probé con HYPER-V, aunque al final me funcionó con WSL2, pero dejo esto aquí por si a caso)

Una vez instalado Docker, se reinicia el equipo y al ejecutar la aplicación nos indicará, en caso de no tenerlo, que tenemos que
**tener habilitado Hyper-V** (La plataforma de virtualización de Microsoft) 

**2.** Para ello abrimos una ventana de PowerShell en modo administrador y escribimos el siguiente comando :

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

**3.** Si al ejecutar el comando nos indica que no encuentra el feature llamado "Microsoft-Hyper-V" es porque en la versión 
de Windows 10 Home, por tema de licencias, está deshabilitado habilitar Hyper-V en la interfaz, pero los paquetes están.

Si vamos al directorio `%SystemRoot%\servicing\Packages\` comprobamos que se encuentran todos los paquetes.
Y cada uno de ellos se puede instalar con el comando DISM (Deployment Image Servicing and Management)

La explicación anterior y el script que automatiza la instalación de todos los paquetes se encuentran en la sección "Instalar Hyper-V en Windows 10 Home"
[de este enlace](https://www.jasoft.org/Blog/post/como-instalar-hyper-v-en-windows-10-home-edition)

Se descarga el archivo .zip del enlace y se ejecuta en modo administrador, se instalarán los paquetes y se reiniciará el ordenador.

**4.** Después de la instalación **volvemos al paso 2**, es decir, ejecutamos el comando en el PowerShell y ahora sí se ejecutará correctamente.
Hay que reiniciar de nuevo el PC, para que se reflejen los cambios.

**5.** Otro requisito es tener la **virtualización habilitada en la BIOS**, para comprobar que si está habilitada o no,
abrimos el _Administrador de tareas_ en Windows y comprobamos que está habilitado como en la siguiente imagen ![imagen](https://www.albertopc.com/blog/assets/images/posts/2018-03-13-Habilitar-Hyper-V-en-Windows-10/6%20-%20comprobar%20virtualizacion%20activada.png)

Si no está habilitada, habrá que iniciar el PC en modo BIOS y habilitarlo (En otro momento explicaré cómo se hace, si es necesario jaja)


______________________________

## ACTUALIZACIÓN DESIREE: Funciona con WSL2 solo hay que descargar actualización!

Comandos iniciales:

The command you just ran
Congratulations! You have started the container for this tutorial! Let's first explain the command that you just ran. In case you forgot, here's the command:


docker run -d -p 80:80 docker/getting-started
You'll notice a few flags being used. Here's some more info on them:

-d - run the container in detached mode (in the background)
-p 80:80 - map port 80 of the host to port 80 in the container
docker/getting-started - the image to use

USO:
Para hacer una imagen de docker es necesario ir en la consola a la carpeta del proyecto del que queremos hacer la imagen, y poner el siguiente comando:

**./mvnw clean package** // Sirve para crear un archivo .jar sin publicarlo, después vamos al proyecto en el IDE y creamos un nuevo file en la raiz del proyecto que llamaremos dockerfile desde el que se va a montar la imagen, en esta archivo hay que poner:

**FROM openjdk:11** //hay que mirar que versión de Java estamos usando y ponerlo

**VOLUME /tmp** //esto siempre igual

**EXPOSE 2222** //aquí avisar del puerto donde está

**ADD ./target/com.proyectos.grupo01-0.0.1-SNAPSHOT.jar gestion-usuarios.jar** //esta es la ruta donde está el archivo .jar en nuestro proyecto, una vez hayamos hecho el primer paso, hacemos en el IDE refresh en la carpeta target y ahí estará el archivo .jar, laparte de "gestion-usuarios.jar" es el nombre que se le pone al lado para abreviar el nombre del archivo.

**ENTRYPOINT ["java", "-jar", "/gestion-usuarios.jar"]**   //los corchetes y las comillas son necesarios, ponemos que estamos con java, el tipo de archivo y finalmente el archivo con la barra.

Una vez hecho esto, volvemos a la consola y ponemos (asumiendo que estamos creando una imagen del servicio de gestión de usuarios):

**docker build -t servicio-gestion-usuarios:v1 .** //Muy importante poner la versión el espacio y el punto.

Con eso creará nuestra imagen, después tenemos que probar a arrancarla con el siguiente comando:

**docker run -p 2222:2222 --name servicio-gestion-usuarios --network springcloud servicio-gestion-usuarios:v1** //estamos poniendo el puerto donde va, el nombre del contenedor, la red de docker donde van a estar todos los servicios subidos a docker, y por último el nombre de la imagen que acabamos de montar con el comando docker build, tener cuidado y escribir exactamente el mismo nombre, si no dará error. 

Una vez hecho esto, tendremos la imagen subida a docker y si queremos hacer cambios, tendremos que volver a realizar todo el proceso y comenzar creando de nuevo el archivo .jar.

En el caso de que estemos usando una BD habrá que subirla también de forma independiente y apuntar desde las properties de nuestro código a la BD que esté subida a docker. En este caso, al intentar hacer un clean package a un servicio con BD que apunta a una BD de docker, nos dará un problema, por eso el primer paso habrá que ejecutarlo de la siguiente manera para que se salte los test que nos dan error:

**./mvnw clean package -DskipTests**

y nos creará el archivo .jar sin problema, después seguimos adelante con los pasos normales.










