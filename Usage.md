# How to start

Hi, I bet you have a computer, an Internet connexion and some basics development skills.

If I'm right and you have no idea where to start, this page is made for you.

## Presentation

This project is a Javascript drawing library. It allow you to easily draw on a web page with very little knowledge.

All you need to know is the [Object-Oriented Programming](https://www.wikiwand.com/en/Object-oriented_programming) (OOP). In the case this confuse you as well, but you want to learn, I can mentor you on [CodeMentor](https://www.codementor.io/guillaumemartigny).

## Installation

In order to use Pencil.js, you need to request it. There's two available options:
 * Add it to your page with a `<script>` tag (via a CDN)
   * pros: easy to set up
   * cons: heavier, rely on a host, use namespace
 * Use NPM 
   * pros: modularity
   * cons: rely on a bundler

### CDN

This is the easiest way recommended for small project. Just add a `<script>` tag right before the closing `</body>` tag.
You can choose between two host according to you preferences (or just pick one randomly).

```html
	<!-- ... -->

	<script src="https://unpkg.com/pencil.js"></script>
	<!-- or -->
	<script src="https://cdn.jsdelivr.net/npm/pencil.js"></script>
	
	<script>
		// Your code goes here !
	</script>
</body>
```

### NPM

A bit more trickier, but give more options and freedom. For it, you need to have [Node.js](https://nodejs.org) installed on you machine. Node comes with [NPM](https://www.npmjs.com/) which is a package manager which allow you to download Pencil.js.

In your project directory, execute the command:

    npm install pencil.js

You should now have it under a `node_modules` directory. Therefore, you can use the library in your code using the import ES6 syntax.

```js
import Pencil from "pencil.js";

// Your code goes here !
```

You then need to bundle it to use it on front-end. The easiest solution today is [Webpack](https://webpack.js.org/).