* [Overview](#overview)
* [Parameters](#parameters)
* [State Mixins](#state-mixins)

> This mixin is part of the [Cell Query Draft](https://github.com/One-Nexus/Cell/wiki/Cell-Query-Draft)

## Overview

The `pseudo-state()` mixin allows you to apply styles to your modules/components when certain pseudo-states are applied (can also be used for generating styles for pseudo-elements).

```scss
@include pseudo-state($state);
```

## Parameters

* [`$state`](#state)

### `$state`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>String</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[required] the name of the pseudo-state to apply styles use</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>undefined</code></td>
  </tr>
</table>

## State Mixins

* [`hover`](#hover) - apply styles to a module/component when it is hovered

### Hover

> Apply styles to a module/component when it is hovered

```scss
@include module('widget') {
  @include hover {
    // hover styles
  }
}
```

Equivalent to:


```scss
@include module('widget') {
  @include pseudo-state('hover') {
    // hover styles
  }
}
```

Equivalent to:

```scss
@include module('widget') {
  &:hover {
    // hover styles
  }
}
```