# Frequently Ask Questions

<details><summary>Why positions keep giving weird results ?</summary>
<p>
The Position and Vector classes are mutable. Which mean that executing any operation on them modify the instance.

```js
const pos = new Position(10, 20);
console.log(pos); // => {x: 10, y: 20}
pos.add(300);
console.log(pos); // => {x: 310, y: 320}
```
</p>
</details>

---

<details><summary>Why performance are so low ?</summary>
<p>
Pencil.js is not built around being performant. We try to improuve over time, but we strongly believe that it's more important to provide a rigid and comprehensible syntaxe than display thousands of particules.

If you're looking for performance, we recommend you to take a look at [Processing](https://processing.org/).
</p>
</details>

---

<details><summary>Is it possible to do X ? Why can't I just Y ?</summary>
<p>
We really appreciate every feedback from our users. If you have any uncovered use-case, fill a request.

We promise that all tickets are considered, but can't assure you that every request is implemented.
</p>
</details>

---

<details><summary>I found Pencil.js amazing, can I help you ?</summary>
<p>
First of all, thank a lot !

Pencil.js is an Open-Source project and we abide to the Open spirit. Anyone can [contribute](../blob/master/contributing.md) or fork our code for any use.
</p>
</details>

---