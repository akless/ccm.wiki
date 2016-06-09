**... THIS PAGE IS CURRENTLY IN PROGRESS ...**

### Table Of Contents
* [Introduction](#introduction)
* [Choosable Data Levels](#choosable-data-levels)
  * [Data Level 1: Javascript Object](#data-level-1-javascript-object)
  * [Data Level 2: IndexedDB](#data-level-2-indexeddb)
  * [Data Level 3: Serverside Database](#data-level-3-serverside-database)
* [Server Interface](#server-interface)

### Introduction
The [_ccm_ runtime environment](Runtime-Environment) provide a service for component developer for data management. The service could be used with the method `ccm.store`. This method allows the usage of _ccm_ data stores. A _ccm_ datastore can manage data sets in one of three [choosable data levels](#choosable-data-levels).

### Choosable Data Levels

#### Data Level 1: Javascript Object
On the first level the data will be managed in an local JavaScript object. Than all managed data sets are fugitive data which are gone when webpage is reloaded.

#### Data Level 2: IndexedDB
On the second level the data will be managed in the clientside database [IndexedDB](https://en.wikipedia.org/wiki/Indexed_Database_API). Than all managed data sets are still there after page reload. This is specially interesting for offline functionality.

#### Data Level 3: Serverside Database
On the third level the data will be managed in any serverside database of choice. The server must have an [_ccm_ compatible interface](#server-interface). Than all managed data sets are stored persistent on a server and they are not bounded to a specific client.

Auf der dritten Ebene werden die Daten in einer beliebigen serverseitigen Datenbank verwaltet. Die Daten werden hierzu per HTTP-Protokoll an eine frei wählbare Serverschnittstelle gesendet, welche die Daten an die Datenbank weiterreicht. Alternativ kann auch das Websocket-Protokoll verwendet werden, damit der Server die Clients selbstständig über neue Daten informieren kann. Dies ist vor allem für Echtzeitkommunikation interessant.

Anders als bei den ersten beiden Ebenen sind die Daten hier nicht an einen bestimmten Client gebunden, wodurch die Anwender die Arbeit auch von einem anderen Client aus fortsetzen können. Auch bietet diese Ebene unterschiedlichen _ccm_-Komponenten die Möglichkeit indirekt Daten plattform- bzw. webseitenübergreifend miteinander austauschen, indem sie den selben _ccm_-Datenspeicher verwenden.

### Server Interface
...

### Supported Operation
... (table)


***


### Ergebnis der `ccm.store`
Der Methode `ccm.store` kann ein Callback übergeben werden, dem als ersten Parameter der _ccm_-Datenspeicher in Form eines JavaScript-Objekts übergeben wird. Erfordert die Erstellung des Datenspeichers keine asynchrone Operation, wird das Ergebnis auch direkt als Rückgabewert der Methode geliefert. Im Zweifelsfall sollte aber immer mit dem Callback gearbeitet werden.

### Schnittstellen eines _ccm_-Datenspeichers
Über das als Ergebnis erhaltene JavaScript-Objekt, das den _ccm_-Datenspeicher darstellt und im Folgenden `store` genannt wird, können über dessen öffentliche Eigenschaften auf folgende Schnittstellen zugegriffen werden:

Schnittstelle | Kurzbeschreibung
--- | ---
store.get | Ermittlung von Datensätzen
store.set | Erstellung oder Aktualisierung eines Datensatzes
store.del | Löschen eines Datensatzes

Genauere Informationen, wie die Schnittstellen des Datenspeichers konkret genutzt werden können, sind der [API](http://akless.github.io/ccm-developer/api/ccm/) zu entnehmen.