In BEM, what Synergy refers to as a *Module* is known as a "Block", and what's referred to as a *Component* in Synergy is referred to as an "Element" in BEM, and they both have modifiers. Thus, Cell can be used for projects that use BEM.

### Update Element/Modifier Glue

To globally change the Cell/Synergy component/modifier glue ro reflect BEM element/modifiers, pass the `$component-glue`  and `$modifier-glue` variables before including your modules:

```scss
// Set custom glue ro reflect BEM convention
$component-glue: '__';
$modifier-glue: '--';

// Import Synergy
@import "path/to/synergy";

// Your modules
...
```

### Alias The Synergy Mixins

The final step is to update the Synergy Module/Component mixins to reflect the BEM Block/Element convention:

```scss
// Set custom glue ro reflect BEM convention
$component-glue: '__';
$modifier-glue: '--';

// Import Synergy
@import "path/to/synergy";

// Alias the Synergy mixins
@mixin block($args...) {
    @include module($args...);
}
@mixin element($args...) {
    @include component($args...);
}

// Your modules
...
```

### Example/Usage

Given the following markup for a BEM accordion with an active panel component:

```html
<div class="accordion">
    <div class="accordion__panel">
        <div class="accordion__title">foo</div>
        <div class="accordion__content">bar</div>
    </div>
    <div class="accordion__panel accordion__panel--active">
        <div class="accordion__title">fizz</div>
        <div class="accordion__content">buzz</div>
    </div>
</div>
```

...with the above BEM setup done, you can use Cell to style the above accordion like so:

```scss
@include block('accordion') {
    @include element('panel') {
        ...

        @include modifier('active') {
            @include element('content') {
                display: block;
                ...
            }
        }
    }

    @include element('title') {
        ...
    }

    @include element('content') {
        display: none;
        ...
    }
}
```

...or like so:

```sass
@include block('accordion', (
    'element(panel)': (
        'modifier(active)': (
            'element(content)': (
                display: block,
                ...
            )
        )
    ),

    'element(title)': (
        ...
    ),

    'element(content)': (
        display: none,
        ...
    )
));
```

...and even:


```sass
@include module('accordion', (
    __panel: (
        --active: (
            __content: (
                display: block,
                ...
            )
        )
    ),

    __title: (
        ...
    ),

    __content: (
        display: none,
        ...
    )
));
```