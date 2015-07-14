## Archivo
`www/js/fileapi.js`

Depende de:
  * [cordova.js](http://cordova.apache.org/docs/en/4.0.0/index.html)
  * [org.apache.cordova.file](http://docs.phonegap.com/en/edge/cordova_file_file.md.html)

Define: 
  * objeto `fileApi`

## Propiedades

### `fileApi.dir`
*{[DirectoryEntry]}*

la propiedad se asigna al inicializar el objeto a traves del metodo `initialize()`, hasta entonces sera `undefined`. Una vez asignado, el valor de `fileApi.dir` es un [DirectoryEntry] en referencia al directorio [cordova.file.externalDataDirectory]

## Metodos

### `initialize(callback)`
Inicializa el objeto `fileApi` llamando a `window.resolveLocalFileSystemURL(path)` y asignando la propiedad `fileApi.dir` al *[DirectoryEntry]* que devuelve ese llamado. Se configura `fileApi.dir` como directorio *raiz* para trabajar con archivos y directorios. Ejecuta la funcion *callback* provista como argumento.

**Argumentos**
  * callback - *{Function}*: funcion que se ejecuta cuando el llamado a `initialize()` se completa. La funcion recibe:
    * error - *{Object/String}*: si hay algun error, vuelve como primer parametro, de lo contrario es `null`
    * dirEntry - *{DirectoryEntry}*: la referencia al objeto *[DirectoryEntry]* que queda asignado en `fileApi.dir`, por defecto se usa [cordova.file.externalDataDirectory], variable provista por el file plugin

----------

### `getDir(nombre, callback)`
Obtiene una referencia *[DirectoryEntry]* a un directorio relativo a `fileApi.dir`. De no existir el directorio, se crea.

**Argumentos**
  * nombre - *{String}*: el nombre del directorio que se desea obtener
  * callback - *{Function}*: funcion que se ejecuta cuando el comando termina de procesarse. La funcion recibe:
    * error - *{Object/String}*: el error, si existiera alguno, de lo contrario `null`
    * dir - *{DirectoryEntry}*: la referencia al objeto *[DirectoryEntry]* que representa el directorio requerido

----------

### `readDir(directoryEntry, callback)`
Obtiene el contenido de un directorio en base a un *[DirectoryEntry]*. Internamente la funcion crea un `reader` sobre el *[DirectoryEntry]* y ejecuta el callback con el resultado de `readEntries()`.

**Argumentos**
  * directoryEntry - *{DirectoryEntry}*: el directorio del cual se quiere obtener el listado de directorios y archivos
  * callback - *{Function}*: funcion que se ejecuta cuando el comando termina de procesarse. La funcion recibe:
    * error - *{Object/String}*: el error, si existiera alguno, de lo contrario `null`
    * entries - *{Array}*: un array de *[DirectoryEntry]* y *[FileEntry]*


**Ejemplo**

Crear y obtener la referencia al directorio `audio` y todos los archivos que contenga (`getDir` y `readDir`):
```javascript
// obtenemos la referencia al directorio audio
fileApi.getDir('audio', function(err, dirEntry) {
  if(err) {
    console.log('error obteniendo directorio audio');
    console.log(err);
    return;
  }
  // con el directoryEntry que devuelve obtenemos
  // el contenido del directorio y lo listamos en consola
  fileApi.readDir(dirEntry, function(contenido) {
    $.each(contenido, function(i,e){
      console.log(e);
    });
  });
});
```
----------

### `writeTextFile(nombre, contenido, callback)`
Escribe el `contenido` provisto en un archivo de texto `nombre`. Ejecuta la funcion `callback` cuando la operacion termina. Si el archivo no existe es creado durante el proceso.

**Argumentos**
  * nombre - *{String}*: nombre del archivo a crear/grabar, relativo a la ruta de `fileApi.dir`. No pueden escribirse archivos en niveles superiores a `fileApi.dir`
  * contenido - *{String}*: contenido a grabar en el archivo
  * callback - *{Function}*: funcion a ejecutar cuando el proceso termina. Esta funcion recibe como argumentos:
    * content - *{String}*: el contenido que se guardo en el archivo

**Ejemplo**

Escribir 'hola' en un archivo *hola.txt*:
```javascript
fileApi.writeTextFile('hola.txt', 'hola', function(contenido){
  console.log('se escribio "hola" en el archivo "hola.txt"');
});
```
----------

### `readTextFile(nombre, callback)`
Obtiene el contenido de un archivo de texto *nombre* y ejecuta el callback con el resultado. El archivo tiene que ser relativo a `fileApi.dir`

**Argumentos**
  * nombre - *{String}*: el nombre del archivo a leer
  * callback - *{Function}*: funcion a ejecutar cuando el proceso termina. Esta funcion recibe como argumentos:
    * contenido - *{String}*: el contenido del archivo leido

**Ejemplo**

Obtener el contenido del archivo de texto *hola.txt*:
```javascript
fileApi.readTextFile('hola.txt', function(contenido){
  console.log('El contenido de "hola.txt" es:');
  console.log(contenido);
});
```
----------

### `onError(error)`
Funcion generica que se asigna a todas las llamadas que requieren un *fail callback*. De momento solo escribe a `console`


[DirectoryEntry]: http://docs.phonegap.com/en/edge/cordova_file_file.md.html#DirectoryEntry
[FileEntry]: http://docs.phonegap.com/en/edge/cordova_file_file.md.html#FileEntry
[cordova.file.externalDataDirectory]: https://github.com/apache/cordova-plugin-file