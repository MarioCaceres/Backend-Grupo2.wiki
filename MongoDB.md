 ![](https://store-logos-us-east-1.s3.amazonaws.com/mongo.png)  
### Requisitos:
- Ubuntu 16.04
    
### Agregar al repositorio    
   
- Para agregar al repositorio insertar en la consola el siguiente comando: 
     
         -"$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927"


- Para añadir los datos del repositorio ingrese el siguiente comando:  

        -"$ echo "deb http: //repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list"


- Luego actualice de la siguiente manera:  
 
         -"$ sudo apt-get update"
### Instalar y verificar MongoDB  
- Para instalar el paquete de MongoDB ingrese lo siguiente:  

        -"$ sudo apt-get install -y mongodb-org" 
- Crear un archivo de unidad para gestionar el servicio MongoDB:  

         -"$ sudo nano /etc/systemd/system/mongodb.service"
- Para iniciar el servicio de MongoDB:  

         -"$ sudo systemctl start mongodb"
- Finalmente para habilitarlo de manera automática cada vez que se inicie el sistema:  

          -"$ sudo systemctl enable mongodb"

