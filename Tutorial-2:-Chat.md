In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit HTML-Template, Datenspeichern, CSS und Echtzeitkommunikation gearbeitet wird.

### Grundgerüst der Komponente ###
Wir starten mit dem folgenden Grundgerüst für unsere Chat-Komponente:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  Instance: function () {
    this.render = function ( callback ) {
      var element = ccm.helper.element( this );
      ...
      if ( callback ) callback();
    }
  }
} );
```
