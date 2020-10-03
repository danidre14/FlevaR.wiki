# Conventions
All common/standard ways of developing with **FlevaR**, and general definitions of **FlevaR** terminologies.

## Contents:
- [Flobtive](#flobtive)
- [Modules](#modules)
- [Naming](#naming)
- [Lifecycle](#lifecycle)

## Flobtive
Flobtives are the built-in object types, native to [FlevaR](Docs-FlevaR-Engine). Such flobtives include [Prefabs](Docs-Flobtive-Prefabs), [Textfields](Docs-Flobtive-Textfields), Scripts, [Scenes](Docs-Flobtive-Scenes), Sprites, SpriteSheets, Graphics, Paintings, [Sounds](Docs-Module-Sound).

## Modules
FlevaR Modules are top-level classes whose properties and methods are accessible upon Engine Initializing.

## Naming
All flobtives must be named with the following rules:
- Flobtive names can **only** have letters `(A-Za-z)`, numbers `(0-9)` and/or underscore `(_)`
- Flobtive names can only begin with **letters** or **underscore**.
- Flobtive of the same type must have unique names. <br /> *(i.e. Two prefabs cannot have the same name, but a scene and a prefab may have the same name; Since they are separate flobtives, there's no comflict)*
- Flobtive names *usually* use `"snake_case"` or `"pascalCase"`. While suggested, this convention is not enforced.

## Lifecycle

Refers to the main timeline of the application.

The stage's lifecycle begins the moment the engine loads, and ends when the application is closed.

A scene's lifecycle starts from the moment it's loaded onto the stage, to the moment it's unloaded. Anything added to that scene is a part of it's lifecycle when that scene is being used.

A flevaclip's lifecycle starts from the moment it's loaded onto the stage, to the moment it's unloaded. i.e. When a scene loads a flevaclip or it is attached to stage, its lifecycle begins; when the scene changes and unloads the flevaclip or it is removed from stage, its lifecycle ends.

## Scription
Scriptions are either `function`s or `Scripts`. All FlevaR methods that use functions also use Scripts.