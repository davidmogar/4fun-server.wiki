El servidor WebSocket será el encargado de gestionar la comunicación entre la aplicación del lado del servidor y el panel de jugadores (véase [4fun-client](https://github.com/davidmogar/4fun-client)). Mediante este enviaremos a los clientes conectados todas las interacciones de los usuarios del chat con la API RESTful.

## websocket-server.js
![WebSockets logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/websockets.png)

Para comenzar a trabajar sobre el servidor WebSocket crearemos su fichero e incluiremos la dependencia a la librería que nos suministrará la funcionalidad básica para enviar información a los clientes. Crearemos el fichero desde la carpeta `lib` usando nuestro editor de textos preferido (en nuestro caso usaremos [vim](http://www.vim.org/)):

```
$ vim websocket-server.js
```

La primera línea que deberemos añadir es la inclusión de la librería [ws](https://www.npmjs.com/package/ws), la cual obtendremos mediante la orden `require`:

``` javascript
var ws = require('ws').Server;
```

Así mismo, necesitaremos especificar en una variable el puerto que usaremos para la comunicación con el servidor WebSocket. Aprovecharemos también para crear el objeto sobre el cual iremos definiendo nuevos métodos:

``` javascript
var WS_PORT = 3001;

var WebSocketServer = function() {
  this.clients = [];
}
```
Como se puede ver, dentro de la inicialización de este objeto definimos un _array_ `clients`, el cual almacenará los sockets de todos los clientes que se conecten, para poder comunicarnos con ellos cuando sea necesario.

### Callback `notifyClients`
Uno de los requisitos que tiene el servidor es notificar a los clientes de WebSocket sobre cualquier petición realizada a la API RESTful. Para ello definiremos la siguiente función:

``` javascript
/**
 * Sends a message to all connected clients using a JSON string.
 *
 * @param {data} JSON data to be send.
 */
WebSocketServer.prototype.notifyClients = function(data) {
  this.clients.forEach(function(client) {
    client.send(JSON.stringify(data));
  });
}
```

Esta función recibe como parámetro un objeto JSON, el cual es convertido a `String` y enviado a cada uno de los clientes almacenados en el _array_ que definimos anteriormente.

En el apartado destinado al servidor REST mostraremos como asignar esta función y como invocarla por cada petición.

### Función `start`
La parte crucial de este fichero está definida en la función `start`. En la misma crearemos el servidor y definiremos los eventos necesarios. El código inicial para esta función es el siguiente:

``` javascript
/**
 * Starts the server using values from the config file.
 */
WebSocketServer.prototype.start = function() {
  var self = this;

  this.wss = new ws({ port: WS_PORT}, function() {
    console.log('Websocket server listening on port %d', WS_PORT);
  });
}
```

La primera línea de este código, `var self = this` define una variable con el contexto de la función, para que podamos acceder al mismo. Posteriormente se crea el servidor usando el puerto definido anteriormente y una función _callback_ que imprimirá un mensaje de éxito una vez se arranque.

Ahora que ya tenemos el servidor, definiremos _listeners_ para los eventos `connection`, `close` y `error`. Haremos esto insertando el siguiente código justo después de la creación del servidor:

``` javascript
this.wss.on('connection', function(ws) {
    console.log('Websocket client connection from %s',
            ws.upgradeReq.connection.remoteAddress);

    /* Store the client for future use */
    self.clients.push(ws);

    /* Remove the client from the array of clients on close */
    ws.on('close', function(code, data) {
      console.log('Websocket client disconnection from %s',
              ws.upgradeReq.connection._peername.address);
      self.clients.splice(self.clients.indexOf(ws), 1);
    });

    /* Remove the client also if there is an error in the communication */
    ws.on('error', function(error) {
      console.log('Websocket error caused by %s. Error message: %s',
              ws.upgradeReq.connection.remoteAddress, error);
      self.clients.splice(self.clients.indexOf(ws), 1);
    });
  });
```

Si nos fijamos en el código, podemos ver como definimos el evento `connection` sobre el servidor, pasándole como parámetro una función. Dicha función es invocada cada vez que un nuevo cliente se conecta, y nos suministra el socket que, posteriormente, guardamos en nuestro _array_ `clients`. Una vez almacenado, definimos los eventos `close`y `error` sobre el socket recibido.

Las partes más complicadas de entender de esta porción de código son las variables usadas en la función `log` y la función `splice` en sí misma. Las primeras, `ws.upgradeReq.connection.remoteAddress` y `ws.upgradeReq.connection._peername.address` devuelven exactamente el mismo resultado, la dirección IP del cliente, aunque no se pueden usar indistintamente pues dependen del evento recibido. En el caso de la función `splice`, esta es usada para eliminar un único elemento desde la posición ocupada por el socket del cliente. Así conseguimos actualizar el _array_ de clientes eliminando los sockets que no deseamos conservar por error o desconexión.

Para finalizar, añadiremos la siguiente linea al final del fichero para exportar este objeto y poder usarlo en otros ficheros:

``` javascript
module.exports = WebSocketServer;
```

### Código completo

A continuación se puede ver el código completo de éste fichero.

``` javascript
var ws = require('ws').Server;

var WS_PORT = 3001;

var WebSocketServer = function() {
  this.clients = [];
}

/**
 * Starts the server using values from the config file.
 */
WebSocketServer.prototype.start = function() {
  var self = this;

  this.wss = new ws({ port: WS_PORT}, function() {
    console.log('Websocket server listening on port %d', WS_PORT);
  });

  this.wss.on('connection', function(ws) {
    console.log('Websocket client connection from %s',
            ws.upgradeReq.connection.remoteAddress);

    /* Store the client for future use */
    self.clients.push(ws);

    /* Remove the client from the array of clients on close */
    ws.on('close', function(code, data) {
      console.log('Websocket client disconnection from %s',
              ws.upgradeReq.connection._peername.address);
      self.clients.splice(self.clients.indexOf(ws), 1);
    });

    /* Remove the client also if there is an error in the communication */
    ws.on('error', function(error) {
      console.log('Websocket error caused by %s. Error message: %s',
              ws.upgradeReq.connection.remoteAddress, error);
      self.clients.splice(self.clients.indexOf(ws), 1);
    });
  });
}

/**
 * Sends a message to all connected clients using a JSON string.
 *
 * @param {data} JSON data to be send.
 */
WebSocketServer.prototype.notifyClients = function(data) {
  this.clients.forEach(function(client) {
    client.send(JSON.stringify(data));
  });
}

module.exports = WebSocketServer;
```