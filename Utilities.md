* [create-config](#create-config)
* [enabled](#enabled)
* [value-enabled](#value-enabled)
* [option](#option)
* [setting](#setting)
* [this](#this)
* [theme](#theme)
* [show](#show)

## Create-Config

> Used to merge a module's default configuration with any custom configuration

```scss
create-config($defaults, $custom, $parser)
```

> This function also creates a global variable: `$config` - normally the return value of this function would be assigned to a `$config` variable, but there are certain usecases where you may wish to assign the value to a unique variable so it can be exposed globally - for such cases the `$config` variable that is required internally by Cell is generated automatically when using `create-config()` (with the return value of the `create-config()` call being used as the assignment). [See an example](#retreive-config-from-other-modules)).

<table class="table">
  <thead>
    <tr>
      <th>Param</th>
      <th>Type</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>$defaults</code></td>
      <td><code>Map</td>
      <td>The map which holds default configuration</td>
    </tr>
    <tr>
      <td>[<code>$custom</code>]</td>
      <td><code>Map</td>
      <td>The map which holds custom values</td>
    </tr>
    <tr>
      <td>[<a href="#parser"><code>$parser</code></a>]</td>
      <td><code>String</td>
      <td>Name of function to use as a custom parser for configuration</td>
    </tr>
  </tbody>
</table>

### $parser

This function will be invoked on the resultant merged map of `$defaults` and `$custom` (or just `$defaults` if `$custom` isn't passed) like so:

```scss
call(get-function($parser), $map-merged)
```

This is useful to act as an effective `middleware` for your configuration, should you need to perform any operations on it before returning it.

### Example

```scss
@function config-middleware($config) {
  // recurse the function on maps
  @if type-of($config) == 'map' {
    @each $key, $value in $config {
      $config: map-set($config, $key, config-middleware($value));
    }
  }

  // convert all string values in $config to uppercase
  @if (type-of($config) == 'string') {
    $config: to-upper-case($config);
  }

  @return $config;
}
```

```scss
$config: create-config((
  name: 'accordion',
  color: red
), $parser: 'config-middleware');

@include module {
  ...
}
```

###### Output

```css
.ACCORDION, [class*="ACCORDION--"] {
  color: red;
}
```

## Enabled

> Return a CSS property if the passed option is determined to be enabled

```scss
enabled($option, $true-value, $false-value)
```

The value will be determined to be enabled if:

* The value evaluates to a `truthy` value - unless the value is a map which contains an `enabled` key that evaluates to a `falsey` value

> This function will only work if [`create-config()`](#create-config) has been called within the module (or if you have manually created a local `$config` map)

<table class="table">
  <thead>
    <tr>
      <th>Param</th>
      <th>Type</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>$option</code></td>
      <td><code>(String|List)</td>
      <td>The option of interest</td>
    </tr>
    <tr>
      <td><code>$true—value</code></td>
      <td><code>*</td>
      <td>The value to return if <code>$option</code> is determined to be <code>enabled</code></td>
    </tr>
    <tr>
      <td><code>$false—value</code></td>
      <td><code>*</td>
      <td>The value to return if <code>$option</code> is not determined to be <code>enabled</code></td>
    </tr>
  </tbody>
</table>

### Example

```scss
$config: (
  name: 'accordion',
  someOption: true,
  foo: (
    bar: (
      enabled: true
    )
  )
);

@include module {
  color: enabled('someOption', red, blue);
  font-family: enabled(('foo', 'bar'), 'Comic Sans', 'Helvetica');        
  ...
}
```

## Value Enabled

> Determine if a passed value should be considered 'enabled'

```scss
value-enabled($value)
```

The value will be determined to be enabled if:

* The value evaluates to a `truthy` value - unless the value is a map which contains an `enabled` key that evaluates to a `falsey` value

<table class="table">
  <thead>
    <tr>
      <th>Param</th>
      <th>Type</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td><code>$value</code></td>
        <td><code>*</td>
        <td>The value to test for enablement</td>
      </tr>
  </tbody>
</table>

### Example

```scss
$config: (
  name: 'accordion',
  foo: (
    bar: (
      enabled: true
    )
  )
);

@include module {
  @if value-enabled(map-get-deep('foo', 'bar')) {
    // add some styles
  }       

  ...
}
```

## Option

> Return the value of a module's option

> This is an alias function for [map-get-deep](https://esr360.github.io/Sass-Boost/#undefined-function-map-get-deep)

```scss
option($args...)
```

### Example

```scss
$config: (
  name: 'accordion',
  foo: 'bar'
);

@include module {
  @if option($accordion, 'foo') {
    // add some styles
  }       

  ...
}
```

###### Retreive Config From Other Modules

This is useful for retrieving config from other modules whose configuration is globally exposed:

```scss
$header: create-config((
  name: 'header',
  height: 50px
)) !global;

@include module {    
  ...
}
```

```scss
$billboard: create-config((
  name: 'billboard',
  padding-top: option($header, 'height')
)) !global;

@include module {    
  ...
}
```

However, the recommendation in this case would be to extract the common value to a [theme](https://github.com/One-Nexus/Cell/wiki/Theming).

## Setting

> Alias function for option()

## This

> Get a value from the module's configuration

```scss
this($options...)
```

This is similar to the `option()` function except you don't need to pass the first argument - the function will always use the current module's configuration (i.e `$config`).

### Example

```scss
$config: (
  name: 'header',
  colors: (
    base-color: red
  )
);

@include module {    
  color: this('colors', 'base-color');
  // this is the same as:
  // color: option($header, 'colors', 'base-color');
}
```

## Theme

> Get a value from $theme if it exists

```scss
theme($options...)
```

This is similar to the `option()` function except you don't need to pass the first argument - the function will always use `$theme` as the first argument (this is useful when [using JavaScript for configuration](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration#javascript)).

### Example

```scss
@import '../../themes/myTheme.js';
@import 'config.js';

@include module {
  color: theme('primaryColor');
  // this is equivalent to:
  color: option($theme, 'primaryColor');
  // which in turn is equivalent to:
  color: map-get-deep($theme, 'primaryColor');
}
```

## Show

> Used to hide/show an element

### @include show($block, $context)

> Show an element when a parent element matches the specified context (e.g. when parent element has specified modifier)

```scss
  ...

  @include component('myComponent') {
    @include show($block, $context);
  }
```

This is just syntactic sugar for the following:

```scss
  ...
  
  @include component('myComponent') {
    display: none;

    @include context($block, $context) {
      display: block;
    }
  }
```

> See the [context() mixin](https://github.com/One-Nexus/Cell/wiki/Context()) for more information

#### Example

```html
<div class="accordion">
  <div class="accordion__panel">
    <div class="accordion__title">Accordion title 1</div>
    <div class="accordion__content">
      ...
    </div>
  </div>
  <div class="accordion__panel--active">
    <div class="accordion__title">Accordion title 2</div>
    <div class="accordion__content">
      ...
    </div>
  </div>
</div>
```

```scss
@include module('accordion') {
  ...

  @include component('content') {
    ...
    @include show(($this, 'panel'), 'active');
  }
}
```

### @include show($modifier)

> Show an element when it has the specified modifier

```scss
@include show($modifier);
```

### Customize Display Value

> Pass the `$display` argument

```scss
@include show($block, $context, $display: 'flex');
// Shorthand:
@include show($block, $context, 'flex');
```

Or:

```scss
@include show($modifier, $display: 'flex');
```