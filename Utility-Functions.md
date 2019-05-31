* [config](#config)
* [enabled](#enabled)
* [value-enabled](#value-enabled)
* [option](#option)
* [setting](#setting)
* [this](#this)
* [theme](#theme)

## Config

> Used to merge a module's default configuration with any custom configuration

```sass
config($defaults, $custom, $parser)
```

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
            <td><code>$custom</code></td>
            <td><code>Map</td>
            <td>The map which holds custom values</td>
        </tr>
        <tr>
            <td><a href="#parser"><code>$parser</code></a></td>
            <td><code>String</td>
            <td>Name of function to use as a custom parser for configuration</td>
        </tr>
    </tbody>
</table>

### $parser

This function will be invoked on the resultant merged map of `$map-old` and `$map-new` like so:

```sass
call(get-function($parser), $map-merged)
```

This is useful to act as an effective `middleware` for your configuration, should you need to perform any operations on it before returning it.

### Example

```scss
@function config-middleware($config) {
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
@mixin accordion($custom: ()) {
    $accordion: config((
        name: 'accordion',
        color: red
    ), $custom, 'config-middleware');

    @include module {
        ...
    }
}
```

```scss
@include accordion((
    name: 'collapsable'
    color: #0083FF
));
```

###### Output

```css
.COLLAPSABLE, [class*="COLLAPSABLE-"] {
    color: #0083FF
}
```

## Enabled

> Return a CSS property if the passed option is determined to be enabled

```sass
enabled($option, $true-value, $false-value)
```

The value will be determined to be enabled if:

* The value evaluates to a `truthy` value - unless the value is a map which contains an `enabled` key that evaluates to a `falsey` value

> This function will only work if [`config()`](#config) has been called within the module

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
            <td><code>$true-value</code></td>
            <td><code>*</td>
            <td>The value to return if <code>$option</code> is determined to be <code>enabled</code></td>
        </tr>
        <tr>
            <td><code>$false-value</code></td>
            <td><code>*</td>
            <td>The value to return if <code>$option</code> is not determined to be <code>enabled</code></td>
        </tr>
    </tbody>
</table>

### Example

```scss
@mixin accordion($custom: ()) {
    $accordion: config((
        name: 'accordion',
        someOption: true,
        foo: (
            bar: (
                enabled: true
            )
        )
    ), $custom);

    @include module {
        color: enabled('someOption', red, blue);
        font-family: enabled(('foo', 'bar'), 'Comic Sans', 'Helvetica');        

        ...
    }
}
```

## Value Enabled

> Determine if a passed value should be considered 'enabled'

```sass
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
@mixin accordion($custom: ()) {
    $accordion: config((
        name: 'accordion',
        foo: (
            bar: (
                enabled: true
            )
        )
    ), $custom);

    @include module {
        @if value-enabled(map-get-deep('foo', 'bar')) {
            // add some styles
        }       

        ...
    }
}
```

## Option

> Return the value of a module's option

> This is an alias function for [map-get-deep](https://esr360.github.io/Sass-Boost/#undefined-function-map-get-deep)

```sass
option($args...)
```

### Example

```scss
@mixin accordion($custom: ()) {
    $accordion: config((
        name: 'accordion',
        foo: 'bar'
    ), $custom);

    @include module {
        @if option($accordion, 'foo') {
            // add some styles
        }       

        ...
    }
}
```

This is useful for retrieving config from other modules whose configuration is globally exposed:

```scss
@mixin header($custom: ()) {
    $header: config((
        name: 'header',
        height: 50px
    ), $custom) !global;

    @include module {    
        ...
    }
}
```

```scss
@mixin billboard($custom: ()) {
    $billboard: config((
        name: 'billboard',
        padding-top: option($header, 'height')
    ), $custom) !global;

    @include module {    
        ...
    }
}
```

## Setting

> Alias function for option()

## This

> Get a value from the module's configuration

```sass
this($options...)
```

This is similar to the `option()` function except you don't need to pass the first argument - the function will always use the current module's configuration (assuming the [`config()`](#config) function has been called).

### Example

```scss
@mixin header($custom: ()) {
    $header: config((
        name: 'header',
        colors: (
            base-color: red
        )
    ), $custom);

    @include module {    
        color: this('colors', 'base-color');
        // this is the same as:
        // color: option($header, 'colors', 'base-color');
    }
}
```

## Theme

> Get a value from $theme if it exists

```sass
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