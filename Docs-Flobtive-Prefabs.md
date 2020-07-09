# Prefabs

## Properties

Property | Description | Details
--- | --- | ---
state | An object for storing custom attributes / property values that belongs to that flobtive. | When the state object changes, the flevaclip re-renders.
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

## Method Summary \**Working Draft*

Method | Description
--- | ---
addScript
changeState
globalToLocal
globalToLocalRelative
hitTestFlevaClip
hitTestPoint
localRelativeToGlobal
localToGlobal
setAppearance
setState
swapDepths
useState