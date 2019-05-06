> [View Real Example](https://git.io/vHDX7) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-module)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Modules](#nested-modules)

## Overview

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modules) about modules

The `module()` mixin is what generates the selectors for your module.

```scss
@include module($modules) {
    ...
};
```

> Unlock more power of modules by [making them configurable](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

> [Learn how to add modifiers](https://github.com/One-Nexus/Cell/wiki/Modifier()) to a module

## Parameters

* [`$modules`](#modules)
* [`$content`](#modules)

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

### `$content`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>map</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>[optional] pass a <a href="https://github.com/One-Nexus/Cell/wiki/Module-Configuration#pass-custom-css-to-modules">configuration map</a> from which to generate CSS for the module</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>()</code></td>
    </tr>
</table>

```scss
@include module('header', (
    'display': block,
    ...
));
```

###### With Regular Content

The `module` mixin can still accept a `content` directive when passing the `content` parameter, which will take precedence:

```scss
@include module('header', (
    'display': block,
    ...
)) {
    // this will take precedence
    display: flex;
    ...
}
```

###### With Components/Modifiers

> ...as documented by the [Module Configuration](https://github.com/One-Nexus/Cell/wiki/Module-Configuration) page

```sass
@include module('accordion', (
    'component(panel)': (
        'modifier(active)': (
            'component(content)': (
                display: block,
                ...
            )
        )
    ),

    'component(title)': (
        ...
    ),

    'component(content)': (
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
.header .button, .header [class*='button-'],
[class*='header-'] .button, [class*='header-'] [class*='button-'] {
    ...
}
```