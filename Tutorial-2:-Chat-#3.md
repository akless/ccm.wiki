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
    html:  [ ccm.store, { local: 'templates.json' ]  // Einbindung der HTML-Templates
  },
  Instance: function () {...}
} );
```

Durch die Eigenschaft `local` erhalten wir einen _ccm_-Datenspeicher der Ebene 1, der initial die in der JSON-Datei angegebenen Datensätzen enthält. Sollte die `templates.json` nicht im selben Ordner liegen, ist der Pfad entsprechend zu ergänzen. Eine _ccm_-Instanz unserer Komponente erhält nun bei ihrer Erzeugung automatisch eine Instanzvariable `html`, über die wir auf den Datenspeicher und somit auch auf dessen get-Methode zugreifen können, um an ein Template zu gelangen.

### Grundstruktur des Webseitenbereichs ###
...

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
