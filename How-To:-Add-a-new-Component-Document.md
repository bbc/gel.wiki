## Example walkthrough

For the sake of demonstrating the steps, this document assume you are adding a new document for an imaginary "MyComponent" page to the site.

## 1. Create the copy

The documentation source format is MarkDown. These files live in the `src/components/` folder.

```
$ touch src/components/mycomponent.md
  touch src/components/mycomponent.md
```

The format of any component MD file is like the following:

```
---
title: MyComponent
summary: Add a summary of MyComponent here.
version: 0
published: false
accessibility: false
linkback: http://www.bbc.co.uk/gel/guidelines/mycomponent
---

## Overview

Describe overview here.

## Recommended markup

Describe recommended markup here.

## Recommended layout

Describe recommended layout here.

## Recommended behaviour

Describe recommended behaviour here.

## Example implementation

::: alert Important
Example implementations are intended to demonstrate **what needs to be achieved** but not how to achieve it. To meet our recommendations your HTML semantics, layout and behaviour must conform to the example implementation. Your server-side and front-end frameworks will likely differ.
:::

<include src="components/demos/mycomponent.html">

<p><a class="gel-button gel-button--dark gel-long-primer-bold" href="../demos/mycomponent/" target="_new">Open in new window <svg class="gel-button__icon gel-icon gel-icon--text"><use xlink:href="/code-gel/static/images/gel-icons-core-set.svg#gel-icon-external-link" style="fill:undefined;"></use></svg></a></p>

## Related accessibility guidelines

List related accessibility guidelines here.

## Related research

Describe further research here.

### Further reading, elsewhere on the Web

[^1]: "Some cool research" by Some Person, <https://example.com/the/link/goes/here>
[^2]: "And so forth..." by And So On...
```

## 2. Create the demo

Demo files are formatted as HTML (with some optional YAML head matter allowed). These files live in the `src/components/demos/` folder.

```
$ touch src/components/demos/mycomponent.html
  touch src/components/demos/mycomponent.html
```

The format of any demo file is like the following:

```
---
title: MyComponent
---

<div>

  <h3>My Component</h3>

  <!-- put your awesome demo here -->

</div>
```

## 3. Add some SASS and JS

In the very likely event that your new component uses CSS and JS to do _its thing_, then you will need to hook a SASS file and a JS file into the build too. Note that the goal is to have _all_ components get their styles and behaviours compiled into shared files. As a result, the build script will output `static/css/gelui.css` and `static/js/gelui.js` at the end. The following steps will cause your new component's CSS and JS to be included in those files.

### Adding SASS

```
$ touch src/_includes/scss/components/_gel-mycomponent.scss
  touch src/_includes/scss/components/_gel-mycomponent.scss
```

You will add all your new component's SCSS to that file.

```
.gel-mycomponent {
    z-index: 42;
}
```

But that alone will not include it in the `gelui.css` output; for that you will need to add the following single line to the bottom of `src/_includes/scss/gelui.scss`.

```
@import "components/gel-mycomponent";
```

While you have that file open, notice all the libraries and other components that are included there. Any variables and mixins defined in any of those files will naturally be made available to your `src/_includes/scss/components/_gel-mycomponent.scss` code.

Now, when you next run the SASS-build step of the project, you will find all your new component's awesome CSS will be included in the `gelui.css` output file!

```
npm run sass
```