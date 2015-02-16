El servidor WebSocket será el encargado de gestionar la comunicación entre la aplicación del lado del servidor y el panel de jugadores (véase [4fun-client](https://github.com/davidmogar/4fun-client)). Mediante este, enviaremos a los clientes conectados todas las interacciones de los usuarios del chat con la API RESTful.

## websocket-server.js
![Node.js logo](http://davidmogar.com/uploads/github/4fun/wiki/websockets.png)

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

  this.wss = new ws({ port: WS_PORT}), function() {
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