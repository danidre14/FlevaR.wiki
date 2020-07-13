# Conventions
All common/standard ways of developing with **FlevaR**, and general definitions of **FlevaR** terminologies.

## Contents:
- [Flobtive](#flobtive)
- [Modules](#modules)
- [Naming](#naming)
- [_root](#root)
- [Lifecycle](#lifecycle)

## Flobtive
Flobtives are the built-in object types, native to FlevaR. Such flobtives include [Prefabs](Docs-Flobtive-Prefabs), TextFields, Scripts, [Scenes](Docs-Flobtive-Scenes), Sprites, SpriteSheets, Graphics, Paintings, Sounds.

## Modules
FlevaR Modules are top-level classes whose properties and methods are accessible upon Engine Initializing.

## Naming
All flobtives must be named with the following rules:
- Flobtive names can **only** have letters `(A-Za-z)`, numbers `(0-9)` and/or underscore `(_)`
- Flobtive names can only begin with **letters** or **underscore**.
- Flobtive of the same type must have unique names. *(i.e. Two prefabs cannot have the same name, but a scene and a prefab may have the same name)*

## _root
A reference to the main [lifecycle](#lifecycle) of the application. `_root` is used to invoke methods on the stage or to retrieve and set the stage’s properties.

### Order Priority
- **FlevaClips**
- **Stage Properties**
- **Stage Methods**

### Example
Assuming `const _root = flevar._root;`:
```js
/* within a script added to engine */
// Attach a prefab to the stage
_root.attachPrefab("my_prefab", { _x: 45, _y: 60, instanceName: "attachedFlevaClip" });

// Change the stage's color to blue
_root._color = "blue";
```

The `_root` property also provides access to a flevaclip with an instanceName, in absolute terms:

```js
// trace prefab's properties
flevar.trace(_root.attachedFlevaClip._x);

// > 45

flevar.trace(_root.attachedFlevaClip._y);

// > 60
```
Due to [order priority](#order-priority), giving flevaclips instanceNames that conflict with stage properties/methods causes the _root accessor to reference the flevaclips instead.
Assuming a flevaclip on stage has `instanceName: "_color"`:
```js
/* within a scene's onload */

// add flevaclip to scene
scene.addPrefab("my_prefab", { _x: 150, instanceName: "_color" });

// attempt changing stage's color to blue
_root._color = "blue"; // <-- silently fails

// trace _color property in _root
flevar.trace(_root._color);

// > [type Prefab]
```

## Lifecycle

Refers to the main timeline of the application.

A scene's lifecycle starts from the moment it's loaded onto the stage, to the moment it's unloaded. Anything added to that scene is a part of it's lifecycle when that scene is being used.

A flevaclip's lifecycle starts from the moment it's loaded onto the stage, to the moment it's unloaded. i.e. When a scene loads a flevaclip or it is attached to stage, its lifecycle begins; when the scene changes and unloads the flevaclip or it is removed from stage, its lifecycle ends.