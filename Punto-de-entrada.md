En el proceso de creación del proyecto comentamos que uno de puntos más importantes era el punto de entrada a nuestra aplicación. Es frecuente encontrar proyectos de Node.js en el que este es el único fichero y, además, contiene cientos de lineas de código. En nuestro caso, nuestro punto de entrada será muy sencillo pues la lógica de la aplicación residirá en otro fichero.

## Index.js

Anteriormente definimos que nuestro punto de entrada a la aplicación sería el fichero `index.js`. Crearemos el mismo con nuestro editor de textos preferido. En nuestro caso usaremos [vim](http://www.vim.org/). Ejecutaremos el siguiente comando en el directorio `lib` de nuestra aplicación:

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