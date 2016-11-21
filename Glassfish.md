![](https://vpsineu.com/blog/wp-content/uploads/2015/06/install-glassfish-4-1-and-setup-reverse-proxy-with-nginx-on-an-ubuntu-14-04-vps1.jpg)

### Descargar en el siguiente enlace:
       
<https://glassfish.java.net/download-archive.html>   

### Luego de la descarga proseguir con lo siguiente:   

* Descomprimir en la ubicación de su preferencia.   
* Configurar la variable de entorno GLASSFISH_HOME y exportar la carpeta “bin” en el PATH, como por ejemplo:   

        -GLASSFISH_HOME=/Users/rvasquez/Library/glassfish4/glassfishexport PATH=$PATH:$GLASSFISH_HOME/bin   

* Copiar el JDBC Connector “Mysql JDBC Connector Platform Independent” que es el “mysql-connector-java-5.1.x.jar” en $GLASSFISH_HOME/lib   
* Ejecutar el comando “asadmin start-domain”   
* Entrar a localhost:4848 para entrar a la consola de administración.
