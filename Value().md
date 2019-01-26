> [View Real Example](https://git.io/vHD1O) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-value)

* [Overview](#overview)
* [Parameters](#parameters)
* [Detailed Example](#example)

## Overview

> Conditionally apply styles to a module if a defined option is a certain value

* Must be used within an [Option](https://github.com/One-Nexus/Cell/wiki/Option()) mixin

```scss
@include value($value) {
    ...    
}
```

## Parameters

* [`$value`](#value)

### `$value`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>*</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>The value on which to test to apply conditional styles</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>undefined</code></td>
    </tr>
</table>

## Example

You may have a set of styles you wish to use conditionally, and you may wish for these styles to vary depending on the value passed to the option. Let's look at the following example - imagine your website has a side header, and you want to easily change whether it appears on the left or right hand side:

```scss
@mixin header($custom: ()) {
    $header: config((
        'side' : false // 'left' or 'right'
    ), $custom);
    
    @include module('header') {
        @include option('side') {
            // core side header styles
            @include value('left') {
                // left side styles
            }
            @include value('right') {
                // right side styles
            }
        } 
    }   
}
```

```scss
@include header();
```

###### CSS Output

```css
[class*='header-'][class*='-side'] {
    ...
}
[class*='header-'][class*='-side'][class*='-left'] {
    ...
}
[class*='header-'][class*='-side'][class*='-right'] {
    ...
}
```

And setting the value to `left`:

```scss
@include header((
    'side': left
));
```

###### CSS Output

```css
.header, [class*='header-'] {
    ...
}
.header, [class*='header-'],
[class*='header-'][class*='-side'][class*='-left'] {
    ...
}
[class*='header-'][class*='-side'][class*='-right'] {
    ...
}
```

The above example inserts an optional set of styles if `side` is set to anything other than **false**. Depending on the value of your option, we can choose to include additional styles by using the `value()` mixin. 

### Value Modifiers

By default these options are extended as modifiers so you can use them regardless of the setting's value:

```html
<div class="header-side-left">..</div>
```

```html
<div class="header-side-right">..</div>
```

Because of how modifiers work, the order does not matter:

```html
<div class="header-left-side">..</div>
```

```html
<div class="header-right-side">..</div>
```

For clarity, with the `side` option set to either `left` or `right` in the above example, you don't need to pass any modifiers to the HTML:

```html
<div class="header">...</div>
```

### Getting Creative

In some circumstances, we can achieve the same thing without having to use the `option()` mixin. Consider the above example; "left" and "right" are both also CSS properties, so we can pass the setting's value as a CSS property:

```scss
@mixin header($custom: ()) {

    $header: config((
        'side' : left;
    ), $custom);
    
    @include module('header') {
        @include option('side') {
            // Side-Header Styles
            ...
            #{this('side')}: 0; // left: 0;
        }
    }
    
}
```

The above example is assuming we have a setup where the header's position is controlled via:

* `left: 0;` for a left header
* `right: 0;` for a right header

### Including Your Module

Our module is now ready to be included; to include the module with the default settings you have created, all that's required is:

```scss
@include header;
```

To include your header with customised options, this is done like so:

```scss
@include header((
    'dark' : true,
    'side' : left,
    'top'  : 0
));
```