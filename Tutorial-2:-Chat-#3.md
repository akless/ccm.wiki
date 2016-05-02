## Teil 3: Gestaltung des Webseitenbereichs ##

### Einbindung der HTML-Templates ###
Um den Webseitenbereich gestalten zu können, benötigen wir die bereits vorbereiteten HTML-Templates. Hierzu binden wir einen weiteren _ccm_-Datenspeicher der Ebene 1 ein, den wir mit den in der _templates.json_ enthaltenen Datensätzen initialisieren:

```js
config: {
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
  key: 'test'
  html: [ ccm.store, 'templates.json' ]
},
```

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
