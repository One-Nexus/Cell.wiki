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

This function will be invoked on the resultant merged map of `$map-old` and $map-new` like so:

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
        'name': 'accordion',
        'color': red
    ), $custom, 'config-middleware');

    @include module {
        ...
    }
}
```

```scss
@include accordion((
    'name': 'collapsable'
    'color': #0083FF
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

* The value is a map which contains an `enabled` key that evaluates to a `truthy` value
* The value evaluates to a `truthy` value (unless the value is a map which contains an `enabled` key that evaluates to a `falsey` value)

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
        'name': 'accordion',
        'someOption': true,
        'foo': (
            'bar': (
                'enabled': true
            )
        )
    ), $custom);

    @include module {
        color: if(enabled('someOption', red, blue);
        font-family: if(enabled(('foo', 'bar'), 'Comic Sans', 'Helvetica');        

        ...
    }
}
```

## Value Enabled

> Determine if a passed value should be considered 'enabled'

## Option

> Return the value of a module's option

## Setting

> Alias function for option()

## This

> Get a value from the module's configuration