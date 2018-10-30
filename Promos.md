# Survey of Production Implementations

A **Promo** is a snippet of content which links to a full piece of content elsewhere on the BBC site or app.

Documented here: <https://www.bbc.co.uk/gel/guidelines/promos>

These are examples of Promos we've observed in the wild.

## BBC Three

Seen here: <https://www.bbc.co.uk/bbcthree#best-of-grid-header>

### Looks like

![screenshot of BBC three cards](https://www.dropbox.com/s/sjwhf6ydvhb9xy2/bbcthree.jpg?raw=1)

### HTML outline (generalised)

```html
<div>
    <h2>
    <ul>
        <li>
            <a>
                <img>
                <h3>
            </a>
        </li>
        <li>
            ...
        </li>
        <li>
            ...
        </li>
    </ul>
</div>
```
† _note: no `alt` attribute found on `img` element_

## iPlayer Episode

Seen here: <https://www.bbc.co.uk/iplayer/episode/p06mns2n/believer>

### Looks like

![screenshot of promo cards on iPlayer](https://www.dropbox.com/s/s1d7yo34i8q37ld/iplayer.jpg?raw=1)

### HTML outline (generalised)

```html
<div>
    <h2>
    <ul>
        <li>
            <a>
                <img alt="">
                <h3>
                <h4>
            </a>
        </li>
        <li>
            ...
        </li>
        <li>
            ...
        </li>
        <li>
            ...
        </li>
    </ul>
</div>
```

## Bitesize

Seen here: <https://www.bbc.com/bitesize>

### Looks like

![screenshot of promo cards on Bitesize](https://www.dropbox.com/s/zqfpm6lbwi2jkre/bitesize.jpg?raw=1)

### HTML outline (generalised)

```html
<div>
    <h2>
    <div>
        <div>
            <a>
                <img alt="The super-hard Solar System quiz">
                <h2>
                <p>
                <h5>
            </a>
        </div>
        <div>
            ...
        </div>
    </div>
</div>
```

† _note: text of `alt` attribute duplicates text found in sibling `h2` element_

## BBC Academy

Seen here: <https://www.bbc.co.uk/academy>

### Looks like

![screen shot of BBC Academy homepage promos](https://www.dropbox.com/s/in11fth2rk3akxp/academy.jpg?raw=1)

### HTML outline (generalised)

```html
<section>
    <h2>
    <div>
        <div>
            <a>
                <figure>
                    <img alt="">
                </figure>
                <h3>
                <p>
            </a>
            <span>
        </div>
        <div>
            ...
        </div>
        <div>
            ...
        </div>
    </div>
</section>
```

## BBC Persian

Seen here: <http://www.bbc.com/persian>

### Looks like

[[/images/promos/example-bbcpersian2.png|screen shot of promos on BBc Persian News]]

### Without JS

[[/images/promos/example-bbcpersian2-nojs.png|screen shot of promos on BBc Persian News without JS]]

### HTML outline (generalised)

```html
<div>
    <h2>
    <div>
        <div>
            <img alt="اربعین">
        </div>
        <div>
            <a>
                <h3>اربعین؛ هزینه های سیاسی و اجتماعی</h3>
            </a>
            <p>
                ...
            </p>
            <div>
                <ul>
                    <li>...</li>
                </ul>
            </div>
        </div>
    </div>
    <div>
        ...
    </div>
    <div>
        ...
    </div>
</div>
```

† _note: the anchor is only wrapping the `H3` in the source code, but JS is used to apply it to the entire parent `DIV` in the browser_