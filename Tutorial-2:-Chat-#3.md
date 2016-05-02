## Teil 3: Gestaltung des Webseitenbereichs ##

### Einbindung der HTML-Templates ###
Um den Webseitenbereich gestalten zu können, benötigen wir die vorbereiteten HTML-Templates. In der Standardkonfiguration  binden wir hierzu einen weiteren Datenspeicher ein, den wir mit den in der `templates.json` enthaltenen Datensätzen, also den HTML-Templates, initialisieren:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  config: {
    store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
    key:   'test'
    html:  [ ccm.store, 'templates.json' ]  // Einbindung der HTML-Templates
  },
  Instance: function () {...}
} );
```

Über die dadurch eingeführte Instanzvariable `html` können wir 

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
