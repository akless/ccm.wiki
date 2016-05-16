**... an dieser Seite wird noch gearbeitet ...**

Die _ccm_-Laufzeitumgebung stellt die Services zur Verwendung von _ccm_-Komponenten innerhalb einer Webseite zur Verfügung, sowie weitere für _ccm_-Komponenten nützliche Services.

Bei der Laufzeitumgebung handelt es sich um eine kleine JavaScript-Datei (_ccm.js_, ~20KB), die, wie jede andere JavaScript-Datei auch, _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebigen Webseiten eingebunden werden kann.

Durch die Einbindung in eine Webseite wird der in der JavaScript-Datei `ccm.js` enthaltene Code ausgeführt, durch den im globalen window-Objekt unter der Eigenschaft `ccm` das _ccm_-Objekt hinterlegt wird, über das auf die Services der Laufzeitumgebung zugegriffen werden kann.

### Einbindung in die Webseite
Über einen `script`-Tag kann die Laufzeitumgebung in eine Webseite eingebunden werden:

```html
<script src="ccm.js"></script>  <!-- Einbindung der Laufzeitumgebung -->
```

Sollte sich die Laufzeitumgebung `ccm.js` nicht im selben Ordner wie die html-Datei der Webseite befinden, ist eine entsprechende Pfadangabe zu ergänzen. Die Laufzeitumgebung muss nicht zwingend auf dem selben Server liegen, es kann also hier eine beliebige öffentliche URL angegeben werden, unter der jemand die `ccm.js` zur Verfügung gestellt hat. Über eine solche URL steht es auch jedem frei die `ccm.js` herunterzuladen und auf einem eigenen Server des Vertrauens selbst unter einer anderen öffentlichen URL bereitzustellen und diese darüber einzubinden, um nicht von fremden Servern und deren Verfügbarkeit abhängig zu sein.

Die Laufzeitumgebung kann aber jederzeit auch nachträglich über die folgenden JavaScript-Befehle in eine Webseite eingebunden werden:

```js
ccm = document.createElement( 'script' );
ccm.setAttribute( 'src', 'ccm.js' );      // Pfadangabe ggf. entsprechend ergänzen
document.head.appendChild( ccm );
```

In der Regel bieten die Webbrowser in ihren Entwicklerwerkzeugen eine Befehlszeile an, über die diese Anweisungen nach dem Laden der Webseite nachträglich abgeschickt werden können.

Hier eine Liste öffentlicher URL's, über welche die _ccm.js_ einbindbar ist (_Stand: 16.05.2016_):
* http://mkaul.github.io/ccm-components/ccm.js
* http://kaul.inf.h-brs.de/ccm/ccm.js
* https://kaul.inf.h-brs.de/ccm/ccm.js

### Automatisches Nachladen von jQuery
Da die Laufzeitumgebung als einzige Abhängigkeit die freie JavaScript-Bibliothek [jQuery](https://jquery.com/) benötigt, wird diese bei der Einbindung der Laufzeitumgebung in eine Webseite automatisch nachgeladen, falls jQuery zu diesem Zeitpunkt noch nicht bereits in die Webseite eingebunden ist.

### Bereitgestellte Services
Nach der Einbindung der Laufzeitumgebung stehen über die öffentlichen Eigenschaften des in der globalen Variable `ccm` hinterlegten _ccm_-Objekts folgende Services zur Verfügung:

Service | Kurzbeschreibung
--- | ---
ccm.render | Einbettung einer _ccm_-Komponente
ccm.instance | Erstellung einer _ccm_-Instanz
ccm.component | Einbindung einer _ccm_-Komponente
ccm.load | Laden von Ressourcen
ccm.store | Erstellung eines _ccm_-Datenspeichers
ccm.dataset | Direktes ermitteln eines _ccm_-Datensatzes

#### Einbetten von Komponenten mit `ccm.render`
Über die Methode `ccm.render` kann eine _ccm_-Komponente in einen Webseitenbereich eingebettet werden.
...

#### Erstellung einer _ccm_-Instanz mit `ccm.instance`
...

#### Einbindung einer _ccm_-Komponente mit `ccm.component`
...

#### Laden von Ressourcen mit `ccm.load`
...

#### Erstellung eines _ccm_-Datenspeichers mit `ccm.store`
...

#### Direktes ermitteln eines _ccm_-Datensatzes mit `ccm.dataset`
...

### Versionsnummer
Mit `ccm.version` kann die aktuelle Versionsnummer der eingebundenen _ccm_-Laufzeitumgebung abgefragt werden. Die Versionsnummer ist nach [Semantic Versionen 2.0.0](http://semver.org) aufgebaut.

### Traversierung im _ccm_-Kontext
...

### Hilfsfunktionen
Der Namensraum `ccm.helper` enthält viele nützliche Hilfsfunktionen für Komponentenentwickler.