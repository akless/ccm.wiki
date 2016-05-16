### Was konkret ist diese Laufzeitumgebung?
Die _ccm_-Laufzeitumgebung ist eine kleine JavaScript-Datei (_ccm.js_, ~20KB), die wie jede andere JavaScript-Datei _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebige Webseiten eingebunden werden kann.

### Einbindung in die Webseite
Über einen `script`-Tag kann die Laufzeitumgebung in eine Webseite eingebunden werden:

```html
<!DOCTYPE html>
<meta charset="utf-8">
<script src="ccm.js"></script>  <!-- Einbindung der Laufzeitumgebung -->
```

Sollte sich die Laufzeitumgebung `ccm.js` nicht im selben Ordner wie die html-Datei der Webseite befinden, ist eine entsprechende Pfadangabe zu ergänzen. Die Laufzeitumgebung muss nicht zwingend auf dem selben Server liegen, es kann also hier eine beliebige URL angegeben werden, unter der jemand die `ccm.js` zur Verfügung gestellt hat.

Beim Laden der Webseite wird die JavaScript-Datei automatisch geladen und deren Inhalt ausgeführt.


Die Laufzeitumgebung stellt dann die Services zur Verfügung, über die dann _ccm_-Komponenten in die Webseite eingebettet werden können.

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