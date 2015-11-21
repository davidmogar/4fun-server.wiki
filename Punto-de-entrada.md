En el proceso de creación del proyecto comentamos que uno de puntos más importantes era el punto de entrada a nuestra aplicación. Es frecuente encontrar proyectos de Node.js en el que este es el único fichero y, además, contiene cientos de lineas de código. En nuestro caso, nuestro punto de entrada será muy sencillo, pues la lógica de la aplicación residirá en otro fichero.

## index.js
![Node.js logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/entrypoint.png)

Anteriormente definimos que nuestro punto de entrada a la aplicación sería el fichero `index.js`. Crearemos el mismo con nuestro editor de textos preferido (en nuestro caso usaremos [vim](http://www.vim.org/)). Ejecutaremos el siguiente comando en el directorio `lib` de la aplicación:

```
$ vim index.js
```

El contenido del fichero será el siguiente:

``` javascript
var RestServer = require('./rest-server.js');
var WebSocketServer = require('./websocket-server.js');

/* Create the Rest server */
var restServer = new RestServer();
restServer.start();

/* Create the WebSocket server */
var wsServer = new WebSocketServer();
wsServer.start();

/* 
 * Add a callback to the Rest server to send a notification to
 * the WebSocket server everytime a request is received.
 */
restServer.setActionCallback(wsServer.notifyClients.bind(wsServer));
wsServer.notifyClients();
```

En este código requerimos los dos ficheros definidos anteriormente para, a continuación, crear una instancia de ellos y lanzar el servicio mediante la función `start()` de cada uno de ellos. Finalmente definimos la callback en el servidor REST, asignándo la función `notifyClients` del servidor WebSocket. De esta manera, cada petición REST válida será notificada a los clientes del servidor WebSocket.