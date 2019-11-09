Theming is a generalised concept in web development. When using Cell, we might consider using a theme if we need to:

* Share common properties between different modules
* Change entire project look and feel on the fly by switching themes
* Style individual modules

Cell doesn't like to make too many assumptions about how your theme may ultimately exist; for example whether you are using React awith a theme provider, or whether you simply have a static JSON file, Cell's goal is to let you use your existing theme(s) to style your Cell modules.

## Style individual modules

Thanks to the [Cell Query Draft (CQD)](#TODO), you can write to CSS from configuration. This means we can store CQD configuration within a theme, and [merge it into a module's configuration later](#TODO).

In order to do this, your theme should have a `modules` property which stores your modules' _CQD_ configuration (as well as any normal configuration for your module(s)):

###### Sass Theme

```scss
$theme: (
  'modules': (
    'myModule': (
      'someProperty': true,
      'font-family': 'Comic Sans MS',
      'padding': 20px
      ...
    ),
    'anotherModule': (
      ...
    )
  )
);
```

###### JavaScript Theme

```js
export default (theme) => ({
  'modules': {
    'myModule': {
      'someProperty': true,
      'font-family': 'Comic Sans MS',
      'padding': '20px'
      ...
    },
    'anotherModule': {
      ...
    }
  }
})
```

Thanks to the [Cell Query Draft (CQD)](#TODO), when the above theme is applied it would write the following to CSS:

```css
.myModule, [class*="myModule--"] {
  font-family: 'Comic Sans MS';
  padding: 20px
}
```

> It's important to only include [cosmetic CSS properties](#TODO) in themes; manipulating layout properties with themes breaks theme semantics

## Sass Themes

> It's possible (and encouraged) to [use JavaScript for theming](#TODO) instead

As Cell is a Sass library, the easiest (but least practical) way for a theme to exist is as a [Sass map](https://sass-lang.com/documentation/values/maps).

###### Theme

```scss
$theme: (
  'colors': (
    'primary': red,
    'secondary': blue
  ),
  'sizes': (
    'small': 12px,
    'large': 21px
  ),
  'modules': {
    'myModule': {
      'font-family': 'Comic Sans MS'
    }
  }
);
```

###### Module

```scss
// Default module configuration
$default: (
  'name': 'myModule',
  'color': theme('colors', 'primary') // `theme()` utility is used to get theme values
  ...
);

// Custom module configuration from theme using `theme()` utility
$custom: theme('modules', 'myModule');

// Merge $default and $custom using `config()` utility
$config: config($default, $custom);

// Create module styles
@include module {
  ...
}
```

> See the [`theme()`](#TODO) and [`config()`](#TODO) utility functions for more information

### Dynamically Evaluating Properties/Accessing Theme Values From Within Theme

Sometimes you may wish to access theme values within the theme itself, as in the below example:

> Note: This will **not** work

```scss
$theme: (
  'colors': (
    'primary': red,
    'secondary': blue
  ),
  'modules': (
    'myModule': (
      'color': theme('colors', 'secondary')
    )
  )
);
```

> See the [`theme()`](#TODO) utility function for more information

This will unfortunatly error as `undefined variable: $theme`. It's possible to achieve this by dynamically evaluating properties later on. So we can pass a reference to the `theme` function along with our desired arguments, and have Cell evaluate it later when it's needed:

```scss
$theme: (
  'colors': (
    'primary': red,
    'secondary': blue
  ),
  'modules': (
    'myModule': (
      'color': ('theme', ('colors', 'secondary'))
    )
  )
);
```

When the above `myModule` map is inevitably [passed to the `config()` utility](#TODO), the `('theme', ('colors', 'secondary'))` value will be treated as a function and executed like so:

* The first item in the list (if it is a string and a function exists with the same name) will be passed to a [`get-function()`](https://sass-lang.com/documentation/modules/meta#get-function) call
* This in turn will be passed as the first argument of a [`call()`](https://sass-lang.com/documentation/modules/meta#call) call
* The second item in the list (if it too is also a list) will be spread as the subsequent arguments to the `call()` call

```scss
'color': call(get-function('theme'), 'colors', 'secondary')
```

> This works with any Sass function, not just `theme()`

## JavaScript/JSON Themes

@TODO