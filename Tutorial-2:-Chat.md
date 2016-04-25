In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit HTML-Templates, _ccm_-Datenspeichern, CSS und Echtzeitkommunikation gearbeitet wird.

### Festlegung der Datenstruktur ###
Eine _ccm_-Komponente visualisiert in der Regel eine Datenstruktur, die als erstes festzulegen ist. Der Datensatz zu einem Chat könnte beispielsweise so aussehen:

```js
/** chat.json */
{
  key: "test",
  messages: [
    {
      text: "Hello, World!",
      user: "akless"
    },
    {
      text: "My second message.",
      user: "akless"
    }
  ]
}
```

Die zugrunde liegende Datenstruktur enthält also neben einem eindeutigen Schlüssel (`key`) den Verlauf der bisher im Chat gesendeten Nachrichten in Form eines einfachen Feldes (`messages`), wobei für jede Nachricht in dem Feld jeweils ein Objekt hinterlegt ist, welches den Text (`text`) und den Benutzernamen des Authors (`user`) der Nachricht beinhaltet.

### Festlegung der HTML-Templates ###
...

### Grundgerüst der Komponente ###
Wir starten mit dem im ersten Tutorial entwickelten Grundgerüst für unsere Chat-Komponente:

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

### DOM-Struktur des Webseitenbereichs ###
Für einen einfachen Chat soll im Webseitenbereich unserer Komponente der Verlauf der bisherigen Nachrichten und ein Eingabefeld zum Absenden einer Nachricht gerendert werden. Unser Ziel ist also die folgende DOM-Struktur:

```html
<div id="ccm-chat-1" class="ccm ccm-chat">
  <div>Hello, World!</div>
  <div>My second message.</div>
  <div>
    <input placeholder="Enter new message here...">
    <button>Send</button>
  </div>
</div>
```

