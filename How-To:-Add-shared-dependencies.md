# Adding shared CSS dependencies to Code GEL documentation

When building a new component documentation page, add a SCSS file to the following folder, for example:

```
src/_includes/scss/components/_gel-mynewcomponent.scss
```

All SCSS files in `src/_includes/scss/components` will then get compiled into a single CSS output file.

```
npm run sass && npm run build
```

The generated output can be included in a web page like so:

```html
<link rel="stylesheet" type="text/css" href="{{site.basedir}}static/css/gelui.css">
```

# Adding shared JS dependencies to Code GEL documentation

When building a new component documentation page, add a JS file to the following folder, for example:

```
src/_includes/js/components/_gel-mynewcomponent.js
```

All src JS files in `src/_includes/js/components` will then get compiled into a single JS output file.

```
npm run js && npm run build
```

The generated output can be included in a web page like so:

```html
<script type="text/javascript" src="{{site.basedir}}static/js/gelui.js"></script>
```