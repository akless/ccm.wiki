## Teil 4: Speicherung, Layout und Echtzeit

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

In der eingebundenen CSS-Datei können wir nun das CSS für die optische Gestaltung unseres Webseitenbereichs angeben:

```css
/* style.css */
.ccm-chat > .messages {
  display: table;
  padding: 0.5em;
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

Bei CSS-Regeln zur Gestaltung des Webseitenbereichs einer _ccm_-Instanz gilt es zu beachten, dass diese Regeln andere Webseitenbereiche per _ccm_-Konvention nicht beeinflussen dürfen. Jemand der eine Komponente einbettet, muss sich immer darauf verlassen können, dass diese nur Einfluss auf den ihr dabei zugewiesenen Webseitenbereich nimmt. Hält sich eine Komponente nicht daran, ohne darauf ausdrücklich in deren Dokumentation hinzuweisen, hat dies negative Auswirkungen auf die Akzeptanz und die Komponente wird im Zweifelsfall nicht mehr genutzt.

Aus diesem Grund beginnt jede CSS-Regel mit der HTML-Klasse des Webseitenbereichs, die sich, wenn nicht anders konfiguriert, aus dem Präfix `ccm` und dem Namen der Komponente zusammensetzt, in unserem Fall also die HTML-Klasse `ccm-chat`. Zum Selektieren innerer HTML-Tags wird zudem der Kind-Selektor `>` verwendet, um zu vermeiden, dass die CSS-Regeln Einfluss auf HTML-Tags nehmen, die von anderen in unserem Webseitenbereich eingebetteten Komponenten stammen. Man darf nicht vergessen, dass jederzeit eine _ccm_-Komponente auch nachträglich noch in einen beliebigen Webseitenbereich einsetzbar ist. Das bedeutet, dass im Grunde jeder die Freiheit hat nachträglich eine andere _ccm_-Komponente beispielsweise in den Webseitenbereich für unser Eingabefeld einzubetten.


### Echtzeitkommunikation
Als letztes fehlt nun noch die Echtzeitkommunikation.