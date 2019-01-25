## Config

> Used to merge a module's default configuration with any custom values passed to the module

```sass
config($map-old, $map-new, $parser)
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
            <td><code>$map-old</code></td>
            <td><code>Map</td>
            <td>The map which holds default configuration</td>
        </tr>
        <tr>
            <td><code>$map-new</code></td>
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

> Return a CSS property if the passed option is enabled

## Value Enabled

> Determine if a passed value should be considered 'enabled'

## Option

> Return the value of a module's option

## Setting

> Alias function for option()

## This

> Get a value from the module's configuration