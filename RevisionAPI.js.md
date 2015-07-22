## Archivo
`www/js/revisionapi.js`

Depende de:
  * [cordova.js](http://cordova.apache.org/docs/en/4.0.0/index.html)
  * [org.apache.cordova.file](http://docs.phonegap.com/en/edge/cordova_file_file.md.html)
  * [org.apache.cordova.media](http://docs.phonegap.com/en/edge/cordova_media_media.md.html)

Define: 
  * objeto `revisionApi`

## Propiedades

### `revisionApi.playTime`
*{[getCurrentPosition](http://docs.phonegap.com/en/edge/cordova_media_media.md.html#media.getCurrentPosition)}*

Es la posición actual de reproducción. La seteamos en 0 al iniciar y al resetear. Se consulta para rew10" y para generar los botones de acceso directo a los tags.

### `revisionApi.mediaStartDate`
### `revisionApi.dirty`
### `revisionApi.mediaDuration`
### `revisionApi.entrevista`
### `revisionApi.colorTagPasado`
### `revisionApi.colorTagPendiente`
### `revisionApi.isPlaying`
### `revisionApi.interval`
### `revisionApi.currentTime`

## Metodos

### `reset()`
----------
### `initialize()`
----------
### `pausa()`
----------
### `onUpdate()`
----------
### `seek(ms)`
----------
### `play()`
----------
### `createTagButton(ref)`
----------
### `onSuccess()`
----------
### `load(entrevistaId)`
----------
### `createSeekButton(time)`
----------
### `onStatus(status)`
----------
### `stop()`
----------
### `volver10()`
----------
### `onError(error)`
Funcion generica que se asigna a todas las llamadas que requieren un *fail callback*. De momento solo escribe a `console`
