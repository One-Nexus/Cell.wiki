If you intend to use JSON configuration for your Cell components, you will also need to configure your Sass compiler to use [node-sass-json-importer](https://www.npmjs.com/package/node-sass-json-importer) if you are using Node-Sass, or [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) if you are using Ruby Sass:

## Node-Sass

```
npm install --save-dev node-sass-json-importer
```

### CLI

```
node-sass /PATH/TO/app.scss --importer=node_modules/node-sass-json-importer/dist/node-sass-json-importer.js
```

### Webpack

```
{
    test: /\.scss$/,
    use: [
        {
            loader: 'sass-loader', 
            options: {
                importer: require('node-sass-json-importer')
            }
        }
    ]
}
```

## Ruby Sass

```
gem install sass-json-vars
```

### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

### Grunt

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

### Gulp

```js
gulp.task('sass', function () {
   return gulp.src('/PATH/TO/app.scss ')
       .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
       .pipe(gulp.dest('./css'));
});
```