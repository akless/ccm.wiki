In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit HTML-Templates, _ccm_-Datenspeichern, CSS und Echtzeitkommunikation gearbeitet wird.

### Grundgerüst der Komponente ###
Wir starten mit dem aus dem ersten Tutorial bekannten Grundgerüst für unsere Chat-Komponente:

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
Für einen einfachen Chat soll im Webseitenbereich unserer Komponente der Verlauf der bisher ausgetauschten Nachrichten und ein Eingabefeld zum Absenden einer neuen Nachricht gerendert werden. Unser Ziel ist also die folgende DOM-Struktur:

```html
<div id="ccm-chat-1" class="ccm ccm-chat">
  <div>
    <div>akless</div>
    <div>Hello, World!</div>
  </div>
  <div>
    <div>akless</div>
    <div>My second message.</div>
  </div>
  <div>
    <input placeholder="Enter new message here...">
    <button>Send</button>
  </div>
</div>
```

