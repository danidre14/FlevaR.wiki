# Scenes

## Properties

Property | Description | Details
--: | --- | --:
**name** | The scene's name.
**state** | An object for storing custom attributes / property values that belongs to that flobtive. <br/> When the state object changes, a re-appearance is triggered. | Cannot be inherited from other flobtives.
**type** | The flobtive's description type. | `readonly`

## Method Summary

Method | Description
--: | ---
**[addPrefab()](#addprefab)** | Adds a copy of the prefab flevaclip specified to the scene's heirarchy.
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the scene's heirarchy.
**[addTextfield()](#addtextfield)** | Adds a copy of the textfield flevaclip specified to the scene's heirarchy.
**[changeState()](#changestatekey-value)** | Modifies the scene's state by creating or replacing the attribute specified. <br/> Triggers a re-appearance.
**[setAppearance()](#setappearanceappearance)** | Sets the appearance function of the scene, modifiable by state.
**[setState()](#setstatestate)** | Merges the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.
**[useState()](#usestatestate)** | Overwrites the scene's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.

## Methods

### `addPrefab()`
Adds a copy of the [prefab](docs-flobtive-prefabs) flevaclip specified to the scene's heirarchy.

#### Usages
- `addPrefab(name, props, onload)`
- `addPrefab(name, props)`
- `addPrefab(name, onload)`
- `addPrefab(name)`
- `addPrefab(props, onload)`
- `addPrefab(props)`
- `addPrefab(onload)`

#### Parameters
- name
  - Types: `string` | `array`
    `string`: A label to identify the name of a prefab existing in the engine's library.
    `array`: A list of labels to identify the names of prefabs existing in the engine's library.
  The prefab(s) by which to inherit properties from, when added to stage.
- props
  - Type: `object`
  - Default prefab properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **instanceName** | The prefab's reference name. | `string`
    **preserve** | A value that indicates whether or not to reset (unload/load) the prefab when the engine changes to another scene and back, or the current scene resets. | `boolean`
    **_alpha** | The prefab's alpha transparency value. | `number` | `1`
    **_anchorX** | The prefab's horizontal axis. | `number` | `0`
    **_anchorY** | The prefab's vertical axis. | `number` | `0`
    **_height** | The prefab's vertical dimension. | `number` | `100`
    **_rotation** | The prefab's rotation. | `number` | `0`
    **_visible** | The prefab's visibility. | `boolean` | `true`
    **_width** | The prefab's horizontal dimension. | `number` | `100`
    **_x** | The prefab's horizontal position. | `number` | `0`
    **_y** | The prefab's vertical position. | `number` | `0`
  - > For more information, see [Prefab Properties](docs-flobtive-prefabs#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the prefab is loaded.
    - `Script`: The script reference which is called when the prefab is loaded.
  - > The `function` or `Script` returned is used as the prefab's `onunload`.

#### Notes
- Props are merged by the order written. i.e. Props declared earlier are overwritten by props declared later.
- Props are merged by the order inherited. i.e. Props inherited from prefabs earlier are overwritten by similar props inherited from prefabs later.
- Prefab onloads are called in the order defined and inherited. i.e. Onloads inherited earlier are called before onloads inherited later; Onloads written earlier are called before onloads inherited later.
- Onloads are only called when the prefab's parent scene has loaded.
- Onunloads are only called when the prefab's parent scene has unloaded.
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional prefab onloads.

#### Example
Adding a random prefab to the scene:
```js
/* Within scene's onload */
scene.addPrefab({ _x: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when scene loads */
// > "Hello World"
// > 50
// > 0
// > 100
// > 100
```

Assuming a prefab is already in the engine's library called `"myPrefab"`:
```js
/* Within engine's onload */
flevar.createPrefab("myPrefab", { _x : 40, _y: 20, _width: 300 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("Hello World");
})
```

Adding a prefab to the scene, inheriting from `myPrefab` in the library:
```js
/* Within scene's onload */
scene.addPrefab("myPrefab", { _x: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when scene loads */
// > "Hello World"
// > 50
// > 20
// > 300
// > 100
```

Assuming another prefab is already in the engine's library called `"myPrefab2"`:
```js
/* Within engine's onload */
flevar.createPrefab("myPrefab2", { _height: 250 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("My 1st onload");
}, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("My 2nd onload");
})
```

Adding a prefab to the scene, inheriting multiple prefabs from the library:
```js
/* Within scene's onload */
scene.addPrefab(["myPrefab", "myPrefab2", "myPrefab"], { _width: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when scene loads */
// > "Hello World"
// > "My 1st onload"
// > "My 2nd onload"
// > "Hello World"
// > 40
// > 20
// > 50
// > 250
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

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
/* Within scene's onload */

// add script to scene from library with label "my_script"
scene.addScript("my_script");
```

Adding a script by its reference:
```js
/* Within scene's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");

// add script to scene from its reference
scene.addScript(myScript);
```

Adding a script using a function:
```js
/* Within scene's onload */

// add script to scene from function created earlier
scene.addScript(myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `addTextfield()`
Adds a copy of the [textfield](docs-flobtive-textfields) flevaclip specified to the scene's heirarchy.

#### Usages
- `addTextfield(name, props, onload)`
- `addTextfield(name, props)`
- `addTextfield(name, onload)`
- `addTextfield(name)`
- `addTextfield(props, onload)`
- `addTextfield(props)`
- `addTextfield(onload)`

#### Parameters
- name
  - Types: `string` | `array`
    `string`: A label to identify the name of a textfield existing in the engine's library.
    `array`: A list of labels to identify the names of textfields existing in the engine's library.
  The textfield(s) by which to inherit properties from, when added to stage.
- props
  - Type: `object`
  - Default textfield properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **instanceName** | The textfield's reference name. | `string`
    **preserve** | A value that indicates whether or not to reset (unload/load) the textfield when the engine changes to another scene and back, or the current scene resets. | `boolean`
    **_alpha** | The textfield's alpha transparency value. | `number` | `1`
    **_anchorX** | The textfield's horizontal axis. | `number` | `0`
    **_anchorY** | The textfield's vertical axis. | `number` | `0`
    **_backgroundColor** | The textfield's background color. | `string` | **dynamic:** `"none"` <br/> **input:** `"white"` <br/> **password:** `"white"`
    **_borderColor** | The textfield's border color. | `string` | **dynamic:** `"none"` <br/> **input:** `"green"` <br/> **password:** `"green"`
    **_fontColor** | The textfield's text color. | `string` | `"black"`
    **_fontFamily** | The textfield's font family. <br/> *Property not inherited by the password text type.* | `"string"` | **dynamic:** `"Arial, sans-serif"` <br/> **input:** `"Arial, sans-serif"` <br/> **password:** `"monospace"`
    **_fontSize** | The textfield's font size, in pixels. <br/> `Min: 8 \| Max: 80` | `number` | `20`
    **_height** | The vertical dimension of the textfield, in pixels. <br/> `Min: 2` | `number` | `20`
    **_lineHeight** | The textfield's height of a line. <br/> *Property not inherited by the password text type.* <br/> `Min: 1` | `number` | `_fontSize`
    **_multiline** | The textfield's multiline text config type. <br/> `true \| false` <br/> *Only set once upon textfield creation* | `boolean` | `true`
    **_padding** | The textfield's padding value. | `number` | `0`
    **_rotation** | The textfield's rotation. | `number` | `0`
    **_text** | The textfield's text content. | `string` | `""`
    **_textAlign** | The textfield's horizontal alignment of text. | `string` | `"left"`
    **_type** | The textfield's text type. <br/> `"dynamic" \| "input" \| "password"` <br/> *Only set once upon textfield creation.* | `string` | `"dynamic"`
    **_visible** | The textfield's visibility. | `boolean` | `true`
    **_width** | The horizontal dimension of the textfield, in pixels. <br/> `Min: 2` | `number` | `100`
    **_wordWrap** | The textfield's wordwrap property. <br/> *Property not inherited by the password text type.* <br/> *Property only inherited by the multiline text config type.* | `boolean` | `true`
    **_x** | The textfield's horizontal position. | `number` | `0`
    **_y** | The textfield's vertical position. | `number` | `0`
  - > For more information, see [Textfield Properties](docs-flobtive-textfields#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the textfield is loaded.
    - `Script`: The script reference which is called when the textfield is loaded.
  - > The `function` or `Script` returned is used as the textfield's `onunload`.

#### Notes
- Props are merged by the order written. i.e. Props declared earlier are overwritten by props declared later.
- Props are merged by the order inherited. i.e. Props inherited from textfields earlier are overwritten by similar props inherited from textfields later.
- Textfield onloads are called in the order defined and inherited. i.e. Onloads inherited earlier are called before onloads inherited later; Onloads written earlier are called before onloads inherited later.
- Onloads are only called when the textfield's parent scene has loaded.
- Onunloads are only called when the textfield's parent scene has unloaded.
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional textfield onloads.

#### Example
Adding a random textfield to the scene:
```js
/* Within scene's onload */
scene.addTextfield({ _x: 50 }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when scene loads */
// > "Hello World"
// > 50
// > 0
// > 100
// > 100
// > ""
```

Assuming a textfield is already in the engine's library called `"myTextfield"`:
```js
/* Within engine's onload */
flevar.createTextfield("myTextfield", { _x : 40, _y: 20, _width: 300, _text: "Nice initial text" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("Hello World");
})
```

Adding a textfield to the scene, inheriting from `myTextfield` in the library:
```js
/* Within scene's onload */
scene.addTextfield("myTextfield", { _x: 50 }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when scene loads */
// > "Hello World"
// > 50
// > 20
// > 300
// > 100
// > "Nice initial text"
```

Assuming another textfield is already in the engine's library called `"myTextfield2"`:
```js
/* Within engine's onload */
flevar.createTextfield("myTextfield2", { _height: 250 }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("My 1st onload");
}, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("My 2nd onload");
})
```

Adding a textfield to the scene, inheriting multiple textfields from the library:
```js
/* Within scene's onload */
scene.addTextfield(["myTextfield", "myTextfield2", "myTextfield"], { _width: 50, _text: "My altered text" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when scene loads */
// > "Hello World"
// > "My 1st onload"
// > "My 2nd onload"
// > "Hello World"
// > 40
// > 20
// > 50
// > 250
// > "My altered text"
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
/* Within scene's onload */

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* Within scene's onload */

// modify `baz` attribute
scene.changeState("baz", 8);

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* Within scene's onload */

// create `hue` attribute
scene.changeState("hue", "#e44d26");

// trace the attributes of state
flevar.trace(scene.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `setAppearance(appearance)`
Sets the appearance / visuals of the scene, modifiable by state.

#### Parameters
- appearance
  - Types: `function` | `Script`
    - `function`: The appearance function invoked every time state changes.
    - `Script`: The script reference, invoked every time state changes.

#### Notes
- The appearance scription is called every time state changes, and a re-appearance is triggered.
- The appearance scription passes an appearance object (usually referred to in `setAppearance` examples as `app`), which holds 4 methods and 1 property:
  - Properties:
    Property | Description | Type
    --: | --- | ---
    **state** | A copy of the scene's state, at that point of re-appearance trigger. | `object`
  - Methods:
    Method | Description | Usage
    --: | --- | ---
    **useGraphic** | Use the speficied graphic. | Accepts a label to identify an existing graphic with that same name.
    **usePainting** | Use the speficied painting. | Accepts a label to identify an existing painting with that same name.
    **useSprite** | Use the speficied sprite. | Accepts a label to identify an existing sprite with that same name.
    **useSpriteSheet** | Use the speficied spritesheet. | Accepts a label to identify an existing spritesheet with that same name.
- All methods accept a `string` as the label to identify that appearance type, existing in the engine's library.
- `usePainting` also accepts a custom [scription](Docs-Conventions#scription) instead of a label of an existing painting.

#### Example
Assuming a default sprite has been created:
```js
/* Within engine's onload */

flevar.createSprite("default");
```

Use sprite on scene:
```js
/* Within scene's onload */

scene.setAppearance(function(app) {
  // set the scene's appearance to that default sprite
  app.useSprite("default");
});
```

Assuming a spritesheet was previously created:
```js
/* Within engine's onload */

flevar.createSpriteSheet("my_spritesheet", ...);
```

Use spritesheet on scene, that changes 2 frames every second:
```js
/* Within scene's onload */

scene.setAppearance(function(app) {
  // set the scene's appearance to that spritesheet
  app.useSpriteSheet("my_spritesheet", 2);
});
```

Assuming 3 graphics exist (`"dayBackground"`, `"middayBackground"` and `"nightBackground"`).

Choose a certain graphic based on an attribute in state:
```js
/* Within scene's onload */

scene.setAppearance(function(app) {
  const state = app.state;
  if(state.time === "lunchTime") {
    useGraphic("middayBackground");
  } else if(state.time === "nightTime") {
    useGraphic("nightBackground");
  } else { // assumes otherwise, it's dayTime
    useGraphic("dayBackground");
  }
});
```
> Note: The assumption is that, somewhere in the scene's script, they do `setState({ time: "lunchTime" })` as intended, to trigger the re-appearance, and give the effect that the scene's background reflects that specific time of day in the application.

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