# Creating A Sprite

Sprites are one of the main visuals/appearances behind prefabs in FlevaR. Other visual flobtives are graphics, spritesheets and paintings.
> Note: Sprites are **asynchronously** created.

To create a sprite, we call the `flevar.createSprite(name, props*, definition*)` method:

```js
await flevar.createSprite("first_sprite");
```

The sprite is then added to FlevaR's library.

-----
All [flobtive](Docs-Conventions#Flobtive) **names** must be unique to their flobtive.

> *See [documentation](Docs-Conventions#Naming) for detailed naming conventions.*

For now, leaving the **definition** and **props** parameters empty would use a the default FlevaR sprite:

![default_sprite](https://i.imgur.com/rQIk1oe.png)

## Using a Sprite
To use a sprite with our prefab, we call the `prefab.useSprite(name);` method in the prefab's `setAppearance` function:
```js
prefab.useSprite("first_sprite");
```

This sets the current visuals of the target prefab to `first_sprite`.

-----
Everything is finally in place with creating our first application.

Since there's nothing else left to do, let's [start the application](Guide-Start-Application)!