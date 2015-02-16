El servidor REST, a diferencia de el desarrollado para la parte de WebSockets, tiene un papel pasivo pues se limitará a recibir peticiones a través de la API que definiremos a continuación sin establecer una comunicación directa con los clientes. Esta API tendrá cuatro rutas principales que permitirán a los usuarios conectarse, mover su personaje en el chat, detenerlo y enviar un mensaje de texto. Serán las siguientes:
* `GET /user/:name`
* `GET /user/:token/move/:direction`
* `GET /user/:token/stop`
* `POST /user/:token/say`

## rest-server.js
![Node.js logo](http://davidmogar.com/uploads/github/4fun/wiki/restful.png)

Antes de definir las rutas, al igual que en la definición del servidor WebSocket, deberémos crear un fichero de texto en la carpeta `lib`de la aplicación:

```
$ vim rest-server.js
```

La primera linea de este fichero cargará la librería restify, la cual nos permitirá definir las rutas comentadas anteriormente. Lo haremos de la siguiente manera:

``` javascript
var restify = require('restify');
```