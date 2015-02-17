## Creación de un servicio de chat mediante Node.js

Node.js es un entorno de programación realmente útil para la creación de programas del lado del servidor, los cuales se ejecutan rápidamente y permiten el uso simultáneo de una gran cantidad de clientes. En este tutorial se explica como desarrollar un servidor similar a [4fun-server](https://github.com/davidmogar/4fun-server), entrando en detalle en las partes del código relativas a su API RESTful.

### ¿Por qué Node.js?
![Node.js logo](http://davidmogar.com/uploads/github/4fun/wiki/nodej s.png)

Pero... ¿Por qué usar Node?

Hay un montón de plataformas que podrían ejecutar un chat y, actualmente, hay muchas implementaciones documentadas para PHP, Java, etc. La ventaja de Node.js frente a ellos es su sencillez. Con tan solo unas cuantas lineas de código tendremos una API RESTful lista para ser consumida y, a partir de ese punto, podremos extender la aplicación de una manera sencilla y progresiva.

Añadido a lo ya comentado, Node.js dispone de un gestor de paquetes denominado [npm](https://www.npmjs.com/), el cual nos da acceso a miles de módulos que acelerarán aún más el proceso de desarrollo.

### REST y WebSockets

El punto central de la aplicación a desarrollar es la comunicación en tiempo real entre los clientes y el servidor. Es por esto que en la misma usaremos una API RESTful que será consumida por los clientes y WebSockets, introducidos en HTML5, los cuales serán el mecanismo de comunicación usado por el panel del cliente (véase [4fun-client](https://github.com/davidmogar/4fun-client)).

Conseguiremos los anteriores objetivos mediante el uso de dos módulos: [Restify](https://www.npmjs.com/package/restify) y [ws](https://www.npmjs.com/package/ws).