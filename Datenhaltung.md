Die _ccm_-Laufzeitumgebung bietet Komponentenentwicklern einen Service für die Datenhaltung. Über die Methoden `ccm.store` kann dieser Service genutzt werden. Sie ermöglicht die Nutzung eines _ccm_-Datenspeichers, der Datensätze in einer von drei wählbaren Ebenen verwalten kann.

### Datenebenen
Auf der ersten Ebene werden die Daten in einem lokalen JavaScript-Objekt (JSON) verwaltet. Es handelt sich dadurch um flüchtige Daten, die beim Neuladen der Webseite wieder verloren gehen.

Auf der zweiten Ebene werden die Daten in der clientseitigen Datenbank "IndexedDB" verwaltet. Die Daten stehen dadurch auch nach dem Neuladen der Webseite noch immer zur Verfügung, was besonders für Offlinefunktionalität interessant ist.

Auf der dritten Ebene werden die Daten in einer beliebigen serverseitigen Datenbank verwaltet. Die Daten werden hierzu mittels HTTP-Protokoll an eine einstellbare Serverschnittstelle gesendet, welche die Daten an die Datenbank weiterreicht. Alternativ zu HTTP kann hier auch das Websocket-Protokoll verwendet werden, damit der Server die Clients selbstständig über neue Daten informieren kann. Dies ist vor allem für Echtzeitkommunikation interessant.