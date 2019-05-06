One of the most powerful aspects of Cell is the ability to configure modules. 

> Default values are defined in the module's `.scss` file

```scss
@mixin header($custom: ()) {
    $header: config((
        'bg-color': black,
        'top': 50px
    ), $custom);

    @include module('header') {
        display: block;
        background-color: this('bg-color');
        margin-top: this('top');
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
## Usage

* [Pass Custom CSS to Modules](#pass-custom-css-to-modules)
* [Pass Custom CSS to Components](#pass-custom-css-to-components)
* [Pass Custom CSS to Modifiers](#pass-custom-css-to-modifiers)
* [Configuration Keywords](#configuration-keywords)
* [Custom Property](#custom-property)

### Pass Custom CSS to Modules

CSS can be passed straight to modules, components and modifiers when including them, allowing you to keep your module's source code free from any trivial CSS styles. Module configuration properties are tested against a [list of known CSS properties](https://github.com/One-Nexus/Cell/blob/master/src/utilities/_css-properties.scss), and if a match is found, the option is treated as a CSS property.

```scss
@mixin button($custom: ()) {
    $button: config((
        'letter-spacing': -1px,
        'text-transform': uppercase
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    letter-spacing: -1px;
    text-transform: uppercase;
}
```

### Pass Custom CSS to Components

There are three ways to pass CSS to a component using configuration. The first way is by preprending the key of your property with the component glue (default is '_'):

```scss
@mixin button($custom: ()) {
    $button: config((
        '_wrapper': (
            'overflow': hidden,
            'margin-bottom': 10px
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
.button_wrapper, [class*="button_wrapper-"] {
    overflow: hidden;
    margin-bottom: 10px;
}
```

The second way is similar to the first except instead of `_componentName` you can do `component(componentName)`:

```scss
@mixin button($custom: ()) {
    $button: config((
        'component(wrapper)': (
            'overflow': hidden,
            'margin-bottom': 10px
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

The third and final way involves passing the same key (e.g. `_wrapper`) without the prepended glue:

```scss
@mixin button($custom: ()) {
    $button: config((
        'wrapper': (
            'overflow': hidden,
            'margin-bottom': 10px
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

The above styles will only be output if the source `buttons()` mixin includes the `wrapper` component:

```scss
@mixin buttons($custom: ()) {
    $buttons: config((
        // default config
    ), $custom);

    @include module {
        
        ...

        @include component('wrapper');

        // Or if you need to include default `wrapper` styles:
        @include component('wrapper') {
            display: block;
            ...
        }
    }
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
.button_wrapper, [class*="button_wrapper-"] {
    display: block;
    overflow: hidden;
    margin-bottom: 10px;
}
```

### Pass Custom CSS to Modifiers

Pass CSS to a modifier by prepending the key of the property with the modifier glue (default is '-'):

```scss
@mixin button($custom: ()) {
    $button: config((
        '-foo': (
            'text-transform': uppercase
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
[class*='button-'][class*='-foo'] {
    text-transform: uppercase;
}
```

You can target modules and components to an infinite depth:

```scss
@mixin button($custom: ()) {
    $button: config((
       '_foo': (
            'content': 'alpha',
            '-bar': (
                'content': 'beta',
                '-baz': (
                    'content': 'gamma',
                    '_fizz': (
                        "content": 'delta'
                    )
                )
            )
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
.button_foo, [class*='button_foo-'] {
    content: 'alpha';
}
[class*='button_foo-'][class*='-bar'] {
    content: 'beta';
}
[class*='button_foo-'][class*='-bar'][class*='-baz'] {
    content: 'gamma';
}
[class*='button_foo-'][class*='-bar'][class*='-baz'] .buttons_foo_fizz,
[class*='button_foo-'][class*='-bar'][class*='-baz'] [class*='button_foo_fizz-'] {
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

```scss
@mixin header($custom: ()) {
    $header: config((
        'name': 'header'
    ), $custom);

    @include module {
        ...
    }
}
```

#### Hover

Apply CSS to the `hovered` state of a module/component by passing CSS keys and values to the `:hover` option:

```scss
@mixin button($custom: ()) {
    $button: config((
        ':hover': (
            'background': blue
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
.button:hover, [class*="button-"]:hover {
    background: blue;
}
```

#### Active

Apply CSS to a module/component with an applied `active` modifier:

```html
<div class="button-active">Active Button</div>
```

```scss
@mixin button($custom: ()) {
    $button: config((
        'active': (
            'background': blue
        )
    ), $custom);

    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
[class*="button-"][class*="-active"] {
    background: blue;
}
```
### Custom Property

Naturally you can add any key:value pair you like and use it however you want in your module.

```scss
@mixin button($custom: ()) {
    $button: config((
        'myProp': 'hello'
    ), $custom);

    @include module('button') {
        @if this('myProp') == 'hello' {
            // add styles
        }
    }
}
```