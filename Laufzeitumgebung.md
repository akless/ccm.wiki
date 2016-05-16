### Was konkret ist diese Laufzeitumgebung?

Die _ccm_-Laufzeitumgebung ist eine kleine JavaScript-Datei (_ccm.js_, ~20KB), die wie jede andere JavaScript-Datei _cross-domain_ und _on-demand_ über einen `script`-Tag in beliebige Webseiten eingebunden werden kann.

### Wie genau binde ich die Laufzeitumgebung in eine Webseite ein?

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