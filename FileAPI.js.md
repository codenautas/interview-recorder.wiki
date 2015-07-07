## Archivo
`www/js/fileapi.js`

Depende de:
  * cordova.js
  * org.apache.cordova.file

## Propiedades

### `fileapi.dir`
*{DirectoryEntry}*

la propiedad se asigna al inicializar el objeto a traves del metodo `initialize()`, hasta entonces sera `undefined`.

## Metodos

### initialize(callback)
Inicializa el objeto `fileapi` llamando a `window.resolveLocalFileSystemURL(path)` y asignando la propiedad `fileapi.dir` al *DirectoryEntry* que devuelve ese llamado. Se configura `fileapi.dir` como directorio *raiz* para trabajar con archivos y directorios.
