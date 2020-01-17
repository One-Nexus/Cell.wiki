You can change how Cell generates CSS by modifying the available global variables. To overwrite the default variables simply re-define them in your Sass before including your modules.

```scss
@import 'path/to/cell';

$moduleNamespace: 'CELL-';

@include module('button') {
  display: inline-block;
}
```

###### CSS Output

```CSS
.CELL-button, [class*="CELL-button--"] {
  display: inline-block;
}
```

## `$moduleNamespace`

> Prepend modules names with the specified namespace when generating CSS

<table>
  <tr>
    <th>Default</th>
    <td><code>null</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>String</code></td>
  </tr>
</table>

## `$modifierGlue`

> The glue to connect modifiers to modules/components

<table>
  <tr>
    <th>Default</th>
    <td><code>--</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>String</code></td>
  </tr>
</table>

## `$componentGlue`

> The glue to components to modules/components

<table>
  <tr>
    <th>Default</th>
    <td><code>__</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>String</code></td>
  </tr>
</table>

## `$extendOptions`

> When using the [Option mixin](https://github.com/One-Nexus/Cell/wiki/Option()), control whether modifiers are generated for each option

<table>
  <tr>
    <th>Default</th>
    <td><code>true</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>Boolean</code></td>
  </tr>
</table>

## `$sassConfigParser`

> When using [`this()`](https://github.com/One-Nexus/Cell/wiki/utilities#this) to retreive a configuration value or using [`create-config()`](https://github.com/One-Nexus/Cell/wiki/utilities#create-config) to generate configuration, optionally parse the value(s) using a custom function

<table>
  <tr>
    <th>Default</th>
    <td><code>null</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>String</code> (name of the current module)</td>
  </tr>
</table>

## `$outputCSSFromConfig`

> When enabled, module configuration will be parsed as [Cell Query](https://github.com/One-Nexus/Cell/wiki/Cell-Query)

<table>
  <tr>
    <th>Default</th>
    <td><code>false</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>Bool</code></td>
  </tr>
</table>

## `$module`

> WARNING: Do not manually overwrite this variable

> Returns the name of the current module (alias: `$this`)

<table>
  <tr>
    <th>Default</th>
    <td><code>null</code></td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>String</code> (name of a function)</td>
  </tr>
</table>