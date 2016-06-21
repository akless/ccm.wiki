**[--- THIS PAGE IS CURRENTLY IN PRODUCTION ---]**

### Introduction
Components could be reuse other components to compose more complex interactive web apps. A component developer could reuse other components via the instance configuration by setting some of the following _ccm_ dependencies:

_ccm_ dependency                 | Short description
---------------------------------|--------------------------------------------------------
`[ ccm.component, url, config ]` | Integrates the object of a _ccm_ component.
`[ ccm.instance, url, config ]`  | Integrates an new instance of a _ccm_ component.
`[ ccm.proxy, url, config ]`     | Integrates an _ccm_ proxy instance of a _ccm_ component.

At runtime the result of the solved _ccm_ dependency is accessible via the corresponding public instance member of the _ccm_ instance. The following sections describes in which situation which integration make sense. Each section gives an simple code example.

### Integration of an _ccm_ component object
If a component developer needs more than one _ccm_ instance out of a reused component or don't know before runtime how many _ccm_ instances will be needed, than the integration of the component object is the right choice. The object offers the methods `instance` and `render` which allows the component developer to create any amount of _ccm_ instances out of the reused component.

#### Example
...

### Integration of an _ccm_ instance
If only one single _ccm_ instance is needed ...

#### Example
...

### Integration of an _ccm_ proxy instance
...

#### Example
...