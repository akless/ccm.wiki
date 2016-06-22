### Table Of Contents
* [Introduction](#introduction)
* [_ccm_ Dependencies for Composition](#ccm-dependencies-for-composition)
* [Integration of an _ccm_ Component Object](#integration-of-an-ccm-component-object)
  * [Example](#example)
* [Integration of an _ccm_ Instance](#integration-of-an-ccm-instance)
  * [Example](#example-1)

### Introduction
Components could be reuse other components to compose more complex interactive web apps.

### _ccm_ Dependencies for Composition
A component developer could reuse other components via the instance configuration by setting some of the following _ccm_ dependencies:

_ccm_ dependency                 | Short description
---------------------------------|--------------------------------------------------------
`[ ccm.component, url, config ]` | Integrates the object of a _ccm_ component.
`[ ccm.instance, url, config ]`  | Integrates an new instance of a _ccm_ component.

At runtime the result of the solved _ccm_ dependency is accessible via the corresponding public instance member of the _ccm_ instance. The following sections describes in which situation which integration make sense. Each section gives an simple code example for better explanation.

### Integration of an _ccm_ Component Object
If a component developer needs more than one instance of a reused _ccm_ component or don't know before runtime how many instances will be needed, then the integration of the component object is the right choice. The object offers the methods `instance()` and `render()` which allows the component developer to create any amount of _ccm_ instances out of the reused component. Then each created instance could be embedded in a different inner website area, could have different configurations and manage it's content independent of the other created instances without any conflicts or side effects.

#### Example
The following example shows a _ccm_ component that integrates the object of another component and uses it to create several instances out of this reused component. Each created instance gets an own inner website area for own content. In other words: The reused component will be embedded several times. By default the component embeds the blank component five times.

```js
/** ccm.multi_blank.js */
ccm.component( {              // This component is also available in this
  name: 'multi_blank',        // GitHub repository (akless/ccm-developer).
  config: {
    component: [ ccm.component, '../blank/ccm.blank.js' ], // component obj integration
    times: 5                 // amount of times the reused component has to be embedded
  },
  Instance: function () {
    this.render = function ( callback ) {
      var element = ccm.helper.element( this ).html( '' );
      for ( var i = 1; i <= this.times; i++ ) {
        var id = this.index + '-' + i;                    // prepare unique HTML id
        element.append( '<div id="' + id + '"></div>' );  // append inner website area
        this.component.render( jQuery( '#' + id ) );      // Embeds reused component in
      }                                                   // the appended website area
      if ( callback ) callback();                         // with the prepared HTML id.
    }
  }
} );
```

Be careful that an HTML id must be unique in the hole website and a component developer don't know in which website his component will be embedded in later times and which id's already exists there. To make sure that a self-made id is always unique you have to use the index of your current _ccm_ instance as prefix inside your id.

### Integration of an _ccm_ Instance
If a component developer wants to embed another component once only, then the integration of an single _ccm_ instance of that component is the right choice. The integrated instance offers the method `render()` for embedding.

#### Example
The following example shows a _ccm_ component that integrates two instances of different _ccm_ components. Each integrated instance gets an own inner website area for own content. In other words: Both reused components will be embedded. By default the component embeds the blank component and the chat component inside its own website area.

```js
/** ccm.blank_chat.js */
ccm.component( {              // This component is also available in this
  name: 'blank_chat',         // GitHub repository (akless/ccm-developer).
  config: {
    instance_a: [ ccm.instance, '../blank/ccm.blank.js' ],  // Integration of two ccm
    instance_b: [ ccm.instance, '../chat/ccm.chat.js' ]     // instances of different
  },                                                        // ccm components.
  Instance: function () {
    this.init = function ( callback ) {
      this.instance_a.element = ccm.helper.find( this, '.a' );  // Set website area for
      this.instance_b.element = ccm.helper.find( this, '.b' );  // both ccm instances.
      callback();
    };
    this.render = function ( callback ) {
      var element = ccm.helper.element( this );
      element.html( '<div class="a"></div><div class="b"></div>' );
      this.instance_a.render();    // Embeds each of both ccm instances
      this.instance_b.render();    // in different inner website areas.
      if ( callback ) callback();
    }
  }
} );
```

Note that component developers have to avoid selecting HTML tags outside the website area of the own current _ccm_ instance. So make sure that you use the helper function `ccm.helper.find()` for selecting inner HTML tags.