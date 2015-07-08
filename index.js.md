## Archivo
`www/js/index.js`

Se encarga de esperar eventos de inicializacion de librerias y/o carga del `HTML` y ejecutar la funcion `init()` para inicializar la aplicacion.

Internamente genera un [$.Deferred()](https://api.jquery.com/jquery.deferred/) para los eventos:
  * `mobileinit` de [jQueryMobile](https://api.jquerymobile.com/mobileinit/)
  * `deviceready` de [Cordova](https://cordova.apache.org/docs/en/4.0.0/cordova_events_events.md.html#deviceready)
  * `$(document).ready()` que es la funcion de jQuery que se ejecuta cuando el DOM esta listo para ser manipulado

### `init()`
La funcion `init()` se ejecuta cuando las librerias y el DOM estan listos a traves de:
```javascript
$.when(deviceReady, jqmReady, documentReady).then(init);
```
Configura jQueryMobile con las [optimizaciones recomendadas](http://demos.jquerymobile.com/1.3.2/faq/how-configure-phonegap-cordova.html) para una aplicacion de Phonegap.

Inicializa [`fileApi`](FileAPI.js) y ejecuta el callback para terminar de inicializar los objetos de la aplicacion.

## Inicializacion de DOM y eventos
Luego de la declaracion de la funcion `init()` se definen [*event listeners*](https://api.jquerymobile.com/category/events/) para las [*paginas* de jQueryMobile](http://demos.jquerymobile.com/1.4.5/pages/)

Dentro de los *listeners* correspondientes se definen *listeners* para elementos pertinentes a cada pagina. Con este formato:
```javascript
$('#id_de_pagina').on('pagecreate', function(createEvent) {
  //elemento que se encuentra en la pagina #id_de_pagina
  $('#boton1').on('click', function(clickEvent) {
    // codigo
  });
});
```