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
**[setState()](#setstatestate)** | Merges the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.
**[useState()](#usestatestate)** | Overwrites the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.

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
/* Within engine's onload */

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

### `setState(state)`
Merges the scene's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

#### Parameters
- state
  - Types: `object` | `function` | `Script`
    - `object`: The new state object by which to merge.
    - `function`: The new state function which is evaluated, and the returned object merged.
    - `Script`: The script reference which is evaluated, and the returned object merged.

#### Notes
- FlevaR's setState works similar to React's setState:
  - `object`s passed are merged with the state object.
  - `function`s or `Script`s passed are evaluated with a copy of the flobtive's state passed as its first parameter. The returned object is then merged with the state object.
- A re-appearance is only triggered when the values of state have changed. i.e. If setState passes values that all already exist in the flobtive's state, no re-appearance is triggered.

#### Example
Assuming `const trace = flevar.trace;`, and `const utils = flevar.utils;`.

Using `setState` with an `object`:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { }

// modify the state
scene.setState({ name: "Bob", currency: 200 });

// trace the state value
trace(scene.state);

// > { name: "Bob", currency: 200 }
```

Assuming scene's state is as modified above.

Using `setState` with a `function`:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { name: "Bob", currency: 200 }

// modify the state
scene.setState(function(stateCopy) {
  // create a new state object intended to modify scene's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of scene's state, so as to not alter it mistakenly
  for(const attributeName of Object.keys(stateCopy)) {
    // check if attribute is a number
    if(utils.isNumber(stateCopy[attributeName])) {
      // double the number value in the newState object
      newState[attributeName] = stateCopy[attributeName] * 2;
    }
  }

  // trace the newState value
  trace(newState);

  // > { color: "red", number: 24, currency: 400 }

  // return the newState object to be merged with the scene's state
  return newState;
});

// trace the state value
trace(scene.state);

// > { name: "Bob", currency: 400, color: "red", number: 24 }
```

Assuming a script has been created:
```js
/* Within engine's onload */

flevar.createScript("stateFunc", function(stateCopy) {
  return { message: "Hello World!" };
});
```

Using `setState` with `Script` reference:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { }

// modify the state
scene.setState(flevar.getScript("stateFunc"));

// trace the state value
trace(scene.state);

// > { message: "Hello World!" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `useState(state)`
Overwrites the scene's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

#### Parameters
- state
  - Types: `object` | `function` | `Script`
    - `object`: The new state object by which to use.
    - `function`: The new state function which is evaluated, and the returned object used.
    - `Script`: The script reference which is evaluated, and the returned object used.

#### Notes
- FlevaR's useState works similar to React's useState:
  - `object`s passed are used as the new state object.
  - `function`s or `Script`s passed are evaluated with a copy of the flobtive's state passed as its first parameter. The returned object is then used as the new the state object.
- A re-appearance is always triggered with useState, since even if the overwritten object has the same attributes and values, the object is new.

#### Example
Assuming `const trace = flevar.trace;`, and `const utils = flevar.utils;`.

Using `useState` with an `object`:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { }

// modify the state
scene.useState({ name: "Bob", currency: 200 });

// trace the state value
trace(scene.state);

// > { name: "Bob", currency: 200 }
```

Assuming scene's state is as modified above.

Using `useState` with a `function`:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { name: "Bob", currency: 200 }

// modify the state
scene.useState(function(stateCopy) {
  // create a new state object intended to modify scene's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of scene's state, so as to not alter it mistakenly
  for(const attributeName of Object.keys(stateCopy)) {
    // check if attribute is a number
    if(utils.isNumber(stateCopy[attributeName])) {
      // double the number value in the newState object
      newState[attributeName] = stateCopy[attributeName] * 2;
    }
  }

  // trace the newState value
  trace(newState);

  // > { color: "red", number: 24, currency: 400 }

  // return the newState object to be used as the new scene's state
  return newState;
});

// trace the state value
trace(scene.state);

// > { color: "red", number: 24, currency: 400 }
```

Assuming a script has been created:
```js
/* Within engine's onload */

flevar.createScript("stateFunc", function(stateCopy) {
  return { message: "Hello World!" };
});
```

Using `useState` with `Script` reference:
```js
/* Within scene's onload */

// trace the state value
trace(scene.state);

// > { }

// modify the state
scene.useState(flevar.getScript("stateFunc"));

// trace the state value
trace(scene.state);

// > { message: "Hello World!" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

# \**(Working Draft)*