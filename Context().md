* [Overview](#overview)
* [Parameters](#parameters)

> This mixin is part of the [Cell Query Draft](https://github.com/One-Nexus/Cell/wiki/Cell-Query-Draft#context-mixin)

## Overview

This mixin allows you generate styles when the target element is within a parent module or component, optionally filtered by one or more modifier(s)/pseudo-state(s).

```scss
@include context($block, $context);
```

###### Example

> In the below example, `$this` is a global variable that output's the current module's name, which in this case would be `'accordion'` ([learn more](https://github.com/One-Nexus/Cell/wiki/Global-Variables#module))

```scss
@include module('accordion') {
  @include component('content') {
    display: none;

    @include context(($this, 'panel'), 'active') {
      display: block;
    }
  }
}
```

Which is equivalent to (in the sense they output the same CSS):

```scss
@include module('accordion') {
  @include component('panel') {
    @include is('active') {
      @include component('content') {
        display: block;
      }
    }
  }

  @include component('content') {
    display: none;
  }
}
```

```html
<div class="accordion">
  <div class="accordion__panel">
    <div class="accordion_title">...</div>
    <div class="accordion__content">
      ...
    </div>
  </div>
  <div class="accordion__panel--active">
    <div class="accordion_title">...</div>
    <div class="accordion__content">
      ...
    </div>
  </div>
</div>
```

###### CSS Output

```css
.accordion__content, 
[class*="accordion__content--"] {
  display: none;
}

[class*="accordion__panel--"][class*="--active"] .accordion__content, 
[class*="accordion__panel--"][class*="--active"] [class*="accordion__content--"] {
  display: block;
}
```

## Parameters

* [`$block`](#block)
* [`$context`](#context)

### `$block`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>String</code> | <code>List</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>The name of a module or a list that will be concatenated to a BEM component selector</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>undefined</code></td>
  </tr>
</table>

#### `$block` as `String`

```scss
.foo {
  @include context('myModule') {
    color: red;
  }
}
```

###### CSS Output

```css
.myModule .foo {
  color: red;
}

[class*="myModule--"] .foo {
  color: red;
}
```

#### `$block` as `List`

```scss
.foo {
  @include context('myModule', 'fizz', 'buzz') {
    color: red;
  }
}
```

###### CSS Output

```css
.myModule__fizz__buzz .foo {
  color: red;
}

[class*="myModule__fizz__buzz--"] .foo {
  color: red;
}

```

### `$context`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>String</code> | <code>List</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>The name of a modifier of pseudo-state (pseudo-state must be prepended with <code>:</code>)</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>null</code></td>
  </tr>
</table>

###### Example

```scss
.foo {
  @include context('myModule', ('active', ':hover')) {
    color: blue;
  }
}
```

###### CSS Output

```css
[class*="myModule--"][class*="--active"] .foo {
  color: blue;
}

.myModule:hover .foo {
  color: blue;
}

[class*="myModule--"]:hover .foo {
  color: blue;
}
```