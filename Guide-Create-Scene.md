# Creating A Scene
Scenes are to FlevaR as frames are to Flash!

To create a scene, we call `flevar.createScene` and pass in a name and init function.
```js
flevar.createScene("first_scene", function() {});
```
All scene names must be unique. See [documentation](Docs-Naming-Conventions) for detailed naming conventions.