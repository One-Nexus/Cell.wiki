The naming convention as required by your markup/HTML when using by Cell is a variant of [BEM](http://getbem.com/naming/), and is 90% identical. The main differences are:

* Blocks are called *Modules*
* Elements are called *Components*
* Modules and Components do not need separate classes for modifiers
* Cell has [*Sub-Components*](https://github.com/One-Nexus/Cell/wiki/Component()#sub-components)

###### BEM

```html
<div class="panel panel--highlight panel--large">
  ...
</div>
```

###### Cell

```html
<div class="panel--highlight--large">
  ...
</div>
```

> Read the [BEM page](http://getbem.com/naming/) for more information, keeping in mind that Cell refers to Blocks as _Modules_, and Elements as _Components_

###### Next steps...

Checkout the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module) page.