# Conventions
All common/standard ways of developing with **FlevaR**.

## Flobtive
Flobtives are the built-in object types, native to FlevaR. Such flobtives include [Prefabs](Docs-Flobtive-Prefabs), TextFields, Scripts, [Scenes](Docs-Flobtive-Scenes), Sprites, SpriteSheets, Graphics, Paintings, Sounds.

## Modules
FlevaR Modules are top-level classes whose properties and methods are accessible upon Engine Initializing.

## Naming
All flobtives must be named with the following rules:
- Flobtive names can **only** have letters `(A-Za-z)`, numbers `(0-9)` and/or underscore `(_)`
- Flobtive names can only begin with **letters** or **underscore**.
- Flobtive of the same type must have unique names. *(i.e. Two prefabs cannot have the same name, but a scene and a prefab may have the same name)*