* [Overview](#overview)
* [Parameters](#parameters)
* [Group Alias](#group-alias)

## Overview

The `wrapper()` mixin allows you to wrap a module (or a collection of the same module) within a wrapper *element*. This element acts as a Cell module, and is passed a modifier corresponding to the name of the wrapped module.

```scss
@include wrapper($namespace, $scope);
```

###### Example

```html
<div class="wrapper--header">
  <div class="header">...</div>
</div>
```

```scss
@include module('header') {
  ...
  @include wrapper {
    position: relative;
  }
}
```

###### CSS Output

```css
.header, [class*="header--"] {
  ...
}

[class*="wrapper--"][class*="--header"] {
  position: relative;
}
```

## Parameters

* [`$namespace`](#namespace)
* [`$scope`](#scope)

### `$namespace`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>string</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[required] the module name to use when rendering the wrapper</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>'wrapper'</code></td>
  </tr>
</table>

### `$scope`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>string</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[required] the scope/modifier to use when rendering the wrapper</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>$module</code></td>
  </tr>
</table>

## Group Alias

For semantic purposes, Cell offers a `group` alias for the wrapper mixin:

```html
<div class="group--button">
  <div class="button">...</div>
  <div class="button">...</div>
  <div class="button">...</div>
</div>
```

```scss
@include module('button') {
  ...
  @include group {
    margin-bottom: 20px;
  }
}
```