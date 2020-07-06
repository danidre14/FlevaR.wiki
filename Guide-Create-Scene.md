# Creating A Scene
Scenes are to FlevaR what frames are to Flash!

To create a scene, we call `flevar.createScene(name, init)`:
```js
flevar.createScene("first_scene", function() {});
```
-----
All [flobtive](Docs-Conventions#Flobtive) **names** must be unique to their flobtive.

> *See [documentation](Docs-Conventions#Naming) for detailed naming conventions.*

**Init** functions define what flobtives exist within that scene, triggered on scene load. The **init** function passes the **Scene Flobtive** as it's first parameter, which can also be accessed with the `this` command, when not using arrow functions:
```js
flevar.createScene("first_scene", function(scene) {
    scene.addPrefab("first_prefab"); // either
    this.addPrefab("second_prefab"); // or
});
```
## Using Scene
To use a scene, we call `flevar.useScene(name)`:
```js
flevar.useScene("first_scene");
```

This triggers the init function and all the flobtives defined will be loaded.

-----
But, we won't see anything just yet. There're two more things to do first.

Let's [create our first prefab](Guide-Create-Prefab)!