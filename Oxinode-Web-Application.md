# Prerequisitos para compilar
## MySQL
Para instalar el SGBD MySQl que se usa en la Aplicacion web es necesario 
Ejecutar en la terminal

```
> $ sudo apt-get install mysql-server
``` 

A continuación, haremos nuestro servidor Mysql mas seguro. Aqui es donde permites las conexiones remotas, Definir la contrasena, etc

En la mayoria de preguntas se responde un si
```
> $ sudo mysql_secure_installation
```

Crear la base de datos que se utilizara para el almacenamiento de los datos
```
> $ mysql -u [user] -p
```
```
mysql > create database [name];
```
## Instalar nvm (Node Version Manager) (Recomendado)
Se recomienda nvm para tener multiples versiones de Node js instalado ademas de su facil instalacion


Ejecutar en la terminal
```
> $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.36.0/install.sh | bash
```

Cerrar y volver la terminal o ejecutar este comando para Reinicializar su sesión de terminal.

Por ultimo instalar la ultima version estable de Node js
```
> $ nvm install --lts
```

## Instalar Node js
(Saltar este paso si se ha instalado nvm) 

Para instalar nodejs en Ubuntu 18.04LTS ejecutar el siguiente comando en la terminal

```
> $ sudo apt-get update
```

```
> $ sudo apt-get install nodejs npm
```

En caso de tu SO no sea Ubuntu

En la siguiente direccion se muestra los enlaces para descargar Node js segun tu SO [Node js](https://nodejs.org/en/)

## Yarn
Se recomienda instalar el gestor de paquetes Yarn para replicar de forma correcta la instalacion de la aplicacion web

En el caso de Ubuntu 18.04LTS ejecutar el comando
```
> $ curl -o- -L https://yarnpkg.com/install.sh | bash
```

Se recomienda cerrar y abrir la consola de nuevo para disponer de los comandos

En caso de tener otro sistema operativo o mas documentacion revisar el siguiente manual de instalacion de [Yarn](https://classic.yarnpkg.com/es-ES/docs/install/)

## Git
Se recomienda el uso de Git para clonar con facilidad los repositorios
```
> $ sudo apt-get install git
```

## Cloudinary 
Es necesario tener una cuenta en cloudinary para el almacenamiento de las imagenes utilizadas para el perfil del usuario

Registrarse si no se posee cuenta en [Cloudinary](https://cloudinary.com/users/login)

## PM2 (Recomendado)
Es un administrador de procesos para el tiempo de ejecución de JavaScript Node.js. que nos ayudara a mantener nuestro codigo en ejecucion en segundo plano


Si se tiene npm instalado
```
> $ npm i pm2 -g
```
o con yarn
```
> $ yarn global add pm2
```

# Instalacion y ejecucion de la aplicacion web
## Servidor
Clonar el repositorio publico del backend de oxinode
```
> $ git clone https://github.com/israel-lpz/Oxinode-backend.git
```
Instalar las dependencias
```
> $ cd Oxinode-backend
```
```
> $ yarn install 
```
Editar el archivo de configuracion de la conexion BD para poner las credenciales
```
> $ nano ./src/DB/configDB.ts
```
```
database: "yourdatabasename",
host: "youripaddress",
password: "yourpassword",
username: "yourusername",
port: "yourportaddress",
```

Editar el archivo .env para poner las credenciales de cloudinary
> ssl=on significa que se tiene certificado SSL y se debe especificar las rutas en private_key, certificate y ca

> ssl=off sigifica que no se tiene ssl y se genera un servidor http

> Poner las credenciales de cloudinary

> Colocar el correo de hotmail que sera utilizado para enviar los correos con los topicos a los usuarios en la variable correo_topicos
```
# Mail used to send topics by email
email_topicos= your email
password_email_topicos= your password email
```
```
> $ nano ./.env
```
Modificar el archivo util.ts para modificar las credenciales del Broker MQTT para modificar el puerto y el host.
Si no tienes un Broker mqtt, te brindamos una guia de como obtener uno [aqui](https://github.com/Agro-iot/iot2tangle.oxinode/wiki/Setup-an-MQTT-Broker-(EMQX))
```
> $ nano ./src/Utils/Utils.ts
```
```
// mqtt credentials
mqtt.connect('mqtt://ipbroker'
port: "yourportaddress"
host: 'ipbroker'
```
Compilar el backend
Si se tiene yarn 
```
> $ yarn build
```
o con npm
```
> $ npm run build
```

Para iniciarlo en segundo plano si se tiene PM2 
```
> $ pm2 start build/
```
De lo contrario
```
> $ node build/
```

El puerto por defecto del backend es 3001

## Server para el frontend
Clonar el repositorio publico 
```
> $ git clone https://github.com/israel-lpz/Oxinode-server-frontend.git 
```
```
> $ cd Oxinode-server-frontend
```
```
> $ yarn install
```
Editar el archivo .env

ssl=on significa que se tiene certificado SSL y se debe especificar las rutas en private_key, certificate y ca

ssl=off sigifica que no se tiene ssl y se genera un servidor http
```
> $ nano ./.env
```

## Frontend
Clonar el repositorio publico del frontend de oxinode
```
> $ git clone https://github.com/israel-lpz/Oxinode-frontend.git 
```
Instalar las dependencias
```
> $ cd Oxinode-frontend
```
```
> $ yarn install 
```
Editar el archivo .env para especificar el nombre del host o ip del backend y el puerto
> Ejemplo: **https://23.42.64.24** o **http://fsfsf.com:3001**
```
> $ nano ./src/env.tsx
```

Compilar el frontend

```
> $ yarn build
```

> ### **Copiar el contenido de la carpeta build que se encuentra dentro de Oxinode-frontend a la carpeta public que se encuentra dentro de Oxinode-server-frontend**


Nos dirijimos a:
```
> $ cd Oxinode-server-frontend
```
Si se tiene pm2

```
> $ pm2 start ./src
```

Si no se tiene
```
> $ node ./src
```

## DASHBOARD
Ingresa a tu ip o hostname y registrate

![dashboard](https://user-images.githubusercontent.com/69220256/100273069-2fae0e00-2f2a-11eb-8c02-5ed9e8b414c5.png)