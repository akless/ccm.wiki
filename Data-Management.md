**... THIS PAGE IS CURRENTLY IN PROGRESS ...**

### Table Of Contents
* [Introduction](#introduction)
* [Choosable Data Levels](#choosable-data-levels)
  * [Data Level 1: Javascript Object](#data-level-1-javascript-object)
  * [Data Level 2: IndexedDB](#data-level-2-indexeddb)
  * [Data Level 3: Server-side Database](#data-level-3-server-side-database)
* [Usage Example](#usage-example)
* [Supported Operations](#supported-operations)
* [Server Interface](#server-interface)
* [Usable Network Protocols](#usable-network-protocols)
* [Data Dependencies](#data-dependencies)
* [Caching](#caching)
* [Getting Results](#getting-results)

### Introduction
The [_ccm_ runtime environment](Runtime-Environment) provide a service for component developer for data management. The service could be used with the method `ccm.store`. This method allows the usage of _ccm_ datastores. A _ccm_ datastore can manage datasets in one of three [choosable data levels](#choosable-data-levels).

### Choosable Data Levels

#### Data Level 1: Javascript Object
On the first level the data will be managed in an local JavaScript object. Than all managed datasets are fugitive data which are gone when webpage is reloaded.

#### Data Level 2: IndexedDB
On the second level the data will be managed in the clientside database [IndexedDB](https://en.wikipedia.org/wiki/Indexed_Database_API). Than all managed data is still there after page reload. This is specially interesting for offline functionality.

#### Data Level 3: Server-side Database
On the third level the data will be managed in any server-side database of choice. The server must have an [_ccm_ compatible interface](#server-interface). Than all managed datasets are stored persistent on a server and they are not bounded to a specific client.

#### Usage Example
The following code shows an first simple example of working with a _ccm_ datastore:

```js
// create a empty datastore of data level 1
var store = ccm.store();

// store new dataset with unique key 'test' in created datastore
var created_dataset = store.set( { key: 'test', value: 4711 } );

// get stored dataset
var requested_dataset = store.get( 'test' );

// update stored dataset
var updated_dataset = store.set( { key: 'test', value: 'foo' } );

// delete stored dataset
var deleted_dataset = store.del( 'test' );
```

### Supported Operations
A _ccm_ datastore supports the following operation:

Operation  | Description
---------- | ----------------------------------------------------
get(key)   | Get a single dataset with the given key.
get(query) | Get all datasets that matches the given query.
set(data)  | Create a new dataset that contains the given data.
set(prio)  | Updates a existing dataset with given priority data.
del(key)   | Delete a existing dataset with given key.

For more details how to use these operations see the [type definition to a _ccm_ datastore](http://akless.github.io/ccm-developer/api/ccm/ccm.types.html#.store) in the [API](http://akless.github.io/ccm-developer/api/ccm/) of the [_ccm_ runtime environment](runtime-environment). Here you see which data level supports which operations:

Operation  | L1: JavaScript Object | L2: IndexedDB | L3: Redis   | L3: MongoDB
---------- |:---------------------:|:-------------:|:-----------:|:------------:
get(key)   | supported             | supported     | supported   | supported
get(query) | supported             | -             | -           | supported*
set(data)  | supported             | supported     | supported   | supported
set(prio)  | supported             | supported     | supported** | supported***
del(key)   | supported             | supported     | supported   | supported

\* all specific MongoDB queries are possible  
\** no partial update (updates always complete dataset)  
\*** support deep partial updates (with dot notation)  

Note that on data level 3 the server not only can have Redis and MongoDB as database. This are only common examples. For example the server-side database must not be an NoSQL database. Which of the operations other databases support depends mainly on the [server interface](#server-interface).

### Server Interface
...

### Usable Network Protocols
...

### Data Dependencies
...

### Caching
...

### Getting Results
Each of the datastore operations has a callback as second parameter. The result of an operation will be provided to the callback function as first parameter. If the operation don't causes any asynchron operation, the result will be also provided as return value. Operations on data level 1 are synchron and operations on higher data levels are asynchron.
No matter of synchron or asynchron, in case of doubt use the callback function to collect the requested dataset(s).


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