> [View Real Example](https://git.io/vHDX5) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-component)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Components](#nested-components)
* [Add Modifiers](#add-modifiers)
* [Global Component Styles](#global-component-styles)

## Overview

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Must be used within a [`Module`](https://github.com/One-Nexus/Cell/wiki/Module()) mixin

```scss
@include component($components, $content, $sub-component, $glue) {
    ...    
}
```

###### Example

```html
<div class="header_wrapper">...</div>
```

```scss
@include module('header') {
    
    ...

    @include component('wrapper') {
        ...    
    }    
    
}
```

## Parameters

* [`$components`](#components)
* [`$content`](#content)
* [`$sub-component`](#sub-component)
* [`$glue`](#glue)

### `$components`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>string</code> | <code>list</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>[optional] the name of your component(s)</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>null</code></td>
    </tr>
</table>

`$components` is usually a single value but can also be a list, eg. `('header', 'footer')`, should you wish to apply styles to more than one component. For such instances, an alias mixin of `components()` is available:

```scss
@include module('footer') {

    ...
    
    @include components(('nav', 'copyright')) {
        ...    
    }    
    
}
```

```html
<div class="footer">
    <div class="footer_nav">...</div>
    <div class="footer_copyright">...</div>
</div>
```

###### CSS Output

```css
.footer, [class*='footer-'] {
    ...
}
.footer_nav, [class*='footer_nav-'],
.footer_copyright, [class*='footer_copyright-'] {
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
        <td>[optional] used for passing styles to your component(s)</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>()</code></td>
    </tr>
</table>

Instead of passing content via the module's `@content` directive, you can optionally/additionally pass content via the `$content` parameter:

```scss
@include component($modules: 'foo', $content: (
    'color': red,
    'border-radius': 4px
));
```

###### Shorthand

```sass
@include component('foo', (
    'color': red,
    'border-radius': 4px
));
```
Which is equivalent to:

```sass
@include component('foo') {
    color: red;
    border-radius: 4px;
}
```

Doing this means the properties can be accessed and manipulated internally, for example to prevent duplicates:

```scss
// Properties will be duplicated in output
@include component('foo') {
    color: red;
    color: blue;
}

// Properties will not be duplicated in output
@include component('foo', (
    'color': red,
    'color': blue
));
```

### `$sub-component`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>boolean</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>Used for creating <a href="#nested-components">sub-components</a></td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>false</code></td>
    </tr>
</table>

### `$glue`

<table>
    <tr>
        <td><b>Type</b></td>
        <td><code>string</code></td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>The glue to chain components to modules</td>
    </tr>
    <tr>
        <td><b>Default</b></td>
        <td><code>_</code></td>
    </tr>
</table>

If you want to use a different string to chain components to modules, you can pass the `$glue` parameter when including the module:

```scss
@include module('header') {
    @include component('wrapper', $glue: '__') {
        ...    
    }    
}
```

###### CSS Output

```css
.header__wrapper, [class*='header__wrapper-'] {
    ...
}
```

To globally change the component glue, pass the `$component-glue` variable with before importing Synergy.

```scss
// Set custom component glue
$component-glue: '__';

// Import Synergy
@import "path/to/synergy";

// Modules
...

```

## Nested Components

It is possible to nest components within one another. In such cases, the nested component is considered to be a `sub-component`:

```scss
@include module('header') {
    @include component('user') {
        @include component('profile', $sub-component: true) {
            ...
        }
    }
}
```

###### Using Alias `sub-component` Mixin

```scss
@include module('header') {
    @include component('user') {
        @include sub-component('profile') {
            ...
        }
    }
}
```

###### CSS Output

```css
.header_user_profile, [class*='header_user_profile-'] {
    ...
}
```

The below example demonstrates the differences between nesting the `component` and the `sub-component` mixins:

```scss
@include module('foo') {
    @include component('bar') {
        @include sub-component('fizz') {
            content: '1';
        }
        @include modifier('alpha') {
            @include sub-component('fizz') {
                content: '2';
            }
            @include component('buzz') {
                content: '3';
            }
        }
    }
}
```

###### Output

```css
.foo_bar_fizz, 
[class*="foo_bar_fizz-"] {
  content: '1';
}

[class*="foo_bar-"][class*="-alpha"] .foo_bar_fizz, 
[class*="foo_bar-"][class*="-alpha"] [class*="foo_bar_fizz-"] {
  content: '2';
}

[class*="foo_bar-"][class*="-alpha"] .foo_buzz, 
[class*="foo_bar-"][class*="-alpha"] [class*="foo_buzz-"] {
  content: '3';
}
```

## Add Modifiers

Components work like regular modules, in the sense that you can add modifiers:

```scss
@include module('header') {

    ...
    
    @include component('wrapper') {
        ...
        @include modifier('fullscreen') {
            ...
        }
    }
        
}
```

```html
<div class="header_wrapper-fullscreen">...</div>
```

###### CSS Output

```css
.header, [class*='header-'] {
    ...
}
.header_wrapper, [class*='header_wrapper-'] {
    ...
}
[class*='header_wrapper-'][class*='-fullscreen'] {
    ...
}
```

## Global Component Styles

By not passing a parameter to the `component()` mixin, you can apply styles to all components of the parent module:

```scss
@include module('widget') {

    @include component {
        @include modifier('inline') {
            display: inline;
        }    
    }
    
    @include component('icon') {
        color: red;
    }
    
    @include component('header') {
        color: blue;
    }
    
}
```

```html
<div class="widget">
    <div class="widget_icon-inline">...</div>
    <div class="widget_header-inline">...</div>
</div>
```

###### CSS Output

```css
[class*='widget_'][class*='-inline'] {
    display: inline;
}
.widget_icon, [class*='widget_icon-'] {
    color: red;
}
.widget_header, [class*='widget_header-'] {
    color: blue;
}
```