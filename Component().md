> [View Real Example](https://git.io/vHDX5) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-component)

* [Overview](#overview)
* [Parameters](#parameters)
* [Nested Components](#nested-components)
* [Add Modifiers](#add-modifiers)
* [Style All Components](#style-all-components)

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
<div class="header__wrapper">...</div>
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
    <td>(<code>string</code> | <code>list</code>)</td>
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

`$components` is usually a single value (a string) but can also be a list, eg. `('header', 'footer')`, should you wish to apply styles to more than one component. For such instances, an alias mixin of `components()` is available:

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
  <div class="footer__nav">...</div>
  <div class="footer__copyright">...</div>
</div>
```

###### CSS Output

```css
.footer, [class*='footer-'] {
  ...
}
.footer__nav, [class*='footer__nav--'],
.footer__copyright, [class*='footer__copyright--'] {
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
  @include component('wrapper', $glue: '_') {
    ...    
  }    
}
```

###### CSS Output

```css
.header_wrapper, [class*='header_wrapper-'] {
  ...
}
```

To globally change the component glue, pass the `$componentGlue` variable before importing Synergy:

```scss
// Set custom component glue
$componentGlue: '_';

// Import Synergy
@import "path/to/synergy";

// Modules
...
```

## Nested Components

Normally when you nest a component within another component, the nested component will be treated as a component of the parent module. Sometimes you may wish the component to be a *sub-component* of the parent component instead. The `component` mixin accepts a `$sub-component` parameter for such cases.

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
.header__user__profile, [class*='header__user__profile-'] {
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
.foo__bar__fizz, 
[class*="foo__bar__fizz--"] {
  content: '1';
}

[class*="foo__bar--"][class*="--alpha"] .foo__bar__fizz, 
[class*="foo__bar--"][class*="--alpha"] [class*="foo__bar__fizz--"] {
  content: '2';
}

[class*="foo__bar--"][class*="--alpha"] .foo__buzz, 
[class*="foo__bar--"][class*="--alpha"] [class*="foo__buzz--"] {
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
<div class="header__wrapper--fullscreen">...</div>
```

###### CSS Output

```css
.header, [class*='header--'] {
    ...
}
.header__wrapper, [class*='header__wrapper--'] {
    ...
}
[class*='header__wrapper--'][class*='--fullscreen'] {
    ...
}
```

###### Using Alternative `is()` Mixin

```scss
@include module('header') {
  ...
  
  @include component('wrapper') {
    ...

    @include is('fullscreen') {
      ...
    }
  }
}
```

## Style All Components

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
  <div class="widget__icon">...</div>
  <div class="widget__header">...</div>
</div>

<div class="widget">
  <div class="widget__icon--inline">...</div>
  <div class="widget__header--inline">...</div>
</div>
```

###### CSS Output

```css
[class*='widget__'][class*='--inline'] {
  display: inline;
}
.widget__icon, [class*='widget__icon--'] {
  color: red;
}
.widget__header, [class*='widget__header--'] {
  color: blue;
}
```