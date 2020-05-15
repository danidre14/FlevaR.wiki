# Creating A Prefab

Prefabs are the main manipulative flobtives in FlevaR. Similar to Flash Movieclips, Prefabs are pre-configured/pre-fabricated game objects. They are defined once and reusable in whatever scenes necessary. The creation process is similar to scenes.

To create a prefab, we call `flevar.createPrefab(name, init, options)`:

```js
flevar.createPrefab("first_prefab", function() {});
```
-----
All [flobtive](Docs-Conventions#Flobtive) **names** must be unique.

> *See [documentation](Docs-Conventions#Naming) for detailed naming conventions.*

The **init** function defines the functionality of the prefab, triggered on scene load. The **init** function sends the **Prefab Flobtive** as it's first parameter, which can also be accessed with the `this` command, when not using arrow functions:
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