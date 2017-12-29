### Table Of Contents

* [Introduction](#introduction)

### Introduction

The [_ccm_ framework](Framework) provides a service for asynchronous loading of resources.
It could be used with the method `ccm.load`.

All parameters passed to `ccm.load`, which are reference data types, are cloned to prevent them from being changed externally.

### Syntax

`ccm.load( resource1, resource2, ..., resourceX, callback );`

### Parameter Values

Parameter                              | Description
---------------------------------------|--------------------------------------------------------------------------
`resource1, resource2, ..., resourceX` | Required. The resource(s) to load asynchronously.
`callback`                             | Callback when all resources are loaded.

### Technical Details

**Return Value**
* Result(s) of the `ccm.load` call

**JavaScript Version:**
* ECMAScript 6

### More Examples

