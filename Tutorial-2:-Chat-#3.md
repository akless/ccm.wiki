## Teil 3: Gestaltung des Webseitenbereichs ##

### Einbindung der HTML-Templates ###
Um den Webseitenbereich gestalten zu können, benötigen wir die vorbereiteten HTML-Templates. Hierzu binden wir in der standardkonfiruation einen weiteren _ccm_-Datenspeicher der Ebene 1 ein, den wir mit den in der _templates.json_ enthaltenen Datensätzen initialisieren:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  config: {
    store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
    key:   'test'
    html:  [ ccm.store, 'templates.json' ]  // Einbindung der vorebereiteten HTML-Templates
  },
  Instance: function () {...}
} );
```

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
