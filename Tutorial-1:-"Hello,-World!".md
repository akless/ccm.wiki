Dieses erste grundlegende Tutorial zeigt die Entwicklung einer ersten einfachen _ccm_-Komponente, die beim Einbetten in eine Webseite den Inhalt "Hello, World!" darstellt.

[Hier](https://youtu.be/VxATyTZzfBc) gibt es das Tutorial auch als Screencast.

### Inhalt der JavaScript-Datei
Die JavaScript-Datei einer Komponente besteht im Grunde nur aus einer einzigen Anweisung:

```js
/** blank.js */
ccm.component( {...} );
```

Bei dieser Anweisung handelt es sich um einen Methodenaufruf, durch den die von der [_ccm_-Laufzeitumgebung](Runtime-Environment) bereitgestellte Methode `ccm.component` aufgerufen wird. Über diese Methode kann eine neue Komponente definiert werden. Die auf diese Weise definierte Komponente wird dann in der [Laufzeitumgebung](Runtime-Environment) registriert und kann von nun an innerhalb der Webseite verwendet werden. Die Komponente existiert innerhalb von _ccm_ in Form eines Objekts, das an die Methode als Parameter übergeben wird. Im Folgenden schauen wir uns nun genauer an, wie so ein Komponenten-Objekt aufgebaut ist und welche grundlegenden Möglichkeiten wir als Komponentenentwickler bei dessen Gestaltung haben.

### Festlegung eines eindeutigen Namens
Die erste Aufgabe eines Komponentenentwicklers ist es, für die eigene Komponente einen eindeutigen Namen festzulegen. Der gewählte Name wird im Komponenten-Objekt unter der Eigenschaft `name` angegeben:

```js
/** blank.js */
ccm.component( {
  name: 'blank'
} );
```

Der Name einer Komponente besteht nur aus Kleinbuchstaben, wobei der Unterstrich als Wortbegrenzungszeichen erlaubt ist. Eine nicht zu unterschätzende Herausforderung ist es hier einen möglichst kurzen einprägsamen Namen zu wählen, der noch nicht bereits für eine andere Komponente vergeben wurde. Damit die JavaScript-Datei von der [Laufzeitumgebung](Runtime-Environment) als _ccm_-Komponente erkannt wird, muss der Dateiname `ccm.[name].js` lauten, wobei `[name]` durch den für die Komponente vergebenen Namen zu ersetzen ist.

### Bauplan für _ccm_-Instanzen
Damit eine Komponente innerhalb einer Webseite auch mehrfach konfliktfrei eingebettet werden kann, besitzt jede Komponente eine Klasse, aus der voneinander unabhängige Instanzen erzeugt werden können. Bei der Einbettung in eine Webseite wird aus der Komponente dann automatisch eine solche _ccm_-Instanz erzeugt, die dann den ihr zugewiesenen Webseitenbereich unabhängig von anderen _ccm_-Instanzen der selben Komponente gestaltet. Diese Klasse, die uns nun im Folgenden  sozusagen als Bauplan für _ccm_-Instanzen dient, wird im Komponenten-Objekt unter der Eigenschaft `Instance` in Form einer Funktion angegeben:

```js
/** blank.js */
ccm.component( {
  name: 'blank',
  Instance: function () {...}
} );
```

### Die render-Methode
Bei einer _ccm_-Instanz dreht sich alles um die Gestaltung des ihr bei der Einbettung zugewiesenen Webseitenbereichs. Hierfür ist die Methode `render` zuständig, die innerhalb der Klasse `Instance` angegeben und automatisch von _ccm_ beim Einbetten aufgerufen wird:

```js
/** blank.js */
ccm.component( {
  name: 'blank',
  Instance: function () {
    this.render = function () {...}
  }
} );
```

Als Parameter erhält die render-Methode einen optionalen Callback, der von uns, falls gesetzt, aufzurufen ist, wenn die Gestaltung des Webseitenbereichs abgeschlossen ist.

```js
this.render = function ( callback ) {
  ...
  if ( callback ) callback();
}
```

Über den Callback haben die Komponentennutzer dann die Möglichkeit festzulegen, was nach abgeschlossener Einbettung passieren bzw. ausgeführt werden soll. Komponentenentwickler haben deshalb darauf zu achten, dass der Callback erst aufgerufen wird, wenn alle Inhalte im Webseitenbereich fertig dargestellt sind.

### Ausgabe von "Hello, World!"
Die erste Anweisung innerhalb der render-Methode ist typischerweise der Aufruf der Hilfsfunktion `ccm.helper.element`:

```js
this.render = function ( callback ) {
  ccm.helper.element( this );
  if ( callback ) callback();
}
```

Die Hilfsfunktion bereitet den Webseitenbereich für die Gestaltung vor, indem sie die bisherigen Inhalte entfernt und diese durch einen neuen inneren Webseitenbereich ersetzt, der dann über per _ccm_-Konvention vordefinierte HTML-Klassen und eine HTML-ID verfügt:

```html
<body>
  <div id="ccm-blank-1" class="ccm ccm-blank"></div>
</body>
```

Als Ergebnis liefert die Hilfsfunktion diesen neu angelegten Webseitenbereich in Form eines jQuery-Elements, über das wir mit der Gestaltung des Webseitenbereichs beginnen können. Beispielsweise kann als Inhalt nun der Text "Hello, World!" gesetzt werden:

```js
this.render = function ( callback ) {
  var element = ccm.helper.element( this );
  element.html( 'Hello, World!' );
  if ( callback ) callback();
}
```

### Ergebnis im Browser
Durch die Erstellung einer kleinen HTML-Datei, die wir anschließend in einem Browser öffnen, können wir uns das Ergebnis nun anschauen:

```html
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">
<script src="ccm.js"></script>
<script>
  ccm.render( 'ccm.blank.js' );
</script>
```
Voraussetzung ist, dass die `index.html`, `ccm.blank.js` und auch die [Laufzeitumgebung](Runtime-Environment) `ccm.js` im selben Ordner liegen. Sonst sind entsprechende Pfadangaben zu ergänzen. Da wir in diesem Beispiel der Komponente bei der Einbettung keinen Webseitenbereich zuweisen, wird per default der Inhalt der gesamten Webseite, also der Inhalt des `body`-Tags, gestaltet.

***

[← Zurück zur Einstiegsseite](Einstieg%3A-Was-ist-ccm%3F) &nbsp;**|**&nbsp; [Weiter zu Tutorial 2 →](Tutorial-2%3A-Chat)