# Initializing

After [including the engine](Guide-Getting-Started), we have to initialize it. For that, we need a container to hold our application.

To begin, we create a `div` element and give it an **id** of your choice:
```html
<body>
    <div id="flevarContainer"></div>
</body>
```

Next, we initialize the engine in our JavaScript file:

```js
const flevarContainerElement = document.getElementById("flevarContainer");
const flevar = new FlevaR(flevarContainerElement);
```

If using modules, you first need to import **FlevaR**:
```js
const Flevar = require("flevar");
// OR
import Flevar from "flevar";
```

**FlevaR** accepts an element as it's first parameter, which is the container we created in our `html`, with the **id** of "flevarContainer".

## Additional Options
The second parameter can contain extra options, such as the `width` and `height` of the flevar application:
```js
const flevar = new FlevaR(document.getElementById("flevarContainer"), { width: 500, height: 450 });
```
> Note: By default, flevar games are 600 * 500 pixels, and cannot be smaller than 400 * 400 pixels.

-----
Now that we've initialized our application, let's [create our first scene](Guide-Create-Scene)!