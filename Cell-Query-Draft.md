## Introduction

The Cell Query Draft (CQD) is an abstraction of Cell's mixins' behaviour in the form of plain keys and values, allowing them to be authorable in most programming languages as objects (or "maps" in Sass). 

This makes the CQD abstraction ideal to store in your [module's configuration](#TODO), where Cell can read the configuration and subsequently parse any CQD as CSS.

This gives you more flexibility and hence control over authoring the styles for your modules. The purpose **isn't** to simply allow you to author all of your styles as objects (such as JSON), as possible as it may be, but is rather to [allow you to abstract configurable CSS properties from your source code](#TODO). In short, if a CSS property is prone to changing for cosmetic purposes, it can be considered "configurable" and can be kept inside the module's configuration, instead of within the module's source code.

Consider the following example of a hypothetical `header` module:

```scss
@include module('header') {
  display: 'block';
  position: 'absolute';
  top: 0;
  width: 100%;
  background-color: #444444;
  height: 100px;
}
```

If we wanted to make the `background-color` and `height` properties configurable, we might think to do something like this, like many other UI frameworks:

```scss
$header-background: #444444 !default;
$header-height: 100px !default;

@include module('header') {
  display: 'block';
  position: 'absolute';
  top: 0;
  width: 100%;
  background-color: $header-background;
  height: $header-height;
}
```

...i.e extract the *values* away from the source code and into variables. This is good as it allows you to keep all configurable values in one place. Using [Cell's utilities](#TODO), the same thing could be achieved in a slightly different flavour:

```scss
$config: (
  'background-color': #444444,
  'height': 100px
);

@include module('header') {
  display: 'block';
  position: 'absolute';
  top: 0;
  width: 100%;
  background-color: this('background-color');
  height: this('height');
}
```

Cell can take this concept one step further; if a configuration key (e.g. `background-color`) just so happens to correspond to a valid CSS property, Cell will save you the trouble of having to hard-code that property into your souce code, leaving us with:

```scss
$config: (
  'background-color': #444444,
  'height': 100px
);

@include module('header') {
  display: 'block';
  position: 'absolute';
  top: 0;
  width: 100%;
}
```

This keeps the source code of your modules cleaner by housing only fundamental CSS properties that control the module's structure and functionality, abstracting any cosmetic CSS properties into configuration. The theory is that without a module's configuration you would still be left with a functioning interactive module that didn't "break" anything (i.e. no unwanted side effects). 

One of the biggest risks when changing a CSS codebase is unknown or unwanted side effects, and when you're changing properties like `display` and `position` (i.e _structural_/_layout_ properties), it's much easier to break things, which is why it makes sense to separate such properties.

Distinguising between CSS properties in these terms grants the power of changing the cosmetic look and feel of your project without writing any code, and with little to no risk of unwanted side effects.

> Check out the [CSS is Data](#TODO) article for more information on this concept

Combined with the CQD API, this allows you to style your modules like a superhero.

## The CQD API

See the following sections to learn how each Cell mixin can be represented as CQD:

* [Component Mixin](#TODO)
* [Is/Modifier Mixin](#TODO)
* [Context Mixin](#TODO)
* [Hover Mixin](#TODO)
* [Sub-Component Mixin](#TODO)
* [Complex Example](#TODO)

### Component Mixin

> See the [`Component()`](#TODO) page for more information on this mixin

The Component mixin is represented in CQD as:

```js
'{COMPONENT}': {
  ...
}
```

###### Alternatively

```js
'__{COMPONENT}': {
  ...
}
```

###### Alternatively

```js
'component({COMPONENT})': {
  ...
}
```

###### Equivalent Sass

```scss
@include component(#{COMPONENT}) {
  ...
}
```

#### Example

```scss
$config: (
  'name': 'myModule',
  'myComponent': (
    'color': red
  )
);

@include module {
  @include component('myComponent') {
    display: block;
  }
}
```

###### CSS Output

```css
.myModule__myComponent, [class*="myModule__myComponent--"] {
  color: red;
}

.myModule__myComponent, [class*="myModule__myComponent--"] {
  display: block;
}
```

### Is/Modifier Mixin

> See the [`Modifier()`](#TODO) page for more information on this mixin

The Modifier mixin is represented in CQD as:

```js
'is-{MODIFIER}': {
  ...
}
```

###### Alternatively

```js
'--{MODIFIER}': {
  ...
}
```

###### Alternatively

```js
'modifier({MODIFIER})': {
  ...
}
```

###### Equivalent Sass

```scss
@include is(#{MODIFIER}) {
  ...
}
```

#### Example

```scss
$config: (
  'name': 'myModule',
  'scale-amount': 0.75,
  'is-active': (
    'background': red
  )
);

@include module {
  transform: scale(this('scale-amount'));

  @include is('active') {
    transform: scale(1);
  }
}
```

###### CSS Output

```css
.myModule, [class*="myModule--"] {
  transform: scale(0.75);
}

[class*="myModule--"][class*="--active"] {
  background: red;
}

[class*="myModule--"][class*="--active"] {
  transform: scale(1);
}
```

### Context Mixin

> See the [`Context()`](#TODO) page for more information on this mixin

@TODO

### Hover Mixin

> See the [`Pseudo-State()`](#TODO) page for more information on this mixin

@TODO

### Sub-Component Mixin

> See the [`Component()`](#TODO) page for more information on this mixin

@TODO

### Complex Example

@TODO