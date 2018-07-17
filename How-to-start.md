# How to start ?

You should now have Pencil.js installed and ready to go, but unsure what to do.

## Scene

First thing you need is a Scene. It holds everything and do all the rendering.

```js
const scene = new Pencil.Scene();
```

Easy as that.

## Shapes

It's equally easy to declare a new shape.

```js
const x = 100;
const y = 200;
const radius = 50;
const triangle = new Pencil.Triangle([x, y], radius);
```

## Render

Last steps are adding the triangle into the scene and render the scene.

```js
scene.add(triangle);
scene.render();
```

You should now see a black triangle in the top-left corner of you page.

Here's the full script with a few shortcuts:

```js
const scene = new Pencil.Scene();

scene.add(new Pencil.Triangle([100, 200], 50)).render();
```

Yes, two lines of code. It shows you how much work Pencil.js alleviate for you.
