## Archivo
`www/js/entrevistas.js`

Depende de:
  * [fileApi.js](https://github.com/codenautas/interview-recorder/tree/master/irec/www/js)
  * ~~[cordova.js](http://cordova.apache.org/docs/en/4.0.0/index.html)~~
  * ~~[org.apache.cordova.file](http://docs.phonegap.com/en/edge/cordova_file_file.md.html)~~
  
Define:
  *objeto* `entrevistas`
  
## Propiedades

### ~~`entrevistas.listas`~~ `entrevistas.lista`

Esta propiedad puede ser un array vacío, si no hay entrevistas guardadas. Si existen entrevistas, cada elemento de este array es un objeto que contiene información de cada entrevistas. Las entrevistas, de existir, se cargan al llamar al método `initialize()`.

## Métodos
### `initialize()`

De existir entrevistas, el método `initialize()` guarda los objetos entrevistas en `entrevistas.lista` a través del método `obtenerEntrevistas(callback)`.

----------

### `agregar(entrevista, callback)`

Agrega una entrevista a la propiedad `entrevistas.listas` y la guarda utilizando el método  `guardarEntrevistas`.

**Argumentos**
  * entrevista - *{Object}*: Objeto que contiene la información de la entrevista
  * callback - *{Function}*: funcion que se ejecuta cuando el comando termina de procesarse. La funcion recibe:
    * entrevista - *{Object}*: Objeto que contiene la información de la entrevista
    
----------

### `guardarEntrevistas(callback)`

Guarda el objeto `entrevista.lista` convertido a string en un archivo de texto mediante el método ~~`writeTextFile`~~ `fileApi.writeTextFile`

**Argumentos**
  * callback - *{Function}*: funcion que se ejecuta cuando el comando termina de procesarse. La funcion no recibe parámetros.
  
  
---------- 
### `obtenerEntrevistas(callback)`

Busca el archivo con el nombre `entrevistas.json`,  donde están grabadas las entrevistas. Si no existe, lo crea. Ejecuta la función `callback` cuando la operación termina.  Internamente la función crea un fileReader sobre el *[fileEntry]* y ejecuta el callback con los parámetros que obtiene `result` del reader. 

**Argumentos**
  * callback - *{Function}*: funcion que se ejecuta cuando el comando termina de procesarse. La funcion  recibe: 
    * error - *{Object/String}*: el error, si existiera alguno, de lo contrario `null`.
    * ~~content - *{FileEntry}*: la referencia al objeto *[fileEntry]* que representa el archivo buscado.~~
    * content - *{String}*: contenido del archivo de entrevistas en formato de texto. Resultado de `JSON.stringify(entrevistas.lista)`


[FileEntry]: http://docs.phonegap.com/en/edge/cordova_file_file.md.html#FileEntry