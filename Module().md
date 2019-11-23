* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Modules](#nested-modules)

> This mixin is part of the [Cell Query Draft](https://github.com/One-Nexus/Cell/wiki/Cell-Query-Draft)

## Overview

The `module()` mixin is what generates the selectors for your module.

```scss
@include module($modules, $content);
```

> Unlock more power of modules by [making them configurable](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

###### Example

```html
<div class="header">...</div>
```

```scss
@include module('header') {
  ... 
}
```

> [Learn how to add modifiers](https://github.com/One-Nexus/Cell/wiki/Modifier()) to a module

## Parameters

* [`$modules`](#modules)
* [`$content`](#content)

### `$modules`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>String</code> | <code>List</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[optional] the name of your module(s)</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>if(variable-exists('config'), (map-get($config, 'name')), '')</code></td>
  </tr>
</table>

```scss
@include module('header') {
  ...
}
```

If `$modules` is not defined, it will look for a `name` value in the module's config. This is an alternative way of using the `module()` mixin:

```scss
$config: (
  'name' : 'header'
);

@include module {
  ...   
}
```

#### Style Multiple Modules Simultaneously

`$modules` is usually a single value (a string) but can also be a list, eg. `('header', 'footer')`, should you wish to apply styles to more than one module. For such instances, an alias mixin of `modules()` is available:

```scss
@include modules(('header', 'footer')) {
  ...
}
```

### `$content`

<table>
  <tr>
    <td><b>Type</b></td>
    <td><code>Map</code></td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td>[optional] pass a <a href="https://github.com/One-Nexus/Cell/wiki/Module-Configuration#style-modulescomponents-using-configuration">CQD map</a> from which to generate CSS for the module(s)</td>
  </tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>()</code></td>
  </tr>
</table>

Instead of passing content via the module's `@content` directive, you can optionally/additionally pass content via the `$content` parameter:

> Content passed via the `$content` parameter will override content passed via the `@content` directive

```scss
@include module('header', (
  'display': block,
  ...
));
```

> The map you pass to `$content` will be parsed as [Cell Query Draft](https://github.com/One-Nexus/Cell/wiki/Cell-Query-Draft)

###### With Regular Content

```scss
@include module('header', (
  // this will take precedence
  'display': flex,
  ...
)) {
  display: block;
  ...
}
```

###### With Components/Modifiers

> ...as documented by the [Cell Query Draft](https://github.com/One-Nexus/Cell/wiki/Cell-Query-Draft) page

```sass
@include module('accordion', (
  'panel': (
    'is-active': (
      'content': (
        display: block,
        ...
      )
    )
  ),

  'title': (
    ...
  ),

  'content': (
    display: none,
    ...
  )
));
```

## Nested Modules

It is possible to nest modules within one another:

```scss
@include module('header') {
  @include module('button') {
    ...
  }
}
```

###### CSS Output

```css
.header .button, 
.header [class*='button--'],
[class*='header--'] .button, 
[class*='header--'] [class*='button--'] {
  ...
}
```

Note that the same thing could be achieved from within the `button` module using the [Context](https://github.com/One-Nexus/Cell/wiki/Context()) mixin:

```scss
@include module('button') {
  @include context('header') {
    ...
  }
}
```