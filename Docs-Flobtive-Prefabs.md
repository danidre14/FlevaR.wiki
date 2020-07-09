# Prefabs

## Properties

Property | Description | Details
--- | --- | ---
state | An object for storing custom attributes / property values that belongs to that flobtive. | When the state object changes, a re-appearance is triggered.
type | The flobtive's description type
_alpha | The alpha transparency value of the flevaclip. | Min: 0 \| Max: 1
_anchorX | The horizontal axis of the flevaclip, in percentage. | Min: "0%": \| Max: "100%"
_anchorY | The vertical axis of the flevaclip, in percentage. | Min: "0%": \| Max: "100%"
_height | The vertical dimension of the flevaclip, in pixels.
_rotation | The rotation of the flevaclip, in degrees, from its original orientation. | Min: -179 \| Max: 180
_visible | A value that indicates whether the flevaclip is visible.
_width | The horizontal dimension of the flevaclip, in pixels.
_x | The horizontal position / x coordinate of a flevaclip relative to the coordinates of the stage. | Smaller values to the left, larger values to the right.
_y | The vertical position / y coordinate of a flevaclip relative to the coordinates of the stage. | Smaller values to the top, larger values to the bottom.

## Method Summary

Method | Description
--- | ---
addScript() | Binds the flevaclip to a copy of the script specified.
changeState() | Modifies the flevaclip's state by creating or replacing the attribute specified. Triggers a re-appearance.
globalToLocal() | Converts the point object from stage's global coordinates to the flevaclip's local coordinates.
globalToLocalRelative() | Converts the point object from stage's global coordinates to the flevaclip's local coordinates and rotation.
hitTestFlevaClip() | Evaluates the flevaclip to see if it overlaps or intersects with the hit area that the target identified.
hitTestPoint() | Evaluates the flevaclip to see if it overlaps or intersects with the hit area that the x and y coordinate parameters identify.
localRelativeToGlobal() | Converts the point object from the flevaclip's local coordinates and rotation to the stage's global coordinates.
localToGlobal() | Converts the point object from the flevaclip's local coordinates to the stage's global coordinates.
setAppearance() | Sets the appearance function of the flevaclip, modifiable by state.
setState() | Merges the flevaclip's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.
swapDepths() | Swaps the stacking / depth level of this flevaclip with the number specified.
useState() | Overwrites the flevaclip's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.