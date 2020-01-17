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

The Cell Naming Convention adheres to the principles of [Cell Query](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Cell-Query#introduction). You can learn more about the theory behind the Cell Naming Convention by reading the [Cell Query Introduction](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Cell-Query#introduction).

###### Next steps...

Checkout the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module) page.