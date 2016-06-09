## Teil 4: Speicherung, Layout und Echtzeit

### Aktualisierung des Datensatzes
Zum Speichern einer neuen Eingabe ergänzen wir nun die beiden folgenden Anweisungen:

```js
onsubmit: function () {
  var value = ccm.helper.val( ccm.helper.find( self, 'input' ).val().trim() );
  if ( value === '' ) return;
  dataset.messages.push( { name: ..., text: value } );        // Lokale Aktualisierung
  self.store.set( dataset, function () { self.render(); } );  // Aktualisierung im ccm-
  return false;                                               // Datenspeicher/Datenbank
}
```

Zum Speichern der Eingabe aktualisieren wir zunächst lokal den Datensatz, indem wir mittels `.push()` eine neue Nachricht, gemäß der von uns eingangs definierten Datenstruktur, hinzufügen. Anschließend aktualisieren wir den Datensatz dann im _ccm_-Datenspeicher (und damit in der serverseitigen Datenbank) über dessen set-Methode, an die wir den lokal aktualisierten Datensatz und eine anonyme Funktion als Callback übergeben. Innerhalb des Callbacks lassen wir unsere _ccm_-Instanz den Webseitenbereich neu rendern, wodurch dann auch wieder der aktuellste Zustand des Chats dargestellt wird.

### Ermittlung des Benutzernamens
Beim Speichern einer neuen Nachricht muss auch der Benutzername des Autoren der Nachricht angegeben werden. Um an diesen zu gelangen, binden wir über die Standardkonfiguration unserer Komponente eine Instanz der _ccm_-Komponente `user2` ein, über die wir den Benutzer beim Abschicken einer neuen Nachricht zur Authentifizierung (falls noch nicht erfolgt) auffordern und den Benutzernamen ermitteln wollen:

```js
config: {
  html:  [ ccm.store, { local: 'templates.json' } ],
  key:   'test',
  store: [ ccm.store, { url: 'ws://ccm2.inf.h-brs.de/index.js', store: 'chat' } ],
  user:  [ ccm.instance, 'http://kaul.inf.h-brs.de/ccm/components/user2.js' ]
},
```

Die eingebundene user-Instanz steht uns nun über die Instanzvariable `user` zur Verfügung und wir können sie beim Speichern einer neuen Eingabe wie folgt einsetzen:

```js
onsubmit: function () {
  var value = ccm.helper.val( ccm.helper.find( self, 'input' ).val().trim() );
  if ( value === '' ) return;
  self.user.login( function () {  // Nutzung der user-Instanz für Authentifizierung
    dataset.messages.push( { user: self.user.data().key, text: value } );
    self.store.set( dataset, function () { self.render(); } );
  } );
  return false;
}
```

Mit der Anweisung `self.user.login` fordern wir zur Authentifizierung auf, falls der Benutzer noch nicht eingeloggt ist. Als ersten Parameter übergeben wir einen Callback, über den wir festlegen was nach erfolgreicher Authentifizierung ausgeführt werden soll. Im Callback befinden sich dann die beiden Anweisungen zum Speichern der neuen Nachricht. Dort geben wir diesmal auch den Benutzernamen an, den wir nun mit `self.user.data().key` ermitteln können.

Was noch alles mit einer user-Instanz machbar ist, kann der zugehörigen [API](http://akless.github.io/ccm-developer/api/user/) entnommen werden.

### Optische Gestaltung des Webseitenbereichs
Im Frontend haben wir bereits genau die HTML-Struktur erreicht, die wir eingangs überlegt hatten. Um die Gestaltung des Webseitenbereichs abzuschließen, fehlt allerdings noch das CSS für die optische Gestaltung. Hierzu binden wir über die Standardkonfiguration eine CSS-Datei ein:

```js
config: {
  html:  [ ccm.store, { local: 'templates.json' } ],
  key:   'test',
  store: [ ccm.store, { url: 'ws://ccm2.inf.h-brs.de/index.js', store: 'chat' } ],
  style: [ ccm.load, 'style.css' ],  // Einbindung einer CSS-Datei
  user:  [ ccm.instance, 'http://kaul.inf.h-brs.de/ccm/components/user2.js' ]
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

Aus diesem Grund beginnt jede CSS-Regel mit der HTML-Klasse des Webseitenbereichs, die sich, wenn nicht anders konfiguriert, aus dem Präfix `ccm` und dem Namen der Komponente zusammensetzt, in unserem Fall also die HTML-Klasse `ccm-chat`. Zum Selektieren innerer HTML-Tags wird zudem der Kind-Selektor `>` verwendet, um zu vermeiden, dass die CSS-Regeln Einfluss auf HTML-Tags nehmen, die von anderen in unserem Webseitenbereich eingebetteten Komponenten stammen. Man darf nicht vergessen, dass jederzeit eine _ccm_-Komponente auch nachträglich noch in einen beliebigen Webseitenbereich einbettbar ist. Das bedeutet, dass im Grunde jeder die Freiheit hat nachträglich eine andere _ccm_-Komponente beispielsweise in den Webseitenbereich für unser Eingabefeld einzubetten.


### Echtzeitkommunikation
Als letztes fehlt noch die Echtzeitkommunikation, damit wir neue Nachrichten anderer Benutzer direkt angezeigt bekommen. Den ersten Schritt hierzu haben wir bereits getan, indem wir in der Standardkonfiguration bei der Einbindung des _ccm_-Datenspeichers, der den zu visualisierenden Datensatz enthält, als Präfix für die URL zur Serverschnittstelle `ws` statt `http` angegeben haben. Damit haben wir dem Server signalisiert, dass unsere _ccm_-Instanz vom Server über neue Daten zu informieren ist. Unsere Aufgabe ist es also nur noch auf neue Daten zu reagieren, diese auszuwerten und den Webseitenbereich entsprechend zu aktualisieren. Hierzu müssen wir einmalig im _ccm_-Datenspeicher eine onChange-Funktion hinterlegen, die bei neuen vom Server erhaltenen Daten automatisch aufgerufen wird und diese entgegennimmt. Um dies zu tun, geben wir für unsere _ccm_-Instanz zunächst eine init-Methode an, die von _ccm_ automatisch beim Erzeugen der Instanz einmalig aufgerufen wird:

```js
Instance: function () {
  var self = this;
  self.init = function ( callback ) {
    ...
    callback();
  };
  self.render = function ( callback ) {...}
}
```

Genau wie die render-Methode erhält sie als ersten Parameter einen (diesmal nicht optionalen) Callback, der nach Abschluss aller hier definierten Anweisungen von uns aufzurufen ist. Die init-Methode dient üblicherweise zur weiteren nachträglichen Konfiguration der _ccm_-Instanz. In diesem Fall wollen wir hier für den _ccm_-Datenspeicher die onChange-Funktion festlegen:

```js
self.init = function ( callback ) {
  self.store.onChange = function () { self.render(); };
  callback();
};
```

Innerhalb der onChange-Funktion sparen wir uns hier die genauere Auswertung, welche Daten sich genau wie geändert haben und rendern unseren Webseitenbereich einfach neu, so dass dadurch wieder der aktuellste Zustand des Chats dargestellt wird.

### Ergebnis im Browser
Durch die Erstellung einer kleinen HTML-Datei, die wir anschließend in einem Browser öffnen, können wir uns das Ergebnis nun anschauen:

```html
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">
<script src="ccm.js"></script>
<script>
  ccm.render( 'ccm.chat.js' );
</script>
```

Voraussetzung ist, dass die `index.html`, `ccm.chat.js` und auch die [Laufzeitumgebung](Runtime-Environment) `ccm.js` im selben Ordner liegen. Sonst sind wie üblich entsprechende Pfadangaben zu ergänzen.

***

[← Zurück zu Teil 3](Tutorial-2%3A-Chat %233) &nbsp;**|**&nbsp; [Weiter zu Tutorial 3 →](Tutorial-3%3A-App)