En un planteamiento inicial, se definió un cliente desde el cual un usuario pudiese mandar las peticiones al servidor mediante una API RESTful o a través de SOAP. Si bien esta tarea parecía sencilla inicialmente, el uso de este protocolo se eliminó de la versión final por el escaso soporte ofrecido en Node.js para crear un servicio web SOAP.

## Módulos SOAP

En este apartado se hablará brevemente de los módulos SOAP de Node.js y de los problemas encontrados con cada uno de ellos.

### `node-soap`

El primero de los módulos valorados para desarrollar un servicio web SOAP fue [node-soap](https://github.com/vpulim/node-soap), desarrollado por [Vinay Pulim](https://github.com/vpulim), el cual cuenta con un cliente y un pequeño servidor. Un ejemplo de su implementación sería el siguiente:

``` javascript
var myService = {
  MyService: {
    MyPort: {
      MyFunction: function(args) {
        return {
          name: args.name
        };
      },

      MyAsyncFunction: function(args, callback) {
        callback({
          name: args.name
        })
      },

      HeadersAwareFunction: function(args, cb, headers) {
        return {
          name: headers.Token
        };
      }
    }
  }
}

var xml = require('fs').readFileSync('myservice.wsdl', 'utf8'),
  server = http.createServer(function(request,response) {
    response.end("404: Not Found: "+request.url)
  });

server.listen(8000);
soap.listen(server, '/wsdl', myService, xml);
```

Aunque a la vista está que su uso es sencillo, el módulo requiere de un fichero `wsdl` para funcionar. El mismo fue definido, sin embargo todas las pruebas realizadas con el servicio arrancado, fallaban del lado del servidor sin informar del error acontecido, lo que llevó a descartar este módulo.

### `soap-server`

El segundo y último módulo disponible para definir un servidor SOAP es [soap-server](https://github.com/tan-tan-kanarek/node-soap-server), un proyecto bastante antiguo que cuenta con la ventaja de generar automáticamente el fichero `wsdl`. Un ejemplo de su uso se puede ver a continuación:

``` javascript
var soap = require('soap-server');

function MyTestService(){
}
MyTestService.prototype.test1 = function(myArg1, myArg2){
    return myArg1 + myArg2;
};

var soapServer = new soap.SoapServer();
var soapService = soapServer.addService('testService', new MyTestService());

soapServer.listen(1337, '127.0.0.1');
```

Nuevamente, este módulo fue descartado por presentar muchos problemas en su código. Entre los identificados están los siguientes:
* Namespaces _hardcodeados_ que hace que el consumo del servicio desde otros clientes sea extremadamente difícil.
* Errores en la generación del fichero `wsdl`.
* Escaso control en los nombres de los datos retornados. A no ser que se usen tipos complejos, todos los datos se identifican por el nombre `return`.

Estos y algunos problemas más intentaron ser resueltos _parcheando_ el código de Github. sin embargo, dado el escaso margen temporal para finalizar el proyecto, se decidió prescindir de SOAP.