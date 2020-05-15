# Creating A Sprite

Sprites are the main appearances/graphics behind sprites in FlevaR. They are created separately as their own flobtive, and can be used with prefabs or spritesheets. Sprites are **asynchronously** created.

To create a prefab, we call `await flevar.createSprite(name, options*, init*)`:

```js
await flevar.createSprite("first_sprite");
```
-----
All [flobtive](Docs-Conventions#Flobtive) **names** must be unique to their flobtive.

> *See [documentation](Docs-Conventions#Naming) for detailed naming conventions.*

For now, leaving the **init** and **options** parameters empty would create use the default FlevaR sprite.

![default_sprite](https://i.imgur.com/RVtyMnm.jpg)

## Using a Sprite
To add a sprite to our prefab, we call `prefab.useSprite(name);` in the prefab's init function:
```js
prefab.useSprite("first_sprite");
```

This sets the current sprite of the target prefab to `first_sprite`.

-----
Everything is finally in place with creating our first game.

Since there's nothing else left to do, let's [start the game](Guide-Start-Game)!