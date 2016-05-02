## Teil 3: Gestaltung des Webseitenbereichs ##

### Einbindung der HTML-Templates ###
Um den Webseitenbereich gestalten zu können, benötigen wir die vorbereiteten HTML-Templates. In der Standardkonfiguration  binden wir hierzu einen weiteren Datenspeicher ein, den wir mit den in der `templates.json` enthaltenen Datensätzen, also den HTML-Templates, initialisieren:

```js
/** chat.js */
ccm.component( {
  name: 'chat',
  config: {
    store: [ ccm.store, { url: 'ws://ccm.inf.h-brs.de:8080/sandbox.js', store: 'chat' } ],
    key:   'test'
    html:  [ ccm.store, { local: 'templates.json' ]  // Einbindung der HTML-Templates
  },
  Instance: function () {...}
} );
```

Durch die Eigenschaft `local` erhalten wir einen _ccm_-Datenspeicher der Ebene 1, der initial die in der JSON-Datei angegebenen Datensätzen enthält. Sollte die `templates.json` nicht im selben Ordner liegen, ist der Pfad entsprechend zu ergänzen. Eine _ccm_-Instanz unserer Komponente erhält nun bei ihrer Erzeugung automatisch eine Instanzvariable `html`, über die wir auf den Datenspeicher zugreifen können, der die von uns benötigten HTML-Templates enthält.

### Grundstruktur des Webseitenbereichs ###
Innerhalb der Funktion `proceed` können wir nun als erstes die Grundstruktur für unseren Webseitenbereich rendern, indem wir unser main-Template einsetzen:

```js
proceed( dataset ) {
  element.html( ccm.helper.html( self.html.get( 'main' ) ) );
}
```

Durch den Aufruf von `self.html.get( 'main' )` erhalten wir den Datensatz, der unser main-Template enthält. Um aus der in einem Template enthaltenen JSON wieder HTML zu machen, wird sie der Hilfsfunktion `ccm.helper.html` übergeben. Der Rückgabewert ist dann ein jQuery-Element, dessen repräsentierte DOM-Struktur anschließend durch die Übergabe an `element.html(...)` als neuer Inhalt für unseren Webseitenbreich festgelegt wird.

## Teil 4: Echtzeitkommunikation ##

### ... ###
...
