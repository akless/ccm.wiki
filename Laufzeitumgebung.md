**... an dieser Seite wird noch gearbeitet ...**

Die _ccm_-Laufzeitumgebung stellt die Services zur Verfügung, über die _ccm_-Komponenten innerhalb der Webseite verwendet werden, sowie weitere von _ccm_-Komponenten nutzbare Services.

Die Laufzeitumgebung ist eine kleine JavaScript-Datei (_ccm.js_, ~20KB), die, wie jede andere JavaScript-Datei auch, _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebigen Webseiten eingebunden werden kann.

Durch die Einbinden in eine Webseite wird der in der JavaScript-Datei `ccm.js` enthaltene JavaScript-Code ausgeführt, durch den im globalen window-Objekt unter der Eigenschaft `ccm` das _ccm_-Objekt hinterlegt wird, über das auf die Services der Laufzeitumgebung zugegriffen werden kann.

### Einbindung in die Webseite
Über einen `script`-Tag kann die Laufzeitumgebung in eine Webseite eingebunden werden:

```html
<script src="ccm.js"></script>  <!-- Einbindung der Laufzeitumgebung -->
```

Sollte sich die Laufzeitumgebung `ccm.js` nicht im selben Ordner wie die html-Datei der Webseite befinden, ist eine entsprechende Pfadangabe zu ergänzen. Die Laufzeitumgebung muss nicht zwingend auf dem selben Server liegen, es kann also hier eine beliebige öffentliche URL angegeben werden, unter der jemand die `ccm.js` zur Verfügung gestellt hat. Über eine solche URL steht es auch jedem frei die `ccm.js` herunterzuladen und auf einem eigenen Server des Vertrauens selbst unter einer anderen öffentlichen URL bereitzustellen und diese darüber einzubinden, um nicht von fremden Servern und deren Verfügbarkeit abhängig zu sein.

Die Laufzeitumgebung kann aber auch jederzeit nachträglich über die Folgenden JavaScript-Befehle in eine Webseite eingebunden werden:

```js
ccm = document.createElement( 'script' );
ccm.setAttribute( 'src', 'ccm.js' );      // Pfadangabe wieder entsprechend zu ergänzen
document.head.appendChild( ccm );
```

In der Regel bieten die Webbrowser in ihren Entwicklerwerkzeugen eine Befehlszeile an, über die diese Anweisungen nach dem Laden der Webseite nachträglich abgeschickt werden können.

Inhalte:
* Nachladen von jQuery
* Globales Objekt `ccm`(Namensraum)
* Öffentliche Eigenschaften
  * ccm.callback
  * ccm.loading_icon
  * ccm.version
  * ccm.load
  * ccm.component
  * ccm.instance
  * ccm.render
  * ccm.store
  * ccm.dataset
  * ccm.context
  * ccm.helper