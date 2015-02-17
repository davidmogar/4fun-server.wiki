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

La primera linea de este fichero cargará la librería [Restify](https://www.npmjs.com/package/restify), la cual nos permitirá definir las rutas comentadas anteriormente. Lo haremos de la siguiente manera:

``` javascript
var restify = require('restify');
```

Una vez incluida, comenzaremos a definir el objeto, así como las variables necesarias para su correcto funcionamiento, mediante el siguiente fragmento de código:

``` javascript
var REST_PORT = 3000;

var RestServer = function(callback) {
  this.tokens = [];

  this.server = restify.createServer();

  this.server.use(restify.acceptParser(this.server.acceptable));
  this.server.use(restify.queryParser());
  this.server.use(restify.bodyParser());

  /* Enable cross-origin */
  this.server.use(restify.CORS());
  this.server.use(restify.fullResponse());

  this.createRoutes();
}
```

Analicemos paso a paso el mismo. La primera linea de las añadidas define el puerto al cual deberán conectarse los clientes al realizar cada petición. En nuestro caso usamos el puerto 3000, uno de los puertos usados frecuentemente en aplicaciones Node.js. Tras esto comenzamos la definición del objeto, siendo la primera línea ejecutada durante la inicialización la encargada de crear un _array_ para almacenar los _tokens_ de los clientes.

Seguidamente creamos el servidor de Restify, aunque este estará inactivo hasta que lo arranquemos manualmente. Tras su creación definimos algunas propiedades del mismo. Estas se definen brevemente a continuación:
* **Accept parser**: _Parsea_ la cabecera `Accept` de la petición y se asegura de que el servidor puede responder a la petición del cliente. De no ser así devuelve un error `406`.
* **Query parser**: _Parsea_ los parametros de la _query_ para que estos estén disponibles a través de `req.query`.
* **Body parser**: _Parsea_ el cuerpo de la petición HTTP.
* **CORS (Cross Origin Resource Sharing)**: Permite atender peticiones cuya dirección de origen sea la misma que la del servidor.

### Creación y validación de _tokens_
Antes de continuar dedicaremos este apartado a los _tokens_. Estos no son más que cadenas alfanuméricas que representan a un único usuario. Estas cadenas serán generadas en cada petición de conexión y solicitadas en el resto de peticiones. En el caso de que el _token_ no sea válido o que este haya caducado, la petición será rechazada.

Pero... ¿Cómo creamos los tokens?

Para crear una cadena aleatoria haremos uso de un módulo de Node.js el cual instalaremos mediante el siguiente comando:

```
$ cd ~/4fun && sudo npm install rand-token --save
```

Nótese que la primera parte del comando nos mueve a la raíz del proyecto ya que aprovecharemos para actualizar automáticamente el fichero `package.json`.

Una vez instalado, añadiremos la librería al principio del fichero `rest-server.js` para poder hacer uso de ella:
``` javascript
var randtoken = require('rand-token');
```
Con la libería importada, podremos generar _tokens_ usando la función `generate(length)`.

La validación de los _tokens_ será llevada a cabo en las funciones `isValidToken` y `managedTokenValidation`. Esta validación consistirá en comprobar si el _token_ esta almacenado en el _array_ de _tokens_ y, en caso contrario, devolver un mensaje de error informando del problema.

La comprobación de existencia es muy sencilla ya que solo es necesario hacer uso de la función `indexOf`. A continuación se muestra el código de `isValidToken`:

``` javascript
/**
 * Checks if a given token is valid (stored and active).
 *
 * @param {token} the token to be checked.
 * @return wheter the received token is valid or not.
 */
RestServer.prototype.isValidToken = function(token) {
  return this.tokens.indexOf(token) != -1;
}
```

En cuanto a la función `managedTokenValidation`, esta será usada por tres de las rutas comentadas anteriormente. El código de la misma es el siguiente:

``` javascript
/**
 * Performs token validation, returning a message error if not valid or
 * executing a callback otherwise.
 *
 * @param {res} restify response.
 * @param {req} restify request.
 * @param {next} restify next.
 * @param {callback} callback to be executed on success.
 * @return result of next() execution.
 */
RestServer.prototype.managedTokenValidation =
          function(req, res, next, callback) {
  var token = req.params.token;

  if (this.isValidToken(token)) {
    callback();
  } else {
    res.send(400, { token: token, error: 'Token is invalid or has expired' });
  }

  return next();
}
```

La función recibe los parámetros típicos de una ruta (`req`, `res` y `next`) y una callback que será ejecutada en el caso de que el _token_ sea válido. De no ser válido, se retorna un error `400` con un mensaje explicando el error ocurrido.

### Definición de las rutas

En el código de inicialización teníamos una linea en la que se invocaba a una función `createRoutes` aún no definida. Esta será la encargada de definir todas las rutas de la aplicación y el código de manejo de petición de cada una de ellas. Empecemos por el esqueleto básico de la función:

``` javascript
RestServer.prototype.createRoutes = function() {
  var self = this;

}
```

Estas líneas únicamente definen el nombre de la función y una variable `self`para guardar el contexto del objeto, ya que necesitaremos acceder a él desde las _callback_ de las rutas.

En los siguientes subapartados se muestra el código para la definición de las rutas, el cual debe ser incluido tras la declaración de la variable `self`.

#### `GET /user/:name`
Esta será la primera ruta a la que deberá acceder un usuario, pues en ella se crea y almacena el _token_ asociado al mismo. El código usa la siguiente estructura para definir la ruta:

``` javascript
server.method('route', callback)
```

El método de la ruta debe ser `get`, `post`, `put` o `del`. En cuanto a la ruta, esta será el _path_ al que accederá el usuario, conteniendo la misma la definición de los parámetros esperados. En el caso que nos ocupa, la ruta es `/user/:name`. Los dos puntos precediendo al `name` indican que esperamos un parámetro con este nombre.

Por último, y quizás la parte más importante, está la _callback_, la cual es una función que será ejecutada al recibir una petición sobre esta ruta.

A continuación se puede ver el código que define la ruta para la conexión y obtención del _token_:

``` javascript
/**
 * Request a token. Must be the first call to use the other routes.
 */
this.server.get('/user/:name', function(req, res, next) {
  var name = req.params.name;
  var token = randtoken.generate(32); /* Generate a new token */

  /* Save user token */
  self.tokens.push(token);

  /* Set timeout for the token. Will be valid for 3600 seconds */
  setTimeout(function() { self.removeToken(token); }, 3600000);

  var answer = { action: 'connect', name: name, token: token, expiresIn: 3600};
  res.send(answer);
  self.callback(answer);

  return next();
});
```

Al recibir la petición se genera un nuevo _token_ usando la librería importada anteriormente y seguidamente se almacena en la lista de _tokens_. Añadido a esto, se define un _timeout_, el cual ejecutará una función encargada de eliminar el _token_ de la lista transcurridos transcurridos 3600 segundos.

Finalmente, se crea un JSON con la respuesta para el cliente y se envía mediante la función `res.send(answer)`.. En cuanto a la linea `self.callback(answer)`, dejaremos la misma para ser explicada más adelante.

#### `GET /user/:token/move/:direction`
La dirección de movimiento de un jugador se controlará por medio de esta ruta, la cual espera recibir un _token_ y una dirección valida.

``` javascript
/**
 * Changes movement direction. Valid parameters are 'left', 'right',
 * 'up' and 'down'. Any other direction parameter will be ignored.
 */
this.server.get('/user/:token/move/:direction', function(req, res, next) {
  var token = req.params.token;
  var direction = req.params.direction;

  return self.managedTokenValidation(req, res, next, function() {
    if (isValidDirection(direction)) {
      var answer = { token: token, action: 'move', direction: direction };
      res.send(answer);
      self.callback(answer);
    } else {
      res.send(400, { token: token, error: "That is not a valid" +
              " direction. Directions supported are" + 
              " 'down', 'left', 'right', 'up'" });
    }
  });
});
```

La ruta para el control de la dirección del jugador es la primera en hacer uso de la función `managedTokenValidation` explicada con anterioridad. Explicaremos únicamente el código de su _callback_. Este, se encarga de comprobar que la dirección recibida como parámetro de la ruta es válida. De ser así genera y envía un JSON con los datos de la acción realizada así como el _token_ del usuario y la dirección solicitada.

En caso de que la dirección no sea valida, se retornará un error `400` con un JSON asociado para informar del error.

#### `GET /user/:token/stop`
Mediante el uso de esta ruta, los clientes con un _token_ válido podrán solicitar que su personaje se detenga.

``` javascript
/**
 * Stops the player movement.
 */
this.server.get('/user/:token/stop', function(req, res, next) {
  var token = req.params.token;

  return self.managedTokenValidation(req, res, next, function() {
    var answer = { token: token, action: 'stop' };
    res.send(answer);
    self.callback(answer);
  });
});
```

La ruta es relativamente sencilla. En su _callback_ únicamente se genera un mensaje de confirmación que contiene el nombre de la acción y el _token_ del cliente.

#### `POST /user/:token/say`
Está es la única ruta `post` del servidor y en la encargada de transmitir mensajes de los usuarios. Un ejemplo de llamada de esta ruta sería el siguiente:

```
ip:3000/user/2wssKDxDbTkwKq3Ur31jkOqEBfEXT6Vh/say?message=Hola
```
Como puede observarse, en este caso se espera que el mensaje se especifique mediante el parámetro opcional `?message=`.

``` javascript
/**
 * Sends a message that will be displayed on the chat panel.
 */
this.server.post('/user/:token/say', function(req, res, next) {
  var token = req.params.token;
  var message = req.params.message;

  return self.managedTokenValidation(req, res, next, function() {
    var answer = { token: token, action: 'say', message: message };
    res.send(answer);
    self.callback(answer);
  });
});
```

El código de esta ruta es nuevamente muy sencillo pues solo requiere consultar los parámetros y generar un JSON de respuesta con la acción solicitada, el _token_ del cliente y el mensaje recibido.

### Eliminación de un _token_
Como se mostró anteriormente, transcurridos 3600 segundos desde la creación de un _token_, éste debe ser eliminado del _array_ de _tokens_. Para hacer esto, definimos la siguiente función:

``` javascript
RestServer.prototype.removeToken = function(token) {
  var index = tokens.indexOf(token);

  if (index != -1) {
    tokens.splice(index, 1);
  }
}
````

La misma únicamente busca la posición del `token` recibido como parámetro y, de existir, lo elimina mediante la función `splice`.

### Action callback
Anteriormente vimos como todas las rutas tenían una llamada a una función `callback`. Esta es asignada mediante la siguiente función:

``` javascript
/**
 * Sets an action callback that will be executed every time a
 * new request is received.
 *
 * @param {callback} callback to be executed on request.
 */
RestServer.prototype.setActionCallback = function(callback) {
  this.callback = callback;
}
```

En la definición del punto de entrada se mostrará como asociamos el servidor REST con el servidor WebSocket mediante esta callback, de tal manera que cada petición a la API RESTful sea comunicada a todos los clientes de WebSocket.

### Función `start`
La última función por definir es la función `start` cuya función es arrancar el servidor (ponerlo a escuchar peticiones) en el puerto especificado anteriormente. El código de la función es el siguiente:

``` javascript
/**
 * Starts the server using the specified port.
 */
RestServer.prototype.start = function() {
  this.server.listen(REST_PORT, function() {
    console.log('Rest server listening on port %d', REST_PORT);
  });
}
```

Como paso final, añadiremos la siguiente linea al final del fichero para exportar el objeto `RestServer` y poder usarlo en otros ficheros:

``` javascript
module.exports = RestServer;
```

### Validación de una dirección
La ruta `GET /user/:token/move/:direction` hacía uso de una función denominada `isValidDirection`. Esta es la encargada de garantizar que el valor de una dirección recibida esté entre los valores esperados. Su código puede ser visto a continuación, y el mismo ha de ser incluido al final del fichero:

``` javascript
/**
 * Checks if a given direction value is valid.
 *
 * @param {direction} the direction value to be checked.
 * @return whether the received direction is valid or not.
 */
function isValidDirection(direction) {
  return ['down', 'left', 'right', 'up'].indexOf(direction) != -1;
}
```

El funcionamiento es muy sencillo. Generamos un _array_ con los valores posibles y seleccionamos el índice en el que se encuentra la dirección recibida. De no existir, la función devolvería `false` y en caso contrario, `true`.

### Código completo

A continuación se puede ver el código completo del servidor REST:

``` javascript
var randtoken = require('rand-token');
var restify = require('restify');

var REST_PORT = 3000;

var RestServer = function(callback) {
  this.tokens = [];

  this.server = restify.createServer();

  this.server.use(restify.acceptParser(this.server.acceptable));
  this.server.use(restify.queryParser());
  this.server.use(restify.bodyParser());

  /* Enable cross-origin */
  this.server.use(restify.CORS());
  this.server.use(restify.fullResponse());

  this.createRoutes();
}

RestServer.prototype.createRoutes = function() {
  var self = this;

  /**
   * Request a token. Must be the first call to use the other routes.
   */
  this.server.get('/user/:name', function(req, res, next) {
    var name = req.params.name;
    var token = randtoken.generate(32); /* Generate a new token */

    /* Save user token */
    self.tokens.push(token);

    /* Set timeout for the token. Will be valid for 3600 seconds */
    setTimeout(function() { self.removeToken(token); }, 3600000);

    var answer = { action: 'connect', name: name, token: token, expiresIn: 3600};
    res.send(answer);
    self.callback(answer);

    return next();
  });

  /**
   * Changes movement direction. Valid parameters are 'left', 'right',
   * 'up' and 'down'. Any other direction parameter will be ignored.
   */
  this.server.get('/user/:token/move/:direction', function(req, res, next) {
    var token = req.params.token;
    var direction = req.params.direction;

    return self.managedTokenValidation(req, res, next, function() {
      if (isValidDirection(direction)) {
        var answer = { token: token, action: 'move', direction: direction };
        res.send(answer);
        self.callback(answer);
      } else {
        res.send(400, { token: token, error: "That is not a valid" +
                " direction. Directions supported are" + 
                " 'down', 'left', 'right', 'up'" });
      }
    });
  });

  /**
   * Sends a message that will be displayed on the chat panel.
   */
  this.server.post('/user/:token/say', function(req, res, next) {
    var token = req.params.token;
    var message = req.params.message;

    return self.managedTokenValidation(req, res, next, function() {
      var answer = { token: token, action: 'say', message: message };
      res.send(answer);
      self.callback(answer);
    });
  });

  /**
   * Stops the player movement.
   */
  this.server.get('/user/:token/stop', function(req, res, next) {
    var token = req.params.token;

    return self.managedTokenValidation(req, res, next, function() {
      var answer = { token: token, action: 'stop' };
      res.send(answer);
      self.callback(answer);
    });
  });
}

/**
 * Sets an action callback that will be executed every time a
 * new request is received.
 *
 * @param {callback} callback to be executed on request.
 */
RestServer.prototype.setActionCallback = function(callback) {
  this.callback = callback;
}

/**
 * Starts the server using the specified port.
 */
RestServer.prototype.start = function() {
  this.server.listen(REST_PORT, function() {
    console.log('Rest server listening on port %d', REST_PORT);
  });
}

/**
 * If exists, remove the token received from the array of tokens.
 *
 * @param {token} token to be removed.
 */
RestServer.prototype.removeToken = function(token) {
  var index = tokens.indexOf(token);

  if (index != -1) {
    tokens.splice(index, 1);
  }
}

/**
 * Checks if a given token is valid (stored and active).
 *
 * @param {token} the token to be checked.
 * @return wheter the received token is valid or not.
 */
RestServer.prototype.isValidToken = function(token) {
  return this.tokens.indexOf(token) != -1;
}

/**
 * Performs token validation, returning a message error if not valid or
 * executing a callback otherwise.
 *
 * @param {res} restify response.
 * @param {req} restify request.
 * @param {next} restify next.
 * @param {callback} callback to be executed on success.
 * @return result of next() execution.
 */
RestServer.prototype.managedTokenValidation =
          function(req, res, next, callback) {
  var token = req.params.token;

  if (this.isValidToken(token)) {
    callback();
  } else {
    res.send(400, { token: token, error: 'Token is invalid or has expired' });
  }

  return next();
}

module.exports = RestServer;

/**
 * Checks if a given direction value is valid.
 *
 * @param {direction} the direction value to be checked.
 * @return whether the received direction is valid or not.
 */
function isValidDirection(direction) {
  return ['down', 'left', 'right', 'up'].indexOf(direction) != -1;
}
```