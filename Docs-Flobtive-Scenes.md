# Scenes

## Properties

Property | Description | Details
--: | --- | --:
**name** | The scene's name.
**state** | An object for storing custom attributes / property values that belongs to that flobtive. <br /> When the state object changes, a re-appearance is triggered. | Cannot be inherited from other flobtives.
**type** | The flobtive's description type. | **readonly**

## Method Summary

Method | Description
--: | ---
**addPrefab** | Adds a copy of the prefab flevaclip specified to the scene's heirarchy.
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the scene's heirarchy.
**addTextField** | Adds a copy of the textfield flevaclip specified to the scene's heirarchy.
**[changeState()](#changestatekey-value)** | Modifies the scene's state by creating or replacing the attribute specified. <br/> Triggers a re-appearance.
**setAppearance()** | Sets the appearance function of the scene, modifiable by state.
**setState()** | Merges the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.
**useState()** | Overwrites the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.

## Methods

### `addScript(script)`
Adds a copy of the specified script to the scene's heirarchy.

#### Parameters
- script
  - Types: `string` | `Script` | `function`
     - `string`: A label to identify the name of a script existing in the engine's library.
     - `Script`: A reference to an existing script in the engine's library.
     - `function`: A custom function to act directly upon the scene.
  - The script is then bound to the scene, and executed in every game loop for the life-cycle of the scene.

#### Example
Assuming the script is originally created:
```js
/* Within flevar's onload */

// create function to turn into script
const myFunction = function() {
    flevar.trace("Hello World!");
}

// create script and add to flevar's library
flevar.createScript("my_script", myFunction);
```

Adding a script by its label:
```js
/* within scene's onload */

// add script to scene from library with label "my_script"
scene.addScript("my_script");
```

Adding a script by its reference:
```js
/* within scene's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");

// add script to scene from its reference
scene.addScript(myScript);
```

Adding a script using a function:
```js
/* within scene's onload */

// add script to scene from function created earlier
scene.addScript(myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `changeState(key, value)`
Modifies the scene's state by creating or replacing the attribute specified. Triggers a re-appearance.

#### Parameters
- key
  - Type: `string`
  - The name of the state attribute being modified.
- value
  - Type: `any`
  - The value of the state attribute being modified.

#### Example
Assuming the state was previously set, and already has attributes:
```js
/* within scene's onload */

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* within scene's onload */

// modify `baz` attribute
scene.changeState("baz", 8);

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* within scene's onload */

// create `hue` attribute
scene.changeState("hue", "#e44d26");

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

\**(Working Draft)*