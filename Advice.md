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

## Drawing options

Many options are available and can be change on the fly. Here's a non exhaustive list:
 - Container:
   - opacity
   - rotation
   - zIndex
 - Component:
   - fill
   - stroke
   - cursor
 - Text
   - font
   - align
   - bold
   - italic

