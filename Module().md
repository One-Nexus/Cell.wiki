> [View Real Example](https://git.io/vHDX7) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-module)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Modules](#nested-modules)

## Overview

> [Learn more](#TODO) about modules

The `module()` mixin is what generates the selectors for your module.

```scss
@include module($modules, $type) {
    ...
};
```

> Unlock more power of modules by [making them configurable](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

> [Learn how to add modifiers](https://github.com/One-Nexus/Cell/wiki/Modifier()) to a module

## Parameters

* [`$modules`](#modules)
* [`$type`](#type)

### `$modules`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>string</code> | <code>list</code></td>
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

If `$modules` is not defined, it will look for a `name` value in your module's config. This is an alternative way of using the `module()` mixin:

```scss
@mixin header($custom: ()) {
    
    $header: config((
        'name' : 'header'
    ), $custom);
    
    @include module {
        ...   
    }
        
}
```

`$modules` is usually a single value but can also be a list, eg. `('header', 'footer')`, should you wish to apply styles to more than one module. For such instances, an alias mixin of `modules()` is available:

```scss
@include modules(('header', 'footer')) {
    ...
}
```

### `$type`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>('flex'|'chain'|'static')</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>[optional] this defines how the mixin generates the selectors for your component(s)</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>flex</code></td>
    </tr>
</table>

* [Flex](#flex)
* [Chain](#chain)
* [Static](#static)
* [Change Globally](#change-globally)

#### Flex

```scss
@include module('header', 'flex') {
    ...
}
```

This is the default value for a module; it creates selectors for both `.module` and `[class*="module-"]`, allowing you to use both the naked module as well as modifiers. Whilst this is the most flexible option, it does mean the generated CSS is slightly greater, which is what the other 2 options are for.

###### CSS Output

```css
.header, [class*="header-"] {
    ...
}
```

> If using the global default `$type` value of `flex`, you do not need to pass a second parmeter here to achieve the `flex` option

#### Chain

```scss
@include module('header', 'chain') {
    ...
}
```

###### CSS Output

```css
[class*="header-"] {
    ...
}
```

The chain option should be used if you are looking to optimise your CSS output, and you know your module will not exist as a naked selector without modifiers. Ie - this option outputs only `[class*="module-"]`, thefore you cannot use `.module` to achieve any styles.

#### Static

```scss
@include module('header', 'static') {
    ...
}
```

###### CSS Output

```css
.header {
    ...
}
```

The static option creates only the naked selector for your module; ie - `.selector`, meaning no modifiers or components can be used.

#### Change Globally

To globally change the default type from `flex` to something else, pass your specified value to the `$selector-type` variable before including your modules.

```scss
// Re-define default selector type
$selector-type: 'chain';

// Import Synergy
@import 'path/to/synergy'

// Modules
...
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
.header .button, .header [class*='button-'],
[class*='header-'] .button, [class*='header-'] [class*='button-'] {
    ...
}
```