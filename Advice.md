# Useful advice

## Basic example

This code produce a black triangle at the center of the page.

```js
// Scenes are the main container of Pencil.js
const scene = new Scene();

const radius = 20;
// Triangle constructor
const triangle = new Triangle(scene.center, radius);

// Add the triangle to the scene and render it
scene.add(triangle).render();
```

Every Pencil.js class constructor are as follow:
 - A position (reference point of the instance)
 - Some specific parameters varying on each class
 - A drawing options object

## Position definition

Every times you need to define a position, you have 3 options:
 - Position class instance `new Position(x, y);`
 - Array of two items `[x, y]`
 - Object with optional x and y value `{x: x, y: y}`

## Events

All classes are event-emitter and event-listener. Therefore, you can easily trigger function to specific event on a component. Simply use the `on` function.

Events names are registered in enums within the corresponding class.

```js
const circle = new Circle();
circle.on(Circle.events.draw, () => console.log("I'm drawn"))
	.on(MouseEvent.events.click, () => console.log("I'm clicked"));
```

Events bubble, which mean that something happening to a child is also triggered to its parents. Sometimes, you could want to prevent this behavior. In those cases, add a third parameter at `true` to the `on` function.

```js
const scene = new Scene();
scene.on(Scene.events.draw, () => console.log("The scene is drawn"), true);
```

In this example, without the third parameter, the `log` callback would be called for each child of the scene and impair performances.