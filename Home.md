# Interview recorder

## Librerias y framework

  * [jQuery 1.11.1](http://api.jquery.com/)
  * [jQuery Mobile 1.4.5](http://api.jquerymobile.com/)
  * [jQuery Touch Punch](http://touchpunch.furf.com/)
  * [Cordova 4.3.0](http://cordova.apache.org/docs/en/4.0.0/index.html)
  * [Phonegap 4.2.0-0.26.0](http://docs.phonegap.com/en/4.0.0/index.html)

## Plugins

### org.apache.cordova.media
[Documentacion](http://docs.phonegap.com/en/edge/cordova_media_media.md.html) | [Repositorio del plugin](https://github.com/apache/cordova-plugin-file)

### org.apache.cordova.file
[Documentacion](http://docs.phonegap.com/en/edge/cordova_file_file.md.html) | [Repositorio del plugin](https://github.com/apache/cordova-plugin-media)

## Inicializacion

La inicializacion se realiza en el archivo www/index.js cuando los 3 eventos de carga principales se cumplen

  * Carga de DOM - `$(document).ready()`
  * Inicializacion de jQueryMobile - `mobileinit` event
  * Cordova - `deviceready` event

Referencia: [index.js](index.js)

Funciones: [helpers.js](Helper-Functions)

## APIs

### [FileAPI](FileAPI.js)
Se encarga de hacer de interfaz con el file plugin, una vez que se inicializa mantiene una referencia a cordova.file.externalDataDirectory en fileapi.dir

### [Entrevistas](Entrevistas.js)
Inicializa y mantiene el archivo de entrevistas a traves de FileAPI

### [Guias](Guias.js)
Inicializa y mantiene el archivo de guias a traves de FileAPI

### [RecordAPI](RecordAPI.js)
Brinda funcionalidad a la interfaz de grabacion usando Guias y Entrevistas

### [RevisionAPI](RevisionAPI.js)
Brinda funcionalidad a la interfaz de revision usando Guias y Entrevistas