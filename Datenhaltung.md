Die _ccm_-Laufzeitumgebung bietet Komponentenentwicklern einen Service für die Datenhaltung. Über die Methoden `ccm.store` kann dieser Service genutzt werden. Sie ermöglicht die Nutzung eines _ccm_-Datenspeichers, der Datensätze in einer von drei wählbaren Ebenen verwalten kann.

### Wählbare Datenebenen

#### Ebene 1: Lokal
Auf der ersten Ebene werden die Daten in einem lokalen JavaScript-Objekt (JSON) verwaltet. Es handelt sich dadurch um flüchtige Daten, die beim Neuladen der Webseite wieder verloren gehen.

#### Ebene 2: IndexedDB
Auf der zweiten Ebene werden die Daten in der clientseitigen Datenbank "IndexedDB" verwaltet. Die Daten stehen dadurch auch nach dem Neuladen der Webseite noch immer zur Verfügung, was besonders für Offlinefunktionalität interessant ist.

#### Ebene 3: Serverseitige Datenbank
Auf der dritten Ebene werden die Daten in einer beliebigen serverseitigen Datenbank verwaltet. Die Daten werden hierzu mittels HTTP-Protokoll an eine frei wählbare Serverschnittstelle gesendet, welche die Daten an die Datenbank weiterreicht. Alternativ kann auch das Websocket-Protokoll verwendet werden, damit der Server den Client selbstständig über neue Daten informieren kann. Dies ist vor allem für Echtzeitkommunikation interessant. Anders als bei Ebene 2 sind die Daten hier auch nicht an einen bestimmten (Client-)Gerät gebunden und die Arbeit kann auch an einem anderen Gerät fortgesetzt werden.