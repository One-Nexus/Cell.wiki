> [View Real Example](https://git.io/vHDXx) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-modifier)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Modifiers](#nested-modifiers)

## Overview

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) about modifiers

* Must be used within a [`Module`](https://github.com/One-Nexus/Cell/wiki/Module()) or [`Component`](https://github.com/One-Nexus/Cell/wiki/Component()) mixin

```scss
@include modifier($modifiers, $special, $glue) {
  ...    
}
```

###### Alias

```scss
@include is($args...) {
  ...    
}
```

###### Example

```scss
@include module('button') {
  ...

  @include modifier('small') {
    font-size: 0.75em;
  }

  // or using the alias `is`:
  @include is('large') {
    font-size: 1.5em;
  }
}
```

```html
<div class="button">Button</div>
<div class="button--small">Button</div>
<div class="button--large">Button</div>
```

###### CSS Output

```css
.button, [class*="button--"] {
  ...
}
[class*="button--"][class*="--small"] {
  font-size: 0.75em;
}
[class*="button--"][class*="--large"] {
  font-size: 1.5em;
}
```

You can use any number of modifiers on a single element in the HTML, and in any order, for example:

```html
<div class="button--large--round--primary">...</div>
<div class="button--primary--large--round">...</div>
```

Note how when usng cell your markup doesn't need to be polluted with separate classes for each modifier, unlike traditional BEM which would require youre markup to be:

```html
<div class="button--large button--round button--primary">...</div>
<div class="button--primary button--large button--round">...</div>
```

However, the above markup (traditional BEM) would still be compatible with Cell out-the-box.

## Parameters

* [`$modifiers`](#modifiers)
* [`$special`](#special)
* [`$glue`](#glue)

### `$modifiers`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>string</code> | <code>list</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[required] the name of the desired modifier(s)</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>undefined</code></td>
  </tr>
</table>

`$modifiers` is usually a single value (a string) but can also be a list, eg. `('small', 'large')`, should you wish to apply styles to more than one modifier. For such instances, an alias mixin of `modifiers()` is available:

```scss
@include module('button') {
  ...
  
  @include modifiers(('buy-now', 'add-to-basket')) {
    text-transform: uppercase;
  }
  
  @include modifier('buy-now') {
    ...
  }
  
  @include modifier('add-to-basket') {
    ...
  }    
}
```

###### CSS Output

```css
.button, [class*="button-"] {
  ...
}
[class*="button--"][class*="--buy-now"], 
[class*="button--"][class*="--add-to-basket"] {
  text-transform: uppercase;
}
[class*="button--"][class*="--buy-now"] {
  ...
}
[class*="button-="][class*="--add-to-basket"] {
  ...
}
```

### `$special`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>string</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>Set a special operator</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>null</code></td>
  </tr>
</table>

#### $special == 'not'

When `$special` is set to `not`, the styles will be applied when the module/component is _not_ the specified modifier(s).

### `$glue`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>string</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>The glue to chain modifiers to modules and components</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>--</code></td>
  </tr>
</table>

If you want to use a different string to chain modifiers to modules/components, you can pass the `$glue` parameter when including the modifier:

```scss
@include module('button') {
  @include modifier('large', $glue: '-') {
    ...    
  }
}
```

###### CSS Output

```css
[class*="button-"][class*="-large"] {
  ...
}
```

To globally change the modifier glue, pass the `$modifierGlue` variable before including your modules.

```scss
// Set custom modifier glue
$modifierGlue: '-';

// Import Synergy
@import "path/to/synergy";

// Modules
...
```

## Nested Modifiers

The `modifier()` mixin is infinitely nestable allowing you to require more than one modifier for styles to take effect:

```scss
@include module('header') {  
  ...
  
  @include modifier('side') {
    position: absolute;

    @include modifier('left') {
      left: 0;
    }

    @include modifier('right') {
      right: 0;
    }
  }
}
```

```html
<div class="header--side--left">...</div>
```

###### CSS Output

```css
.header, [class*="header--"] {
  ...
}
[class*="header--"][class*="--side"] {
  position: absolute;
}
[class*="header--"][class*="--side"][class*="--left"] {
  left: 0;
}
[class*="header--"][class*="--side"][class*="--right"] {
  right: 0;
}
```