## Teil 3: Gestaltung des Webseitenbereichs

### Einbindung der HTML-Templates
Um den Webseitenbereich gestalten zu können, benötigen wir die vorbereiteten HTML-Templates. In der Standardkonfiguration  binden wir hierzu einen weiteren Datenspeicher ein, den wir mit den in der `templates.json` enthaltenen Datensätzen, also den HTML-Templates, initialisieren:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  config: {
    html:  [ ccm.store, { local: 'templates.json' } ],  // Einbindung der HTML-Templates
    key:   'test',
    store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ]
  },
  Instance: function () {
    var self = this;
    self.render = function ( callback ) {
      var element = ccm.helper.element( self );
      self.store.get( self.key, function ( dataset ) {
        if ( dataset === null )
          self.store.set( { key: self.key, messages: [] }, proceed );
        else
          proceed( dataset );
        function proceed( dataset ) {
          ...
          if ( callback ) callback();
        }
      } );
    }
  }
} );
```

Durch die Eigenschaft `local` erhalten wir einen _ccm_-Datenspeicher der Ebene 1, der initial die in der JSON-Datei angegebenen Datensätzen enthält. Sollte die `templates.json` nicht im selben Ordner liegen, ist der Pfad entsprechend zu ergänzen. Eine _ccm_-Instanz unserer Komponente erhält nun bei ihrer Erzeugung automatisch eine Instanzvariable `html`, über die wir auf den Datenspeicher zugreifen können, der die von uns benötigten HTML-Templates enthält.

### Rendern der Grundstruktur ###
Innerhalb der Funktion `proceed` können wir nun als erstes die Grundstruktur für unseren Webseitenbereich rendern, indem wir unser main-Template verwenden:

```js
function proceed( dataset ) {
  element.html( ccm.helper.html( self.html.get( 'main' ) ) );
  if ( callback ) callback();
}
```

Durch den Aufruf von `self.html.get( 'main' )` erhalten wir unser main-Template. Um aus dem in einem Template enthaltenen JSON-Format wieder HTML zu machen, wird das Template der Hilfsfunktion `ccm.helper.html` übergeben. Der Rückgabewert ist dann ein jQuery-Element, dessen repräsentierte DOM-Struktur anschließend durch die Übergabe an `element.html` als neuer Inhalt für unseren Webseitenbreich festgelegt wird. Im Frontend erhalten wir dadurch für unseren Webseitenbereich die folgende HTML-Struktur:

```html
<div id="ccm-chat-1" class="ccm ccm-chat">
  <div class="messages"></div>
</div>
```

### Selektieren eines inneren HTML-Tags
Den durch die Verwendung des Templates entstandenen Bereich `<div class="messages">` wollen wir uns nun in einer privaten Variable merken, um künftig direkt darauf zugreifen zu können:

```js
function proceed( dataset ) {
  element.html( ccm.helper.html( self.html.get( 'main' ) ) );
  var messages_div = ccm.helper.find( self, '.messages' );     // neue private Variable
  if ( callback ) callback();
}
```

Zum Selektieren dieses Bereichs verwenden wir statt jQuery die Hilfsfunktion `ccm.helper.find`. Diese wichtige Hilfsfunktion stellt sicher, dass nur von einer bestimmten _ccm_-Instanz erzeugte HTML-Tags selektierbar sind. Werden innerhalb einer Webseite beispielsweise mehrere Chats über unsere Komponente eingebettet, die dann von verschiedenen _ccm_-Instanzen verwaltet werden, wollen wir ja nur den Bereich `<div class="messages">` unserer _ccm_-Instanz selektieren. Auch wollen wir nicht Bereiche der Webseite selektieren, für die zufällig auch die HTML-Klasse `messages` vergeben wurde. Da wir ja zur Entwicklungszeit noch nicht wissen in welche Webseite wir später eingebettet werden, sollte zum Selektieren innerer HTML-Tags stets `ccm.helper.find` verwendet werden, damit zur Laufzeit keine unerwünschten Seiteneffekte entstehen.

### Rendern der Nachrichten
Nun können wir im selektierten Bereich `<div class="messages">` die bisher im Chat gesendeten Nachrichten rendern. Hierzu iterieren wir über die im Datensatz enthaltenen Nachrichten:

```js
function proceed( dataset ) {
  element.html( ccm.helper.html( self.html.get( 'main' ) ) );
  var messages_div = ccm.helper.find( self, '.messages' );
  for ( var i = 0; i < dataset.messages.length; i++ ) {...}  // Iterierung
  if ( callback ) callback();
}
```

Für jede Nachricht können wir diese nun über unser vorab definiertes message-Template an den Inhalt von `<div class="messages">` anhängen:

```js
for ( var i = 0; i < dataset.messages.length; i++ ) {
  messages_div.append( ccm.helper.html( self.html.get( 'message' ) ) );
}
```

In dem Template befinden sich allerdings noch die Platzhalter `%user%` und `%text%`, die durch konkrete Werte dynamisch zu ersetzen sind. Hierzu übergeben wir an `ccm.helper.html` als zweiten Parameter ein Objekt, über das wir nun angeben können welcher Platzhalter durch welchen konkreten Wert zu ersetzen ist:

```js
for ( var i = 0; i < dataset.messages.length; i++ ) {
  var message = dataset.messages[ i ];
  messages_div.append( ccm.helper.html( self.html.get( 'message' ), {
    name: message.user,
    text: message.text
  } ) );
}
```

Generell kann nie ausgeschlossen werden, dass im Datensatz enthaltene Werte manipuliert sind. Um darin eventuell enthaltene Skripte herauszufiltern, empfiehlt es sich grundsätzlich die in Datensätzen gespeicherten Werte vor ihrer Verwendung an `ccm.helper.val` zu übergeben:

```js
for ( var i = 0; i < dataset.messages.length; i++ ) {
  var message = dataset.messages[ i ];
  messages_div.append( ccm.helper.html( self.html.get( 'message' ), {
    name: ccm.helper.val( message.user ),  // Herausfiltern von Skripten, falls
    text: ccm.helper.val( message.text )   // der Datensatz manipuliert ist.
  } ) );
}
```

Im Frontend würden wir für unseren am Anfang des Tutorials beispielhaft angegebenen Datensatz nun die folgende HTML-Struktur erhalten:

```html
<div id="ccm-chat-1" class="ccm ccm-chat">
  <div class="messages">
    <div class="message">
      <div class="user">akless</div>
      <div class="text">Hello, World!</div>
    </div>
    <div class="message">
      <div class="user">akless</div>
      <div>My second message.</div>
    </div>
  </div>
</div>
```

### Rendern des Eingabefelds
Als nächstes wollen wir nun noch das Eingabefeld an den Inhalt von `<div class="messages">` durch die Verwendung unseres input-Templates anhängen:

```js
function proceed( dataset ) {
  element.html( ccm.helper.html( self.html.get( 'main' ) ) );
  var messages_div = ccm.helper.find( self, '.messages' );
  for ( var i = 0; i < dataset.messages.length; i++ ) {...}
  messages_div.append( ccm.helper.html( self.html.get( 'input' ), {  // Anhängen des
    onsubmit: function () {...}                                      // input-Templates
  } ) );
  if ( callback ) callback();
}
```

Dabei ersetzen wir den im Template enthaltenen Platzhalter `%onsubmit%` durch eine anonyme Funktion, um das onSubmit-Event des Formulars festzulegen. Innerhalb dieser Funktion können wir im Folgenden nun angeben, was beim Abschicken einer neuen Nachricht passieren soll:

```js
onsubmit: function () {
  var value = ccm.helper.val( ccm.helper.find( self, 'input' ).val().trim() );
  if ( value === '' ) return;
  ...                          // Hier kommt dann das Speichern der Eingabe
  return false;
}
```

Als erstes wird der im Eingabefeld eingetragene Wert in der privaten Variable `value` abgelegt. Hierzu wird das Eingabefeld zunächst mit `ccm.helper.find( self, 'input' )` selektiert und mit der jQuery-Methode `.val()` dessen Wert abgefragt. Im ermittelten Wert werden dann noch am Anfang und Ende eventuell enthaltene Leerzeichen mit Hilfe von `.trim()` entfernt. Damit wird verhindert, dass ein Benutzer eine nur aus Leerzeichen bestehende Nachricht abschicken kann. Abschließend wird der resultierende Wert an `ccm.helper.val` übergeben, um im Wert eventuell eingeschmuggelte Funktionen herauszufiltern, damit diese nicht in die Datenbank gelangen.

Durch die Anweisung `if ( value === '' ) return;` werden nur nichtleere Eingaben akzeptiert. Sobald uns eine nichtleere Eingabe vorliegt, gilt es nun diese zu speichern. Das abschließende `return false;` verhindert, dass durch das Abschicken des Formulars die Seite neu geladen wird. 

### Speichern der neuen Eingabe
Zum Speichern der nichtleeren Eingabe ergänzen wir nun die beiden folgenden Anweisungen:

```js
onsubmit: function () {
  var value = ccm.helper.val( ccm.helper.find( self, 'input' ).val().trim() );
  if ( value === '' ) return;
  dataset.messages.push( { name: ..., text: value } );        // Lokale Aktualisierung
  self.store.set( dataset, function () { self.render(); } );  // Aktualisierung im ccm-
  return false;                                               // Datenspeicher/Datenbank
}
```

Zum Speichern der Eingabe aktualisieren wir zunächst lokal den Datensatz, indem wir mittels `.push()` eine neue Nachricht, gemäß der von uns eingangs definierten Datenstruktur, hinzufügen. Anschließend aktualisieren wir den Datensatz dann im _ccm_-Datenspeicher (und damit in der serverseitigen Datenbank) über dessen set-Methode, an die wir den lokal aktualisierten Datensatz und eine anonyme Funktion als Callback übergeben. Über den Callback lassen wir dann unsere _ccm_-Instanz den Webseitenbereich neu rendern, wodurch dann auch wieder der aktuellste Zustand des Chats dargestellt wird.

### Ermittlung des Benutzernamens
Beim Speichern einer neuen Nachricht muss auch der Benutzername des Autoren der Nachricht angegeben werden. Um an diesen zu gelangen, binden wir über die Standardkonfiguration unserer Komponente eine Instanz der _ccm_-Komponente `user` ein, über die wir den Benutzer beim Abschicken einer neuen Nachricht zur Authentifizierung (falls noch nicht erfolgt) auffordern und den Benutzernamen ermitteln wollen:

```js
config: {
  html:  [ ccm.store, { local: 'templates.json' } ],
  key:   'test',
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
  user:  [ ccm.instance, 'http://kaul.inf.h-brs.de/ccm/components/user.js' ]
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

### Layout
Im Frontend haben wir nun genau die HTML-Struktur erreicht, die wir eingangs überlegt hatten. Um die Gestaltung des Webseitenbereichs abzuschließen, fehlt allerdings noch das CSS für die optische Gestaltung. Hierzu binden wir über die Standardkonfiguration nun auch eine CSS-Datei ein:

```js
config: {
  html:  [ ccm.store, { local: 'templates.json' } ],
  key:   'test',
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
  style: [ ccm.load, 'style.css' ],  // Einbindung einer CSS-Datei
  user:  [ ccm.instance, 'http://kaul.inf.h-brs.de/ccm/components/user.js' ]
},
```

## Teil 4: Echtzeitkommunikation

### ...
...