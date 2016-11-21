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

