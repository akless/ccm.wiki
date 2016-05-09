## Teil 4: Layout und Echtzeitkommunikation

### Layout
Im Frontend haben wir nun genau die HTML-Struktur erreicht, die wir eingangs überlegt hatten. Um die Gestaltung des Webseitenbereichs abzuschließen, fehlt allerdings noch das CSS für die optische Gestaltung. Hierzu binden wir über die Standardkonfiguration eine CSS-Datei ein:

```js
config: {
  html:  [ ccm.store, { local: 'templates.json' } ],
  key:   'test',
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
  style: [ ccm.load, 'style.css' ],  // Einbindung einer CSS-Datei
  user:  [ ccm.instance, 'http://kaul.inf.h-brs.de/ccm/components/user.js' ]
},
```

In der eingebundenen CSS-Datei können wir nun das CSS für die optische Gestaltung unseren Webseitenbereichs angeben:

```css
.ccm-chat > .messages {
  display: table;
  padding: 0.5em;
}

.ccm-chat > .messages > div > .text {
  border: 0;
}

.ccm-chat > .messages > div {
  display: table-row;
}

.ccm-chat > .messages > div > div {
  display: table-cell;
}

.ccm-chat > .messages > .message > .name:after {
  content: ':';
  padding-right: 0.5em;
}
```

### Echtzeitkommunikation
...