**[--- THIS PAGE IS CURRENTLY IN PRODUCTION ---]**

### Introduction
Components could be reuse other components to compose more complex interactive web apps. To do this you should set some of these _ccm_ dependencies in a _ccm_ instance configuration.

_ccm_ dependency                 | short description
---------------------------------|------------------
`[ ccm.component, url, config ]` | integrate the object of a _ccm_ component
`[ ccm.instance, url, config ]`  | integrate a new instance of a _ccm_ component
`[ ccm.proxy, url, config ]`     | integrate a _ccm_ proxy instance of a _ccm_ component

_ccm_ dependencies are a special form of _ccm_ action data. For more informations see the API of the _ccm_ helper function `ccm.helper.action()`.