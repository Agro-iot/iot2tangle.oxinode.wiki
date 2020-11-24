# Prerequisitos para compilar
## MySQL
Para instalar el SGBD MySQl que se usa en la Aplicacion web es necesario 
Ejecutar en la terminal

```
> $ sudo apt-install mysql-server
``` 

A continuación, haremos nuestro servidor Mysql mas seguro. Aqui es donde permites las conexiones remotas, Definir la contrasena, etc

En la mayoria de preguntas se responde un si
```
> $ sudo mysql_secure_installation
```

## Instalar nvm (Node Version Manager) (Recomendado)
Se recomienda nvm para tener multiples versiones de Node js instalado ademas de su facil instalacion


Ejecutar en la terminal
```
> $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.36.0/install.sh | bash
```

Cerrar y volver la terminal o ejecutar este comando para Reinicializar su sesión de terminal.

```
> $ ~/.bashrc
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

En caso de tener otro sistema operativo o mas documentacion revisar el siguiente manual de instalacion de Yarn [Yarn](https://classic.yarnpkg.com/es-ES/docs/install/)