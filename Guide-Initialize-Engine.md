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
const flevar = new FlevaR(document.getElementById("flevaRContainer"));
```
**FlevaR** accepts an element as it's first parameter, which is the container we created in our `html`, with the **id** of "flevaRContainer".

> Note: You can create a separate variable to store the container element, but since it would not be needed again in this guide, the inline call was used.