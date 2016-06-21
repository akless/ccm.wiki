**[--- THIS PAGE IS CURRENTLY IN PRODUCTION ---]**

### Introduction
Components could be reuse other components to compose more complex interactive web apps. A component developer could reuse other components via the instance configuration by setting some of the following _ccm_ dependencies:

_ccm_ dependency                 | Short description
---------------------------------|--------------------------------------------------------
`[ ccm.component, url, config ]` | Integrates the object of a _ccm_ component.
`[ ccm.instance, url, config ]`  | Integrates an new instance of a _ccm_ component.
`[ ccm.proxy, url, config ]`     | Integrates an _ccm_ proxy instance of a _ccm_ component.

At runtime the result of the solved _ccm_ dependency is accessible via the corresponding public instance member of the _ccm_ instance. The following sections describes in which situation which integration make sense.

### Integration of an object of a _ccm_ component
If its unknown how many _ccm_ instances needed, than this integration is the right choice.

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