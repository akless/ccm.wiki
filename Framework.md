Das _ccm_-Framework stellt die Services zur Einbettung von _ccm_-Komponenten innerhalb einer Webseite zur Verfügung, sowie weitere für _ccm_-Komponentenentwickler nützliche Services.

Bei dem Framework handelt es sich um eine kleine JavaScript-Datei (`ccm.js`, ~20KB), die, wie jede andere JavaScript-Datei auch, _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebigen Webseiten einbindbar ist.

Durch die Einbindung in eine Webseite wird der in der JavaScript-Datei `ccm.js` enthaltene Code ausgeführt, durch den im globalen window-Objekt unter der Eigenschaft `ccm` das _ccm_-Objekt hinterlegt wird, über das auf die Services des Frameworks zugegriffen werden kann.

### Einbindung in die Webseite
Über einen `script`-Tag kann das Framework in eine Webseite eingebunden werden:

```html
<script src="ccm.js"></script>  <!-- Einbindung des Frameworks -->
```

Sollte sich das Framework `ccm.js` nicht im selben Ordner wie die html-Datei der Webseite befinden, ist eine entsprechende Pfadangabe zu ergänzen. Das Framework muss nicht zwingend auf dem selben Server liegen, es kann also hier eine beliebige öffentliche URL angegeben werden, unter der jemand die `ccm.js` zur Verfügung gestellt hat. Über eine solche URL steht es auch jedem frei die `ccm.js` herunterzuladen und auf einem eigenen Server des Vertrauens selbst unter einer anderen öffentlichen URL bereitzustellen und diese darüber einzubinden, um nicht von fremden Servern und deren Verfügbarkeit abhängig zu sein.

Das Framework kann aber jederzeit auch nachträglich über die folgenden JavaScript-Befehle in eine Webseite eingebunden werden:

```js
ccm = document.createElement( 'script' );
ccm.setAttribute( 'src', 'ccm.js' );      // Pfadangabe ggf. entsprechend ergänzen
document.head.appendChild( ccm );
```

In der Regel bieten die Webbrowser in ihren Entwicklerwerkzeugen eine Befehlszeile an, über die diese Anweisungen nach dem Laden der Webseite nachträglich abgeschickt werden können.

### Bekannte öffentliche URL's

Hier eine Liste von URL's, über welche das _ccm_-Framework einbindbar ist (_Stand: 29.05.2017_):
* https://akless.github.io/ccm-developer/resources/ccm/ccm.min.js (_latest version_)
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-8.0.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-7.4.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-7.3.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-7.2.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.14.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.13.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.12.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.11.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.10.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.9.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.8.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.7.0.min.js
* https://akless.github.io/ccm-developer/resources/ccm/versions/ccm-6.6.0.min.js

### Automatisches Nachladen von jQuery
Da das Framework als einzige Abhängigkeit die freie JavaScript-Bibliothek [jQuery](https://jquery.com/) benötigt, wird diese bei der Einbindung des Frameworks in eine Webseite automatisch nachgeladen, falls jQuery zu diesem Zeitpunkt noch nicht eingebunden ist.

### Bereitgestellte Services
Nach der Einbindung des Frameworks stehen über die öffentlichen Eigenschaften des in der globalen Variable `ccm` hinterlegten _ccm_-Objekts folgende Services zur Verfügung:

Service | Kurzbeschreibung
--- | ---
ccm.render | Einbettung einer _ccm_-Komponente
ccm.instance | Erstellung einer _ccm_-Instanz
ccm.component | Einbindung einer _ccm_-Komponente
ccm.load | Laden von Ressourcen
ccm.store | Nutzung eines [_ccm_-Datenspeichers](Datenhaltung)
ccm.dataset | Direktes ermitteln eines _ccm_-Datensatzes

Genauere Informationen und Beispiele zur Verwendung der Services sind der [API](http://akless.github.io/ccm-developer/api/ccm/) zu entnehmen.

### Versionsnummer
Mit `ccm.version` kann die aktuelle Versionsnummer des eingebundenen _ccm_-Framework abgefragt werden. Die Versionsnummer ist nach [Semantic Versionen 2.0.0](http://semver.org) aufgebaut.

### Hilfsfunktionen
Der Namensraum `ccm.helper` enthält viele nützliche Hilfsfunktionen für Komponentenentwickler. Welche Hilfsfunktionen es wofür gibt und wie diese verwendet werden können, steht in der [API](http://akless.github.io/ccm-developer/api/ccm/).