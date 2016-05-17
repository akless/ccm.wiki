Die _ccm_-Laufzeitumgebung bietet Komponentenentwicklern einen Service für die Datenhaltung. Über die Methoden `ccm.store` kann dieser Service genutzt werden. Sie ermöglicht die Nutzung eines _ccm_-Datenspeichers, der Datensätze in einer von drei wählbaren Ebenen verwalten kann.

### Datenebenen
Auf der ersten Ebene werden die Daten in einem lokalen JavaScript-Objekt (JSON) verwaltet. Es handelt sich dadurch um flüchtige Daten, die beim Neuladen der Webseite wieder verloren gehen.

Auf der zweiten Ebene werden die Daten in der clientseitigen Datenbank "IndexedDB" verwaltet. 