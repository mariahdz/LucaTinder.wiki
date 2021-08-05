## Instalación en Windows
**1.**  [Descargar Docker Desktop for Windows](https://docs.docker.com/docker-for-windows/install/)

Una vez instalado Docker, se reinicia el equipo y al ejecutar la aplicación nos indicará, en caso de no tenerlo, que tenemos que
tener habilitado Hyper-V (La plataforma de virtualización de Microsoft) 

**2.** Para ello abrimos una ventana de PowerShell en modo administrador y escribimos el siguiente comando :

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

**3.** Si al ejecutar el comando nos indica que no encuentra el feature llamado "Microsoft-Hyper-V" es porque en la versión 
de Windows 10 Home, por tema de licencias, está deshabilitado habilitar Hyper-V en la interfaz, pero los paquetes están.

Si vamos al directorio `%SystemRoot%\servicing\Packages\` comprobamos que se encuentran todos los paquetes.
Y cada uno de ellos se puede instalar con el comando DISM (Deployment Image Servicing and Management)

La explicación anterior y el script que automatiza la instalación de todos los paquetes se encuentran en la sección "Instalar Hyper-V en Windows 10 Home"
[de este enlace](https://www.jasoft.org/Blog/post/como-instalar-hyper-v-en-windows-10-home-edition)

Se descarga el archivo .zip del enlace y se ejecuta en modo administrador, se instalarán los paquetes y se reiniciará el ordenador.

**4.** Después de la instalación volvemos al paso 2, es decir, ejecutamos el comando en el PowerShell y ahora sí se ejecutará correctamente. 





