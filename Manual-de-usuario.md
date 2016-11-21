# Manual de usuario

- [**JDK8**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/_new#jdk8)  
- [**Gradle**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/_new#gradle-httpgradleorggradle-download)
- [**Maven**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/_new#maven-httpsmavenapacheorgdownloadcgi)
- [**Glassfish**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/Manual-de-usuario/_edit#glassfish)
- [**Eclipse**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/Manual-de-usuario/_edit#eclipse-1)
- [**Mongo DB**](https://github.com/MarioCaceres/Backend-Grupo2/wiki/MongoDB#mongodb)


##  Glassfish
<https://glassfish.java.net/download-archive.html>
##  Eclipse
<http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars1>
<http://marketplace.eclipse.org/content/gradle-ide-pack>







###   JDK8
- En el siguiente enlace descargar JDK8:  
<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>
- Descomprimir en la ubicación de su preferencia.
- Configurar la variable JAVA_HOME=path de instalación y exportar la carpeta “bin” en el path.
- Ejecutar “javac -version” en la terminal para asegurarse de que la instalación sea correcta.

###   Gradle <http://gradle.org/gradle-download/>
###  Maven <https://maven.apache.org/download.cgi>
###  Glassfish
<https://glassfish.java.net/download-archive.html>
###  Eclipse 
Descarga:  
Link de descarga:   
<http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars1>
Ejecución:  
- Descomprimir en la ubicación de su preferencia.
- Ejecutar eclipse
- Instalar el plug-in para gradle en el eclipse marketplace:   
<http://marketplace.eclipse.org/content/gradle-ide-pack>

### MongoDB
- Requisitos: Ubuntu 16.04
Agregar al repositorio
- Para agregar al repositorio insertar en la consola el siguiente comando:  
_"$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927"_
- Para añadir los datos del repositorio ingrese el siguiente comando:  
_"$ echo "deb http: //repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list"_
- Luego actualice de la siguiente manera:  
_"$ sudo apt-get update"_
Instalar y verificar MongoDB  
- Para instalar el paquete de MongoDB ingrese lo siguiente:  
_"$ sudo apt-get install -y mongodb-org"_
- Crear un archivo de unidad para gestionar el servicio MongoDB:  
_"$ sudo nano /etc/systemd/system/mongodb.service"_
- Para iniciar el servicio de MongoDB:  
_"$ sudo systemctl start mongodb"_
- Finalmente para habilitarlo de manera automática cada vez que se inicie el sistema:  
_"$ sudo systemctl enable mongodb"_


