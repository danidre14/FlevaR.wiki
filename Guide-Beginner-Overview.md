# Beginner Overview

## Required Knowledge
Things you should know before starting:
```
HTML, JavaScript
```

## Expected Learning
The beginner guide will give you an introduction to the following:
```
Scenes, Prefab, Sprites
```

## End Result
Here's an idea of what we will be creating in this section:

![first_application](https://i.imgur.com/CBnuSZN.png)

## Code Review
You can refer to this code while following the guide:
### index.html:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>First FlevaR Application</title>
    
    <!-- include our engine -->
    <script defer src="https://cdn.jsdelivr.net/gh/danidre14/FlevaR/dist/1/FlevaR.1.2.0.js"></script>

    <!-- include main application script -->
    <script defer src="main.js"></script>
</head>
<body>
    <!-- container for our application -->
    <div id="flevaRContainer"></div>
</body>
</html>
```

### main.js:
```js
const flevaRContainerElement = document.getElementById("flevaRContainer");
FlevaR(flevaRContainerElement, {}, async function onload(flevar) {
    const _root = flevar._root;

    await flevar.createSprite("first_sprite");

    flevar.createPrefab("first_prefab", function onload(prefab) {
        prefab._x = 50;
        prefab._y = 100;
        prefab.setAppearance(function (prefab) {
            prefab.useSprite("first_sprite");
        });
    });

    flevar.createScene("first_scene", function onload(scene) {
        scene.addPrefab("first_prefab");
    });

    flevar.useScene("first_scene");

    _root._color = "green";
});
```

-----

# [Get started](Guide-Getting-Started)