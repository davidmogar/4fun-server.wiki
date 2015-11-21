Antes de comenzar a escribir código, es preciso crear el proyecto e instalar todas las dependencias necesarias para que este funcione correctamente y nos permita acceder a las funcionalidades necesarias.

## Node.js y creación del proyecto
![Ubuntu logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/ubuntu.png)

En este tutorial se hará uso de [Ubuntu Server](http://www.ubuntu.com/download/server) tanto para alojar el servidor como el cliente dada su facilidad así como su extensa documentación. Para instalar Node.js en el mismo deberemos ejecutar los siguientes comandos:

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install nodejs
$ sudo apt-get install npm
$ sudo ln -s /usr/bin/nodejs /usr/bin/node
```

Finalizada la instalación, procederemos a crear un directorio para el proyecto en el home y a inicializar el mismo con un fichero `package.json` que contendrá los datos de este. Afortunadamente Node.js dispone de un comando para facilitar el trabajo, el cual nos irá solicitando la información necesaria para crear el fichero:

```
$ cd ~/
$ mkdir 4fun
$ cd 4fun
$ npm init
```

El último comando nos solicitará introducir los siguientes datos:

```
name: (4fun)
version: (0.0.0)
description:
entry point: (index.js)
test command:
git repository:
keywords:
license: (BSD-2-Clause)
```

De los campos anteriores, el más importante es `entry point` pues será el punto de entrada de nuestra aplicación. Dejaremos los valores por defecto para no confundirnos durante el transcurso del tutorial.

Finalmente, crearemos el directorio que contendrá los ficheros del servidor. Por convenio, este se situa en la raíz del proyecto y recibe el nombre `lib`. Crearemos el mismo con el siguiente comando:

```
$ mkdir ~/4fun/lib
```

## Instalación de dependencias

Como comentamos en el apartado anterior, usaremos dos dependencias en el proyecto: [Restify](https://www.npmjs.com/package/restify) y [ws](https://www.npmjs.com/package/ws). Para poder hacer uso de ellas en Node.js, es necesario descargarlas. Además, como paso añadido, aprovecharemos para definir estas nuevas dependencias en el fichero que acabamos de crear. Haremos todo esto con los dos siguientes comandos:

```
$ sudo npm install restify --save
$ sudo npm install ws --save
```