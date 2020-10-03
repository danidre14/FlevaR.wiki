# Prefabs

## Properties

Property | Description | Type | Default
--: | --- | --- | ---
**state** | An object for storing custom attributes / property values that belongs to that flobtive. <br /> When the state object changes, a re-appearance is triggered. <br /> *Cannot be inherited from other flobtives.* | `object` | `{ }`
**type** | The flobtive's description type. | `readonly`
**_alpha** | The alpha transparency value of the prefab. <br /> `Min: 0 \| Max: 1` | `number` | `1`
**_anchorX** | The horizontal axis of the prefab, in percentage. <br /> `Min: 0 \| Max: 100` | `number` | `0`
**_anchorY** | The vertical axis of the prefab, in percentage.  <br /> `Min: 0 \| Max: 100` | `number` | `0`
**_height** | The vertical dimension of the prefab, in pixels. | `number` | `100`
**_hovered** | A value that indicates whether the prefab is being hovered by the cursor. <br/> `readonly` | `boolean` | `false`
**_rotation** | The rotation of the prefab, in degrees, from its original orientation. <br /> `Min: -179 \| Max: 180` | `number` | `0`
**_visible** | A value that indicates whether the prefab is visible. | `boolean` | `true`
**_width** | The horizontal dimension of the prefab, in pixels. | `number` | `100`
**_x** | The horizontal position / x coordinate of a prefab relative to the coordinates of the stage. <br /> *Smaller values to the left, larger values to the right.* | `number` | `0`
**_y** | The vertical position / y coordinate of a prefab relative to the coordinates of the stage. <br /> *Smaller values to the top, larger values to the bottom.* | `number` | `0`

## Event Summary

Event | Description
--: | ---
**onClick()** | Handler for when prefab is clicked. | Binds the prefab and passes the prefab in it's first parameter.

## Method Summary

Method | Description
--: | ---
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the prefab's heirarchy.
**[changeState()](#changestatekey-value)** | Modifies the prefab's state by creating or replacing the attribute specified. <br/> Triggers a re-appearance.
**[globalToLocal()](#globaltolocalpoint-relative)** | Converts the point object from the stage's global coordinates to the prefab's local coordinates.
**[hitTest()](#hittest)** | Evaluates the prefab to see if a point is in a flevaclip or if two flevaclips intersect.
**[localToGlobal()](#localtoglobalpoint-relative)** | Converts the point object from the prefab's local coordinates to the stage's global coordinates.
**[setAppearance()](#setappearanceappearance)** | Sets the appearance / visuals of the prefab, modifiable by state.
**[setState()](#setstatestate)** | Merges the prefab's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.
**[swapDepths()](#swapdepthsdepth)** | Swaps the stacking / depth level of this prefab with the number specified.
**[useState()](#usestatestate)** | Overwrites the prefab's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.

## Methods

### `addScript(script)`
Adds a copy of the specified script to the prefab's heirarchy.

#### Parameters
- script
  - Types: `string` | `Script` | `function`
     - `string`: A label to identify the name of a script existing in the engine's library.
     - `Script`: A reference to an existing script in the engine's library.
     - `function`: A custom function to act directly upon the prefab.
  - The script is then bound to the prefab, and executed in every game loop for the life-cycle of the prefab.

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
/* Within prefab's onload */

// add script to prefab from library with label "my_script"
prefab.addScript("my_script");
```

Adding a script by its reference:
```js
/* Within prefab's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");
// add script to prefab from its reference
prefab.addScript(myScript);
```

Adding a script using a function:
```js
/* Within prefab's onload */

// add script to prefab from function created earlier
prefab.addScript(myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `changeState(key, value)`
Modifies the prefab's state by creating or replacing the attribute specified. Triggers a re-appearance.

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
/* Within prefab's onload */

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* Within prefab's onload */

// modify `baz` attribute
prefab.changeState("baz", 8);

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* Within prefab's onload */

// create `hue` attribute
prefab.changeState("hue", "#e44d26");

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `globalToLocal(point, relative)`
Converts the point object from the stage's global coordinates to the prefab's local coordinates. Global coordinates relate to the top-left corner of the stage. Local coordinates relate to the anchor points of the prefab.

#### Parameters
- point
  - Type: `object`
  - An object with `x` and `y` coordinates.
- relative
  - Type: `boolean`
  - Default: `false`
  - Determines whether the local point is rotated relatively to the prefab's `_rotation` property or not.

#### Notes
- The prefab coordinates are expressed using `_x` and `_y`, because those are the prefab properties that you use to set the x and y values for FlevaClips. However, your generic object uses `x` and `y` without the underscore.
- The `globalToLocal()` method doesn't return a value, because it changes the values of `x` and `y` in the generic object that you send as the parameter. It changes them from values relative to the stage (global coordinates) to values relative to a specific prefab (local coordinates).

#### Example
After you create a point object with global coordinates, you can convert the coordinates to local coordinates.

Assuming the prefab is located at `_x: 100` and `_y: 100`:
```js
/* Within prefab onload */
const myPoint = { x: 20, y: 50 };

// convert the point from global coordinates to local coordinates
prefab.globalToLocal(myPoint);

// trace the coordinates of the myPoint
flevar.trace(myPoint);

// > { x: -80, y: -50 }
```

The global point `(20, 50)` became `(-80, -50)` when converted to a local point.

Assuming the prefab has `_rotation: 90`:
```js
/* Within prefab onload */
const myPoint = { x: 20, y: 50 };

// convert the point from global coordinates to local coordinates relative to the prefab's rotation
prefab.globalToLocal(myPoint, true);

// trace the coordinates of the myPoint
flevar.trace(myPoint);

// > { x: -50, y: 80 }
```
> Note: The above example may yield `{ x: 50.00000000000001, y: 80 }` <br /> JavaScript's rounding behavior means that either coordinate could still be a float, and should be expected as such. <br /> You can convert them to integers using `Math.round()`, `Math.ceil()`, or `Math.floor()` as needed.

The local point `(-80, -50)` is rotated relatively to the prefab's `_rotation`, becoming `(-50, 80)`.

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `hitTest()`
Evaluates the prefab to see if it overlaps or intersects with the hit area that the `target` or `x` and `y` coordinate parameters identify.

#### Usages
- `hitTest(target)`
- `hitTest(x, y, shapeFlag)`

#### Parameters
- x
  - Type: `number`
  - The horizontal coordinate of the point to test.
- y
  - Type: `number`
  - The vertical coordinate of the point to test.
- shapeFlag
  - Type: `boolean`
  - Default: `false`
  - Determines whether the collision test should detect against the bounding box of the flevaclip (`false`) or the actual pixels of the rotated box of the flevaclip (`true`).
- target
  - Types: `string` | `FlevaClip`
    - `string`: The `instanceName` of the flevaclip to test for the collision.
    - `FlevaClip`: The flevaclip reference in which to test for the collision.

#### Returns
- Type: `boolean`
  - `true` if the collision test is true; `false` otherwise.

#### Notes
- `shapeFlag` may be used only with the `x` and `y` parameters, not the `target` parameter. It only uses actual pixels of flevaclips with sprites, spritesheets or graphics; paintings and textfields simply take the rotated box into account.
- The bounding box refers to the smallest rectangle that can encompass every occupied pixel of that flevaclip.
- The rotated box refers to the actual rectangle around the flevaclip, at any given rotation.

#### Example
Assuming `const _root = flevar._root;`, 2 prefabs exist with `instanceName: "flevaclip1"` and `instanceName: "flevaclip2"`, and both prefabs have appearances:

To see if both prefabs' bounding boxes collide:
```js
/* Within flevaclip1's added script */

// either evaluate collision by reference
if(prefab.hitTest(_root.flevaclip2)) {
  flevar.trace("Hitting!");
}

// or evaluate collision by instanceName label
if(prefab.hitTest("flevaclip2")) {
  flevar.trace("Hitting!");
}
```


To test if mouse is over a prefab's bounding box:
```js
/* Within either prefab's added script */

// evaluate mouse points collision
if(prefab.hitTest(_root._xmouse, _root._ymouse)) {
  flevar.trace("Mouse is hovering");
}
```

To test if mouse is over a prefab's rotated box:
```js
/* Within either prefab's added script */

// evaluate mouse points collision
if(prefab.hitTest(_root._xmouse, _root._ymouse, true)) {
  flevar.trace("Mouse is hovering");
}
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `localToGlobal(point, relative)`
Converts the point object from the stage's global coordinates to the prefab's local coordinates. Global coordinates relate to the top-left corner of the stage. Local coordinates relate to the anchor points of the prefab.

Converts the point object from the prefab's local coordinates to the stage's global coordinates. Local coordinates relate to the anchor points of the prefab. Global coordinates relate to the top-left corner of the stage.

#### Parameters
- point
  - Type: `object`
  - An object with `x` and `y` coordinates.
- relative
  - Type: `boolean`
  - Default: `false`
  - Determines whether the local point is rotated relatively from the prefab's `_rotation` property or not.

#### Notes
- The prefab coordinates are expressed using `_x` and `_y`, because those are the prefab properties that you use to set the x and y values for FlevaClips. However, your generic object uses `x` and `y` without the underscore.
- The `localToGlobal()` method doesn't return a value, because it changes the values of `x` and `y` in the generic object that you send as the parameter. It changes them from values relative to a specific prefab (local coordinates) to values relative to the stage (global coordinates).

#### Example
After you create a point object with local coordinates, you can convert the coordinates to global coordinates.

Assuming the prefab is located at `_x: 100` and `_y: 100`:
```js
/* Within prefab onload */
const myPoint = { x: -50, y: 80 };

// convert the point from local coordinates to global coordinates
prefab.localToGlobal(myPoint);

// trace the coordinates of the myPoint
flevar.trace(myPoint);

// > { x: 50, y: 180 }
```

The local point `(-50, 80)` became `(50, 180)` when converted to a global point.

Assuming the prefab has `_rotation: 90`:
```js
/* Within prefab onload */
const myPoint = { x: -50, y: 80 };

// convert the point from global coordinates to local coordinates relative to the prefab's rotation
prefab.localToGlobal(myPoint, true);

// trace the coordinates of the myPoint
flevar.trace(myPoint);

// > { x: 20, y: 50 }
```
> Note: The above example may yield `{ x: 20, y: 50.00000000000001 }` <br /> JavaScript's rounding behavior means that either coordinate could still be a float, and should be expected as such. <br /> You can convert them to integers using `Math.round()`, `Math.ceil()`, or `Math.floor()` as needed.

The local point `(-50, 80)` is rotated relatively from the prefab's `_rotation`, then mapped relative to the stage, becoming the global point `(20, 50)`.

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `setAppearance(appearance)`
Sets the appearance / visuals of the prefab, modifiable by state.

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
    **state** | A copy of the prefab's state, at that point of re-appearance trigger. | `object`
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

Use sprite on prefab:
```js
/* Within prefab's onload */

prefab.setAppearance(function(app) {
  // set the prefab's appearance to that default sprite
  app.useSprite("default");
});
```

Assuming a spritesheet was previously created:
```js
/* Within engine's onload */

flevar.createSpriteSheet("my_spritesheet", ...);
```

Use spritesheet on prefab, that changes 2 frames every second:
```js
/* Within prefab's onload */

prefab.setAppearance(function(app) {
  // set the prefab's appearance to that spritesheet
  app.useSpriteSheet("my_spritesheet", 2);
});
```

Assuming 3 graphics exist (`"facingFront"`, `"facingLeft"` and `"facingRight"`).

Choose a certain graphic based on an attribute in state:
```js
/* Within prefab's onload */

prefab.setAppearance(function(app) {
  const state = app.state;
  if(state.dir === "left") {
    useGraphic("facingLeft");
  } else if(state.dir === "right") {
    useGraphic("facingRight");
  } else { // assumes otherwise, it's facing forwards
    useGraphic("facingFront");
  }
});
```
> Note: The assumption is that, somewhere in the prefab's script, they do `setState({ dir: "left" })` as intended, to trigger the re-appearance, and give the effect that the prefab is facing that direction.

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `setState(state)`
Merges the prefab's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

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
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { }

// modify the state
prefab.setState({ name: "Bob", currency: 200 });

// trace the state value
trace(prefab.state);

// > { name: "Bob", currency: 200 }
```

Assuming prefab's state is as modified above.

Using `setState` with a `function`:
```js
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { name: "Bob", currency: 200 }

// modify the state
prefab.setState(function(stateCopy) {
  // create a new state object intended to modify prefab's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of prefab's state, so as to not alter it mistakenly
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

  // return the newState object to be merged with the prefab's state
  return newState;
});

// trace the state value
trace(prefab.state);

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
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { }

// modify the state
prefab.setState(flevar.getScript("stateFunc"));

// trace the state value
trace(prefab.state);

// > { message: "Hello World!" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----


### `swapDepths(depth)`
Swaps the stacking / depth level of this prefab with the number specified.

#### Parameters
- depth
  - Type: `number`
  - The depth number to swap to.

#### Notes
- FlevaClips with higher depth values appear above those with lower values.
- FlevaClips with the same depth value appear by the order which they were added. i.e. FlevaClips added first would be below clips added after, if they share the same depth value.

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `useState(state)`
Overwrites the prefab's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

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
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { }

// modify the state
prefab.useState({ name: "Bob", currency: 200 });

// trace the state value
trace(prefab.state);

// > { name: "Bob", currency: 200 }
```

Assuming prefab's state is as modified above.

Using `useState` with a `function`:
```js
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { name: "Bob", currency: 200 }

// modify the state
prefab.useState(function(stateCopy) {
  // create a new state object intended to modify prefab's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of prefab's state, so as to not alter it mistakenly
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

  // return the newState object to be used as the new prefab's state
  return newState;
});

// trace the state value
trace(prefab.state);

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
/* Within prefab's onload */

// trace the state value
trace(prefab.state);

// > { }

// modify the state
prefab.useState(flevar.getScript("stateFunc"));

// trace the state value
trace(prefab.state);

// > { message: "Hello World!" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----


# \**(Working Draft)*