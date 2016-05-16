### Was konkret ist diese Laufzeitumgebung?
Die _ccm_-Laufzeitumgebung ist eine kleine JavaScript-Datei (_ccm.js_, ~20KB), die wie jede andere JavaScript-Datei _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebige Webseiten eingebunden werden kann.

### Wie kann ich die Laufzeitumgebung einbinden?
Eine Möglichkeit ist es die Webseite beim Laden der Webseite durch die Angabe eines `script`-Tag

```html
<!DOCTYPE html>
<meta charset="utf-8">
<script src="ccm.js"></script>  <!-- Einbindung der Laufzeitumgebung -->
```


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