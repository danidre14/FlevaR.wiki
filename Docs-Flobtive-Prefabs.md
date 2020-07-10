# Prefabs

## Properties

Property | Description | Details
--: | --- | --:
**state** | An object for storing custom attributes / property values that belongs to that flobtive. <br /> When the state object changes, a re-appearance is triggered. | Cannot be inherited from other flobtives.
**type** | The flobtive's description type.
**_alpha** | The alpha transparency value of the flevaclip. | Min: 0 \| Max: 1
**_anchorX** | The horizontal axis of the flevaclip, in percentage. | Min: "0%": \| Max: "100%"
**_anchorY** | The vertical axis of the flevaclip, in percentage. | Min: "0%": \| Max: "100%"
**_height** | The vertical dimension of the flevaclip, in pixels.
**_rotation** | The rotation of the flevaclip, in degrees, from its original orientation. | Min: -179 \| Max: 180
**_visible** | A value that indicates whether the flevaclip is visible.
**_width** | The horizontal dimension of the flevaclip, in pixels.
**_x** | The horizontal position / x coordinate of a flevaclip relative to the coordinates of the stage. | Smaller values to the left, larger values to the right.
**_y** | The vertical position / y coordinate of a flevaclip relative to the coordinates of the stage. | Smaller values to the top, larger values to the bottom.

## Method Summary

Method | Description
--: | ---
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the flevaclip.
**[changeState()](#changestatekey-value)** | Modifies the flevaclip's state by creating or replacing the attribute specified. <br/> Triggers a re-appearance.
**[globalToLocal()](#globaltolocalpoint-relative)** | Converts the point object from stage's global coordinates to the flevaclip's local coordinates.
**hitTestFlevaClip()** | Evaluates the flevaclip to see if it overlaps or intersects with the hit area that the target identified.
**hitTestPoint()** | Evaluates the flevaclip to see if it overlaps or intersects with the hit area that the x and y coordinate parameters identify.
**localRelativeToGlobal()** | Converts the point object from the flevaclip's local coordinates and rotation to the stage's global coordinates.
**localToGlobal()** | Converts the point object from the flevaclip's local coordinates to the stage's global coordinates.
**setAppearance()** | Sets the appearance function of the flevaclip, modifiable by state.
**setState()** | Merges the flevaclip's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.
**swapDepths()** | Swaps the stacking / depth level of this flevaclip with the number specified.
**useState()** | Overwrites the flevaclip's current state with the object specified or evaluated from any functions specified. <br/> Triggers a re-appearance.

## Methods

### `addScript(script)`
Adds a copy of the specified script to the flevaclip.
- script
  - Types: `string` | `Script` | `function`
     - `string`: A label to identify the name of a script existing in the engine's library.
     - `Script`: A reference to an existing script in the engine's library.
     - `function`: A custom function to act directly upon the flevaclip.
  - The script is then bound to the flevaclip, and executed in every game loop for the life-cycle of the flevaclip.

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
/* within prefab's onload */

// add script to flevaclip from library with label "my_script"
prefab.addScript("my_script");
```

Adding a script by its reference:
```js
/* within prefab's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");

// add script to flevaclip from its reference
prefab.addScript(myScript);
```

Adding a script using a function:
```js
/* within prefab's onload */

// add script to flevaclip from function created earlier
prefab.addScript(myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `changeState(key, value)`
Modifies the flevaclip's state by creating or replacing the attribute specified. Triggers a re-appearance.
- key
  - Type: `string`
  - The name of the state attribute being modified.
- value
  - Type: `any`
  - The value of the state attribute being modified.

#### Example
Assuming the state was previously set, and already has attributes:
```js
/* within prefab's onload */

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* within prefab's onload */

// modify `baz` attribute
prefab.changeState("baz", 8);

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* within prefab's onload */

// create `hue` attribute
prefab.changeState("hue", "#e44d26");

// trace the attributes of state
flevar.trace(prefab.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `globalToLocal(point, relative)`
Converts the point object from stage's global coordinates to the flevaclip's local coordinates. Global coordinates relate to the top-left corner of the stage. Local coordinates relate to the anchor points of the prefab.
- point
  - Type: `object`
  - An object with `x` and `y` coordinates.
- relative
  - Type: `boolean`
  - Default: `false`
  - Determines whether the local point is also rotated relatively to the flevaclip's `_rotation` property or not

The flevaclip coordinates are expressed using `_x` and `_y`, because those are the FlevaClip properties that you use to set the x and y values for FlevaClips. However, your generic object uses `x` and `y` without the underscore.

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

// convert the point from global coordinates to local coordinates relative to the flevaclip's rotation
prefab.globalToLocal(myPoint, true);

// trace the coordinates of the myPoint
flevar.trace(myPoint);

// > { x: -50, y: 80 }
```
> Note: The above example may yield `{ x: 50.00000000000001, y: 80 }` <br /> JavaScript's rounding behavior means that either coordinate could still be a float, and should be expected as such. <br /> You can convert them to integers using `Math.round()`, `Math.ceil()`, or `Math.floor()` as needed.

The local point `(-80, -50)` is rotated relatively to the flevaclip's `_rotation`, becoming `(-50, 80)`.

The `globalToLocal()` method doesn't return a value, because it changes the values of `x` and `y` in the generic object that you send as the parameter. It changes them from values relative to the stage (global coordinates) to values relative to a specific flevaclip (local coordinates).

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

\**(Working Draft)*