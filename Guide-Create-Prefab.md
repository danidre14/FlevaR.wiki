# Creating A Prefab

Prefabs are the main manipulative flobtives in FlevaR. Similar to Flash's MovieClips, Prefabs are pre-configured/pre-fabricated game objects. They are defined once and reusable in whatever scenes necessary. By default, prefabs have no appearance.

To create a prefab, we call `flevar.createPrefab(name, init, options)`:

```js
flevar.createPrefab("first_prefab", function() {});
```
-----
All [flobtive](Docs-Conventions#Flobtive) **names** must be unique to their flobtive.

> *See [documentation](Docs-Conventions#Naming) for detailed naming conventions.*

The **init** function defines the functionality of the prefab. It sends the **Prefab Flobtive** as it's first parameter, which can also be accessed with the `this` command, when not using arrow functions:

```js
flevar.createPrefab("first_prefab", function(prefab) {
    prefab._x = 50; // either
    this._y = 100; // or
});
```

**Options** is an optional parameter that can be used to directly set the prefab's properties:
```js
flevar.createPrefab("first_prefab", function() {}, { _x: 50, _y: 100 });
```
See [documentation](Docs-Prefab#Properties) for more prefab properties.

## Using a Prefab
To add a to our game prefab, we call `scene.addPrefab(name)` in a created scene:
```js
scene.addPrefab("first_prefab");
```

This loads the prefab and triggers its init function.

-----
Our prefab has been created...but, it has no appearance!

Before we try our game, there's one more thing to do. Let's [create our first sprite](Guide-Create-Sprite)!