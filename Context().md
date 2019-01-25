> [View Real Example](https://git.io/vHD1v) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-extend)

* [Overview](#overview)
* [Parameters](#parameters)
* [Contexts](#contexts)

## Overview

The `context()` mixin allows you to apply styles to your module when a specified context is met.

```scss
@include context($context) {
    ...
}
```

## Parameters

* [`$context`](#context)

### `$context`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>string</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>[required] the name of the predefined context you wish to be met</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>undefined</code></td>
    </tr>
</table>

## Contexts

* [`parent-hovered`](#parent-hovered)- apply styles to a component when the parent module is hovered

### Parent-Hovered

> Apply styles to a component when the parent module is hovered

```scss
@include module('widget') {

    @include component('icon') {
        color: blue;
        @include context('parent-hovered') {
            color: white;
        }    
    }

}
```

###### CSS Output

```css
.widget_icon, [class*='widget_icon-'] {
    color: blue;
}
.widget:hover .widget_icon,
.widget:hover [class*='widget_icon-'],
[class*='widget-']:hover .widget_icon,
[class*='widget-']:hover [class*='widget_icon-'] {
    color: white;
}
```