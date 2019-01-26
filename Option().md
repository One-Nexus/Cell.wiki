> [View Real Example](https://git.io/vHD1k) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-option)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Values](#nested-values)
* [Option Modifiers](#option-modifiers)

## Overview

> Conditionally apply styles to a module if a defined option is `true`

* Must be used within a [configurable module](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

```scss
@include option($option-path...) {
    ...    
}
```

###### Example

```scss
@mixin header($custom: ()) {

    $header: config((
        'dark' : false,
        'top'  : 50px
    ), $custom);
    
    // styles will be applied if 'dark' is set to 'true'
    @include option('dark') {
        ...   
    }

    // this is the same as doing:
    @if map-get($header, 'dark') {
        ...
    }
        
}
```

You can alternatively pass the bool value to your option like so:

```scss
@mixin header($custom: ()) {

    $header: config((
        'dark':(
            'enabled': false
        ),
        'side':(
            'enabled': left,
            'background': black
        ),
        'top': 50px
    ), $custom);

    // styles will be applied if ('dark', 'enabled') is set to 'true'
    @include option('dark') {
        ...   
    }
        
}
```

This allows you to pass other options to the setting.

## Parameters

* [`$option-path...`](#components)

### `$option-path...`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>arglist</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>The nested path to your desired option</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>undefined</code></td>
    </tr>
</table>

## Nested Values

It's possible to use the `option` mixin on nested configuration values:

```scss
@mixin header($custom: ()) {

    $header: config((
        'foo' : (
            'bar': (
                'qux': true
            )
        )
    ), $custom);
    
    // styles will be applied if ('foo', 'bar', 'qux) is set to 'true'
    @include option('foo', 'bar', 'qux') {
        ...   
    }

}
```

## Option Modifiers

By default, using the `option` mixin will also create a modifier for the setting; so you can apply the styles by adding the modifier to your HTML tag, regardless of the setting's value:

```html
<div class="header-dark">
    ...
</div>
```

> N.B - if you are retrieving a nested value from the configuration, the modifier key will be the last key in the tree:

If you are watching your CSS output, you may wish to remove these modifiers (and related selectors) from the generated styles and only use them conditionally. To do so, you can pass the `extend-options` option to your module's config, and set it to **false**:

```scss
@mixin header($custom: ()) {

    $header: config((
        'extend-options': false,
        'dark' : false,
        'top'  : 50px
    ), $custom);
    
    ...
        
}
```

To set this option globally for all modules, use the `$extend-options` variable before importing your modules:

```scss
// Disable creation of modifiers for module settings
$extend-options : false;

// Import Synergy
@import "path/to/synergy"

// Your Modules
...
```