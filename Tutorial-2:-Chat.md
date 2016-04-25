In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit HTML-Templates, _ccm_-Datenspeichern, CSS und Echtzeitkommunikation gearbeitet wird.

### Planung ###
Eine ccm-Komponente visualisiert in der Regel eine Datenstruktur, deren Entwicklung bei der Umsetzung einer Komponente der erste Schritt ist. Da wir eine Chat-Komponente bauen wollen, repräsentiert die Datenstruktur den aktuellen Zustand eines Chats. Für einen einfachen Chat genügen uns neben einem eindeutigen Schlüssel die bisher im Chat gesendeten Nachrichten in Form eines einfachen Feldes, wobei wir für jede Nachricht deren Text und den Benutzernamen des Authors hinterlegen. Der Datensatz zu einem Chat könnte also beispielsweise so aussehen:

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

