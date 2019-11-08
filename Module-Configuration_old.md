One of the most powerful aspects of Cell is the ability to configure the modules that you create. Modules can be configured by either Sass, JavaScript or JSON.

* [Sass-Level Configuration](#sass-level-configuration)
* [JavaScript/JSON Configuration](#javascriptjson-configuration)
* [Pass Custom CSS to Modules/Components](#pass-custom-css-to-modulescomponents)
* [Configuration Keywords](#configuration-keywords)
* [Custom Property](#custom-property)

### Sass-Level Configuration

If you are not concerned with things like using [JavaScript/JSON for your module's configuration](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration) or using fancy JavaScript frameworks like React, and just want to use Cell to generate a CSS stylesheet file for your project, you can still harness the power of configuration.

* Wrap the `module()` instance with a mixin named after the module
* Pass a `$custom` argument with a default value of an empty Sass map (`()`)
* Use the `config()` function to merge default config values with `$custom`
    * Assign the result to any variable, e.g `$config`
* Use the `this()` function to retreive configuration values

```scss
@mixin header($custom: ()) {
  $config: config((
    'bg-color': black,
    'top-spacing': 50px
  ), $custom);

  @include module('header') {
    display: block;
    background-color: this('bg-color');
    margin-top: this('top-spacing');
  }
}
```

> Custom values are passed when including the module

```sass
@include header((
  'bg-color': blue,
  'top': 30px
));
```

__Protip:__ as [cosmetic CSS can be applied through configuration properties](#pass-custom-css-to-modules), the result of the above code can also be achieved with:

```scss
@mixin header($custom: ()) {
  $config: config((
    'background-color': black,
    'margin-top': 50px
  ), $custom);

  @include module('header') {
    display: block;
  }
}
```

```sass
@include header((
  'background-color': blue,
  'margin-top': 30px
));
```

### JavaScript/JSON Configuration

Please see the [Javascript Configuration](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration) page.

### Pass Custom CSS to Modules/Components

> For these examples [JSON will be used for configuration](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration), but the features work however you are handling module configuration (Sass/JavaScript/JSON)

#### Pass Custom CSS to Modules

CSS can be passed straight to modules and components through configuration, allowing you to keep your module's source code free from any trivial CSS styles. Module configuration properties are tested against a [list of known CSS properties](https://github.com/One-Nexus/Cell/blob/master/src/utilities/_css-properties.scss), and if a match is found, the option is treated as a CSS property.

###### How It Works

Internally, Cell mixins look for a `$config` variable. By ensuring that the module's configuration Sass map is always attached to `$config`, then the following features will work. This can be done manually, or if importing JSON files into your module's Sass file, the JSON object will be converted to a Sass map and assigned to a variable named after the name of the file that was imported (e.g importing `config.json` would create a `$config` variable - [learn more](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration#json)), so configuration in JSON should existing within a `config.json` file.

###### config.json

```json
{
  "name": "button",
  "letter-spacing": "-1px",
  "text-transform": "uppercase"
}
```

###### styles.scss

```scss
@import 'config.json';

// as we are demonstrating outputting CSS from configuration,
// we won't pass anything to the `module` mixin
@include module;
```

###### CSS Output

```css
.button, [class*="button--"] {
  letter-spacing: -1px;
  text-transform: uppercase;
}
```

#### Pass Custom CSS to Components

There are three ways to pass CSS to a component using configuration. The first way is by preprending the key of your property with the component glue (default is '__'):

###### config.json

```json
{
  "name": "button",
  "__wrapper": {
    "overflow": "hidden",
    "margin-bottom": "10px"
  }
}
```

###### styles.scss

```scss
@import 'config.json';

// as we are demonstrating outputting CSS from configuration,
// we won't pass anything to the `module` mixin
@include module;
```

###### CSS Output

```css
.button__wrapper, [class*="button__wrapper--"] {
  overflow: hidden;
  margin-bottom: 10px;
}
```

The second way is similar to the first except instead of `__componentName` you would do `component(componentName)`:

###### config.json

```json
{
  "name": "button",
  "component(wrapper)": {
    "overflow": "hidden",
    "margin-bottom": "10px"
  }
}
```

The third and final way involves simply passing just the name of your component, which is safe so long as your component name doesn't conflict with any other key words in the same configuration:

###### config.json

```json
{
  "name": "button",
  "wrapper": {
    "overflow": "hidden",
    "margin-bottom": "10px"
  }
}
```

#### Pass Custom CSS to Modifiers

Pass CSS to a modifier by prepending the key of the property with the modifier glue (default is '--'):

###### config.json

```json
{
  "name": "button",
  "--foo": {
    "text-transform": "uppercase"
  }
}
```

###### styles.scss

```scss
@import 'config.json';

// as we are demonstrating outputting CSS from configuration,
// we won't pass anything to the `module` mixin
@include module;
```

###### CSS Output

```css
[class*='button--'][class*='--foo'] {
  text-transform: uppercase;
}
```

Alternatively instead of `--modifierName` you can do `modifier(modifierName)`:

###### config.json

```json
{
  "name": "button",
  "modifier(foo)": {
    "text-transform": "uppercase"
  }
}
```

Alternatively, you can instead use `is-{modifierName}`:

###### config.json

```json
{
  "name": "button",
  "is-foo": {
    "text-transform": "uppercase"
  }
}
```

You can target modules and components to an infinite depth:

###### config.json

```json
{
  "name": "button",
  "__foo": {
    "content": "alpha",
    "--bar": {
      "content": "beta",
      "--baz": {
        "content": "gamma",
        "__fizz": {
          "content": "delta"
        }
      }
    }
  }
}
```

###### styles.scss

```scss
@import 'config.json';

@include module {
  ...
};
```

###### CSS Output

```css
.button, [class*="button--"] {
  ...
}
.button__foo, [class*='button__foo--'] {
  content: 'alpha';
}
[class*='button__foo--'][class*='--bar'] {
  content: 'beta';
}
[class*='button__foo--'][class*='--bar'][class*='--baz'] {
  content: 'gamma';
}
[class*='button__foo--'][class*='--bar'][class*='--baz'] .button__foo__fizz,
[class*='button__foo--'][class*='--bar'][class*='--baz'] [class*='button__foo__fizz--'] {
  content: 'delta';
}
```

### Configuration Keywords

Certain keywords unlock special behaviour for configuration. 

* [Name](#name)
* [Hover](#hover)
* [Active](#active)

#### Name

By passing a value to the `name` property, you do not need to pass a parameter to the `module` mixin (the value set by `name` will be used instead) ([learn more](https://github.com/One-Nexus/Cell/wiki/Module()#modules)).

###### config.json

```js
{
  "name": "button",
  ...
}
```

###### styles.scss

Before:

```scss
@include module('button') {
    ...
}
```

After:

```scss
@import 'config.json';

@include module {
  ...
}
```

#### Hover

Apply CSS to the `hovered` state of a module/component by passing CSS keys and values to the `:hover` option:

###### config.json

```json
{
  "name": "button",
  ":hover": {
    "background": "blue"
  }
}
```

###### styles.scss

```scss
@import 'config.json';

@include module {
  ...
}
```

###### CSS Output

```css
.button, [class*="button--"] {
  ...
}
.button:hover, [class*="button--"]:hover {
  background: blue;
}
```

#### Active

Apply CSS to a module/component when a modifier of `active` is present:

```html
<div class="button--active">Active Button</div>
```

###### config.json

```json
{
  "name": "button",
  "active": {
    "background": "blue"
  }
}
```

###### styles.scss

```scss
@import 'config.json';

@include module {
  ...
}
```

###### CSS Output

```css
.button, [class*="button--"] {
  ...
}
[class*="button--"][class*="--active"] {
  background: blue;
}
```

### Custom Property

Naturally you can add any key:value pair you like and use it however you want in your module.

###### config.json

```js
{
  "myProp": "hello",
  ...
}
```

###### style.scss

```scss
@import 'config.json';

@include module('button') {
  @if this('myProp') == 'hello' {
    // add some styles
  }
}
```