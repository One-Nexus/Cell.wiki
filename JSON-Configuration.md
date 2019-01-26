If you intend to use JSON configuration for your Cell components, you will also need to configure your Sass compiler to use [sass-json-importer](https://github.com/One-Nexus/sass-json-importer) if you are using Node-Sass, or [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) if you are using Ruby Sass.

* [Setup](#setup)
* [Usage](#usage)

## Setup

### Node-Sass

> Cell comes with `@onenexus/sass-json-importer` as a dependency so does not need to be manually installed

#### Webpack

###### ES6 Imports

```js
import SassJSONImporter from '@onenexus/sass-json-importer';
```

###### CommonJS

```js
const SassJSONImporter = require('@onenexus/sass-json-importer');
```

###### Configuration

```js
{
    test: /\.scss$/,
    use: [
        {
            loader: 'sass-loader', 
            options: {
                importer: [SassJSONImporter]
            }
        }
    ]
}
```

#### CLI

> In Node.js projects with Node-Sass and Cell installed, no setup is needed if you generate your CSS using the `node-sass` CLI command

```
node-sass /PATH/TO/app.scss --importer=node_modules/@onenexus/sass-json-importer/dist/sass-json-importer.js
```

### Ruby Sass

```
gem install sass-json-vars
```

#### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

#### Grunt

```js
sass: {
    dist: {
        options: {
            require: 'sass-json-vars'
        },
        files: {...}
    }
}
```

#### Gulp

```js
gulp.task('sass', function () {
   return gulp.src('/PATH/TO/app.scss ')
       .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
       .pipe(gulp.dest('./css'));
});
```

## Usage

Once your Sass compiler has been setup to use `Sass-JSON-Importer`, you can begin to import JSON files in your `.scss` files.

> See the [Sass-JSON-Importer Wiki](https://github.com/One-Nexus/sass-json-importer/wiki) for documentation

It's important to note that upon importing a `.json` file into your `.scss` file, the top-level keys become available as variables:

###### /config.json

```js
{
    "foo": "red",
    "bar": {
        "qux": "10px"
    }
}
```

###### /styles.scss

```scss
@import 'config.json';

.fizz {
    color: $foo;
    height: map-get($bar, 'qux');
}
```

###### Output

```css
.fizz {
    color: red;
    height: 10px;
}
```

The best way to organise JSON configuration files for Synergy modules is to have a single top-level key named after your module which contains your module's configuration:

```js
{
    "accordion": {
        ...
    }
}
```

Upon importing this configuration file in the corresponding `styles.scss` file, the values would be accessible by calling the `$accordion` variable:

```scss
@import 'config.json'; // `$accordion` is now in-scope

@mixin accordion($custom: ()) {
    $config: config($accordion, $custom);

    @include module {
        ...
    }       
}
```

For more information on how to create a Synergy module using Cell and JSON configuration, see the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module) page.