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