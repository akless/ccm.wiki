In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit HTML-Templates, _ccm_-Datenspeichern, CSS und mit Echtzeitkommunikation gearbeitet wird.

## Teil 1: Daten- und HTML-Struktur ##

### Festlegung der Datenstruktur ###
Eine _ccm_-Komponente visualisiert in der Regel eine Datenstruktur, die als erstes zu überlegen ist. Gemeint ist hier die Datenstruktur eines Datensatzes, der den aktuellen Zustand eines konkreten Chats beschreibt. Der Datensatz zu einem Chat könnte beispielsweise so aussehen:

```js
/** dataset.json */
{
  "key": "myfirstchat",
  "messages": [
    {
      "text": "Hello, World!",
      "user": "akless"
    },
    {
      "text": "My second message.",
      "user": "akless"
    }
  ]
}
```

Die von uns angestrebte Datenstruktur für einen Chat enthält also neben einem eindeutigen Schlüssel (`key`) den Verlauf der bisher im Chat gesendeten Nachrichten in Form eines einfachen Feldes (`messages`), wobei für jede Nachricht in dem Feld jeweils ein Objekt hinterlegt ist, welches den Text (`text`) und den Benutzernamen des Authors (`user`) der Nachricht beinhaltet.

### Festlegung der HTML-Struktur ###
Als nächstes überlegen wir uns die HTML-Struktur für den Webseitenbereich der Komponente. Für den eben gezeigten Datensatz könnte diese zum Beispiel so aussehen:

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
    <div class="new_message">
      <div class="user">akless</div>
      <div class="text">
        <form>
          <input type="text" placeholder="Enter new message here...">
          <input type="submit">Send</button>
        </form>
      </div>
    </div>
  </div>
</div>
```

In dem Webseitenbereich der Komponente soll also ein `<div class="messages">` angelegt werden, der für jede Nachricht einen weiteren `<div class="message">` enthält. Jeder innere Bereich verfügt dann jeweils über zwei Unterbereiche: `<div class="user">` für den Benutzernamen des Authors und `<div class="text">` für den Text der Nachricht. Der unterste `<div class="new_message">` dient zum Abschicken einer neuen Nachricht und enthält hierzu deshalb statt dem Text einer Nachricht ein entsprechendes Eingabeformular. Der Vorteil eines Formulars ist hier, dass dadurch eine neue Nachricht auch mit ENTER abgeschickt werden kann.

### Erstellung der HTML-Templates ###
Damit diese von unserer Komponente zu erzeugende HTML-Struktur anpassbar, austauschbar, wiederverwendbar und frei von Redundanz ist, empfielt es sich mit HTML-Templates zu arbeiten. _ccm_ bietet hierzu die Möglichkeit HTML in Form von JSON anzugeben. Dadurch lassen sich Templates in einem _ccm_-Datenspeicher als Datensätze ablegen, was zusätzliche Vorteile gegenüber klassischen statischen HTML-Templates bringt. Im Folgenden werden daher drei Templates in einer JSON-Datei wie folgt definiert:

```js
/** templates.json */
{
  "main": {
    "tag": "div",
    "class": "messages"
  },

  "message": {
    "tag": "div",
    "class": "message",
    "inner": [
      {
        "tag": "div",
        "class": "user",
        "inner": "%user%"
      },
      {
        "tag": "div",
        "class": "text",
        "inner": "%text%"
      }
    ]
  },

  "input": {
    "tag": "div",
    "class": "new_message",
    "inner": [
      {
        "tag": "div",
        "class": "user",
        "inner": "%user%"
      },
      {
        "tag": "div",
        "class": "text",
        "inner": {
          "tag": "form",
          "onsubmit": "%onsubmit%",
          "inner": [
            {
              "tag": "input",
              "placeholder": "Enter new message here...",
              "oninput": "%oninput%"
            },
            {
              "tag": "input",
              "type": "submit",
              "value": "Send"
            }
          ]
        }
      }
    ]
  }
}
```

Das erste HTML-Template `main` enthält die Grundstruktur für den Webseitenbereich unserer Komponente, das zweite Template `message` die HTML-Struktur für eine einzelne Nachricht und das Template `input` die Struktur für den Bereich mit dem Eingabeformular. An den Stellen an denen später die datensatz-spezifischen Daten wie Benutzername und Text einer Nachricht stehen müssen, sind Platzhalter (`%user%` und `%text%`) angegeben, die dann zur Laufzeit durch konkrete Werte dynamisch ersetzt werden können. Das Gleiche funktioniert auch für Events, weshalb hier für das onSubmit-Event des Formulars und das onInput-Event des Eingabefeldes ebenfalls Platzhalter (`%onsubmit%` und `%oninput%`) angegeben sind.

## Teil 2: Grundgerüst und Datenspeicher ##

### Grundgerüst der Komponente ###
Kommen wir nun zur eigentlichen Chat-Komponente und starten mit dem Grundgerüst:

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
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/index.js', store: 'chat' } ]
},
```

Unter der Eigenschaft `url` haben wir die URL zur Serverschnittstelle angegeben, welche die von _ccm_ gesendeten Daten entgegennimmt und dann an die serverseitige Datenbank weiterleitet. Dadurch, dass wir die URL nicht mit "http" sondern mit "ws" beginnen, signalisieren wir, dass statt HTTP das WebSocket-Protokoll zu verwenden ist. Unter der Eigenschaft `store` geben wir dann noch den Namen des Datenspeichers an, den wir innerhalb der Datenbank nutzen wollen. Im Falle von einer klassischen relationalen Datenbank wäre das beispielsweise der Tabellenname. Die hier angegebene Serverschnittstelle `ws://ccm.inf.h-brs.de:8080/index.js`, sowie der Server auf dem diese liegt und die dort installierte Datenbank sind eigens für _ccm_-Tutorials bereitgestellt. Außerhalb dieses Rahmens ist entweder eine andere Datenebene, ein eigener Server oder ein Cloud-Service für _ccm_-Datenhaltung zu verwenden.

### Ermittlung des Datensatzes ###
In der render-Methode können wir nun über die Instanzvariable `this.store` auf den eingebundenen _ccm_-Datenspeicher zugreifen und über dessen get-Methode den zu visualisierenden Datensatz ermitteln:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  this.store.get(...);                       // Aufruf der get-Methode des Datenspeichers
  if ( callback ) callback();
}
```

Der get-Methode müssen wir den Schlüssel des Datensatzes übergeben, den wir haben wollen. Da jeder im Datenspeicher enthaltene Datensatz einen eigenen Chat (bzw. dessen Zustand) darstellt, legen wir mit der Wahl des Schlüssels also auch fest, welcher Chat gerendert wird. Damit von unserer Komponente nicht immer nur der selbe Chat gerendert werden kann, übergeben wir an die get-Methode statt einem festen Wert lieber die Instanzvariable `this.key`:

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
  store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/index.js', store: 'chat' } ],
  key: 'test'  // Standardwert für den Schlüssel des zu visualisierenden Datensatzes
},
```

Da wir den Datensatz aus einer serverseitigen Datenbank abfragen, handelt es sich bei dem Aufruf der get-Methode um eine asynchrone Operation. Aus diesem Grund müssen wir der get-Methode noch einen Callback übergeben, der nach Abschluss der Operation aufgerufen und den ermittelten Datensatz übergeben bekommt:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  this.store.get( this.key, function ( dataset ) {  // Callback mit ermittelten Datensatz
    ...
    if ( callback ) callback();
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
Im Falle das der Datensatz noch nicht existiert, müssen wir einen neuen Datensatz mit einem leeren Feld für die bisher im Chat gesendeten Nachrichten anlegen, um einen neuen leeren Chat zu erhalten. Zum Anlegen eines neuen Datensatzes verwenden wir die set-Methode des Datenspeichers. Da wir nur unter der Bedingung, dass der Datensatz nicht existiert, eine asynchrone Operation (das Anlegen des Datensatzes) ausführen, kommt dabei auch das "Asynchron Selection"-Pattern zum Einsatz:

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

## Teil 3: Gestaltung des Webseitenbereichs ##

### Rendern der Nachrichten ###
Nun haben wir in jedem Fall einen Datensatz den wir auswerten und unseren Webseitenbereich entsprechend gestalten können. Als erstes rendern wir hierzu alle bisher im Chat gesendeten Nachrichten, indem wir im Datensatz über das Feld `messages` iterieren und ...

## Teil 4: Echtzeitkommunikation ##

### ... ###
...