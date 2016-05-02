## Teil 2: Grundgerüst und Datenspeicher ##
In diesem Teil beginnen wir nun mit der Entwicklung der eigentlichen Chat-Komponente `chat.js`.

### Grundgerüst der Komponente ###
Wir starten mit dem aus dem ersten Tutorial bereits bekannten Grundgerüst:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  Instance: function () {
    this.render = function ( callback ) {
      var element = ccm.helper.element( this );
      if ( callback ) callback();
    }
  }
} );
```

Als Namen für die Komponente haben wir `'chat'` gewählt. Wer vor hat seine Chat-Komponente später auch zu veröffentlichen, sollte hier einen anderen Namen nach den im ersten Tutorial genannten Kriterien vergeben. In diesem Fall ist auch der Dateiname entsprechend zu ändern, damit er wieder mit dem Komponentennamen übereinstimmt.

### Einbindung eines Datenspeichers ###
Um den Webseitenbereich gestalten zu können, benötigt die render-Methode zunächst den zu visualisierenden Datensatz, dessen Datenstruktur wir uns im ersten Schritt bereits überlegt haben. Um an den Datensatz zu gelagen verwenden wir einen _ccm_-Datenspeicher, über den wir Datensätze bequem verwalten können. Ein solcher Datenspeicher stellt eine lose gekoppelte Ressource dar, zu der unsere Chat-Komponente eine Abhängigkeit hat. Abhängigkeiten sind in _ccm_ grundsätzlich austauschbar und werden innerhalb einer Instanzkonfiguration in Form von Aktionsdaten angegeben. Im Komponenten-Objekt kann von uns unter der Eigenschaft `config` für die erzeugbaren _ccm_-Instanzen eine Standardkonfiguration hinterlegt werden. In dem darin enthaltenen Objekt geben wir nun die Abhängigkeit zum benötigten Datenspeicher wie folgt an:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  config: {                    // Standardkonfiguration für ccm-Instanzen
    store: [ ccm.store ]       // Abhängigkeit zum ccm-Datenspeicher
  },
  Instance: function () {...}
} );
```

Alle Abhängigkeiten werden zur Laufzeit beim Erzeugen einer _ccm_-Instanz automatisch aufgelöst. Danach werden sämtliche in der Instanzkonfiguration gesetzten Eigenschaften in die _ccm_-Instanz integriert und werden ihr so als öffentliche Instanzvariablen zur Verfügung gestellt. In unserem Fall erhält eine aus der Chat-Komponente erzeugte _ccm_-Instanz demnach automatisch die Instanzvariable `store`, über die wir dann auf den Datenspeicher zugreifen können.

### Konfiguration des Datenspeichers ###
Bei der Einbindung des Datenspeichers ist von uns noch die Datenebene festzulegen, auf der die Daten dann verwaltet werden. Im Falle unseres Chats sollen die Daten in einer serverseitigen Datenbank liegen, wobei wir über neue Nachrichten vom Server automatisch informiert werden wollen, ohne Nachfragen zu müssen. Deshalb entscheiden wir uns für einen _ccm_-Datenspeicher der Ebene 3 mit Websocket-Protokoll. Hierzu geben wir in den Aktionsdaten der Abhängigkeit ein Objekt an, welches die nötigen Einstellungen für einen solchen Datenspeicher enthält:

```js
config: {
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ]
},
```

Unter der Eigenschaft `url` haben wir die URL zur Serverschnittstelle angegeben, welche die von _ccm_ gesendeten Daten entgegennimmt und dann an die serverseitige Datenbank weiterleitet. Dadurch, dass wir die URL nicht mit "http" sondern mit "ws" beginnen, signalisieren wir, dass statt HTTP das WebSocket-Protokoll zu verwenden ist. Unter der Eigenschaft `store` geben wir dann noch den Namen des Datenspeichers an, den wir innerhalb der Datenbank nutzen wollen. Im Falle von einer klassischen relationalen Datenbank wäre das beispielsweise der Tabellenname. Die hier angegebene Serverschnittstelle `ws://ccm.inf.h-brs.de:8080/sandbox.js`, sowie der Server auf dem diese liegt und die dort installierte Datenbank sind eigens für _ccm_-Tutorials bereitgestellt. Außerhalb dieses Rahmens ist entweder eine andere Datenebene, ein eigener Server oder ein Cloud-Service für _ccm_-Datenhaltung zu verwenden.

### Ermittlung des Datensatzes ###
In der render-Methode können wir nun über die Instanzvariable `this.store` auf den eingebundenen _ccm_-Datenspeicher zugreifen und über dessen get-Methode den zu visualisierenden Datensatz ermitteln:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  this.store.get(...);                       // Aufruf der get-Methode des Datenspeichers
  if ( callback ) callback();
}
```

Der get-Methode müssen wir den Schlüssel des Datensatzes übergeben, den wir haben wollen. Da jeder im Datenspeicher enthaltene Datensatz einen eigenen Chat (bzw. dessen Zustand) darstellt, legen wir mit der Wahl des Schlüssels also auch fest, welcher Chat gerendert wird. Da es sich hier um ein öffentliches Tutorial handelt, kann es gut sein, dass bereits Datensätze vorhanden sind. Damit unsere Komponente nicht immer nur den selben Chat rendern kann, übergeben wir an die get-Methode statt einem festen Wert lieber die Instanzvariable `this.key`:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  this.store.get( this.key );                // Angabe des Datensatz-Schlüssels
  if ( callback ) callback();
}
```

Dadurch kann der Schlüssel beim Einbetten der Komponente über die Instanzkonfiguration festgelegt werden und ist somit austauschbar. Zusätzlich können wir in der Standardkonfiguration noch einen Standardwert für `this.key` angeben:

```js
config: {
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
  key: 'test'  // Standardwert für den Schlüssel des zu visualisierenden Datensatzes
},
```

Da wir den Datensatz aus einer serverseitigen Datenbank abfragen, handelt es sich bei dem Aufruf der get-Methode um eine asynchrone Operation. Aus diesem Grund erhalten wir den angeforderten Datensatz nicht als Rückgabewert der Methodenaufrufs. Stattdessen müssen wir der get-Methode einen Callback übergeben, der nach Abschluss der Operation aufgerufen und den ermittelten Datensatz übergeben bekommt:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  this.store.get( this.key, function ( dataset ) {  // Angabe einer anonymen Funktion,
    ...                                             // die den angeforderten Datensatz
    if ( callback ) callback();                     // als Parameter übergeben bekommt.
  } );
}
```

### Wechsel von `this` nach `self` ###
Allerdings ist nun zu beachten, das innerhalb des Callbacks das Schlüsselwort `this` jetzt nicht mehr auf die _ccm_-Instanz, sondern auf das globale Objekt `window` verweist. Um diese dennoch verfügbar zu haben ist es in JavaScript üblich eine private Instanzvariable _self_ zu deklarieren, die mit `this` initialisiert wird. Über diese Variable können wir dann auch innerhalb von inneren Funktionen weiterhin auf die _ccm_-Instanz und deren Eigenschaften zugreifen. Damit uns beim Umgang mit `this` und `self` kein Fehler unterläuft, verwenden wir nun einheitlich überall `self`:

```js
Instance: function () {
  var self = this;  // Hilfsvariable für einheitlichen Zugriff auf die ccm-Instanz
  self.render = function ( callback ) {
    var element = ccm.helper.element( self );
    self.store.get( self.key, function ( dataset ) {
      ...
      if ( callback ) callback();
    } );
  }
}
```

### Anlegen eines neuen Chats ###
Im Falle das der Datensatz noch nicht existiert, müssen wir einen neuen Datensatz mit einem leeren Feld für die bisher im Chat gesendeten Nachrichten anlegen, um einen neuen leeren Chat zu erhalten. Zum Anlegen eines neuen Datensatzes verwenden wir die set-Methode des Datenspeichers. Da wir hier nur unter der Bedingung, dass der Datensatz nicht existiert, eine asynchrone Operation (das Anlegen des Datensatzes) ausführen, kommt dabei auch das "Asynchron Selection"-Pattern zum Einsatz:

```js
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
```

Innerhalb der Funktion `proceed` haben wir in der lokalen Variable `dataset` nun in jedem Fall einen gültigen Datensatz entsprechend der von uns anfangs überlegten Datenstruktur für einen Chats. Mit diesen Informationen können wir nun beginnen den Webseitenbereich unserer Komponente zu gestalten.

## Teil 3: Gestaltung des Webseitenbereichs ##

### Rendern der Nachrichten ###
Nun haben wir in jedem Fall einen Datensatz den wir auswerten und unseren Webseitenbereich entsprechend gestalten können. Als erstes rendern wir hierzu alle bisher im Chat gesendeten Nachrichten, indem wir im Datensatz über das Feld `messages` iterieren und ...

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
