# Initializing

After [including the engine](Guide-Getting-Started), we have to initialize it. For that, we need a container to hold the canvas.

To begin, we create a `div` element and give it an **id** of your choice:
```html
<body>
    <div id="flevaRContainer"></div>
</body>
```

Next, we initialize the engine in our JavaScript file:

```js
const flevaRContainerElement = document.getElementById("flevaRContainer");
const flevar = new FlevaR(flevaRContainerElement);
```
**FlevaR** accepts an element as it's first parameter, which is the container we created in our `html`, with the **id** of "flevaRContainer".

## Additional Options
The second parameter can contain extra options, such as the `width` and `height` of the flevar game:
```js
const flevar = new FlevaR(document.getElementById("flevaRContainer"), { width: 500, height: 450 });
```
> Note: By default, flevar games are 600 * 500 pixels, and cannot be smaller than 400 * 400 pixels.

-----
Now that we've initialized our game, let's [create our first scene](Guide-Create-Scene)!