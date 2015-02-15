Antes de comenzar a escribir código, es preciso crear el proyecto e instalar todas las dependencias necesarias para que este funcione correctamente y nos permita acceder a las funcionalidades necesarias.

## Instalación de Node.js y creación del proyecto
![Ubuntu logo](http://davidmogar.com/uploads/github/4fun/wiki/ubuntu.png)

En este tutorial se hará uso de [Ubuntu Server](http://www.ubuntu.com/download/server) tanto para alojar el servidor como el cliente dada su facilidad así como su extensa documentación. Para instalar Node.js en el mismo deberemos ejecutar los siguientes comandos:

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install nodejs
```

Finalizada la instalación, procederemos a crear una carpeta para el proyecto e inicializar la misma con un fichero package.json que contendrá los datos de este. Afortunadamente Node.js dispone de un comando para facilitar el trabajo, el cual nos irá solitando la información necesaria para crear el fichero:

```
$ mkdir 4fun
$ cd 4fun
$ npm init
```