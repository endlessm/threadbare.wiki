## Threadbare Visual Style Guide

### Overall Style

The overall style of Threadbare is:

* Cartoony, not realistic, illustrations.
* With depth and dimension. Not flat.
* High resolution pixel art.

This can be hard to explain in words. The best reference are the existing assets!

Initially based on artist Pixel Frog and his asset pack "Tiny Swords", further developed by Pixel Frog himself for Threadbare.

> [!NOTE]
> The asset creation for StoryQuests are more flexible and can have their own aesthetic, so they don't have to follow these guides. Still these guides can be a good reference for the StoryQuests.

### Image file format

Please use PNG for all image assets. The art style of Threadbare (small sprites with a limited colour palette) tends to compress well, and lossless compression preserves fine details in the images.

> [!TIP]
> Godot recompresses image assets when the game is exported; by default, it uses lossless WebP. Larger images that use a more detailed art style may not compress so well. For these, we adjust the import setting so that these images are exported with lossy WebP compression.

Image assets should be no larger than 4096×4096 pixels. This is enough for 21 frames of 192×192 in a single row, and 441 frames if arranged in multiple rows.

> [!TIP]
> [Many mobile device GPUs are limited to 4096×4096 textures, while some older desktop and laptop GPUs do not support textures above 8192×8192.](https://docs.godotengine.org/en/latest/tutorials/3d/3d_rendering_limitations.html#texture-size-limits) Godot imposes a hard limit of 16384×16384 pixels on textures.


### Threadbare's take on Pixel Art

Nowadays, pixel art is a visual style, not a hardware limitation. Some games try hard to look retro by enforcing rules, while other games consciously break them. Threadbare fits among the latter. It is not a "pure" pixel art game. So it is not pixel perfect, and doesn't have a limited palette. To some extent, scaling and rotation of sprites is allowed.

### Threadbare's Perspective

Top-down like isometric Zelda games. Imagine that the camera is in a diagonal floating above the characters. Something flat on the floor should be about 2/3 times wider than it is taller. Take for instance the character shadows:

<img height="710" alt="handbook_perspective_shadows" src="https://github.com/user-attachments/assets/be917b4f-5529-4074-90cf-01b7a4d24929" />

This is why in the Godot Editor the character collisions are approximated with a capsule shape covering their shadow, placed between the characters feet:

<img height="638" alt="handbook_perspective_capsule" src="https://github.com/user-attachments/assets/261f7aa5-0d4d-4691-87cf-efb6fd06903e" />

Fake perspective. There is no 3D calculation involved. The perspective is an illusion, achieved using Y-sorting in the Godot Engine: The game entities are ordered according to their Y position. So if node A has its pivot point above node B, A will be behind B.

<img height="474" alt="handbook_perspective_ysort" src="https://github.com/user-attachments/assets/60ed1b0f-f118-4862-b003-54c4b96c6d01" />

Please make sure that the characters and props you create have their origin of coordinates at their contact point with the ground. For a character this would be between their feet.

### Tilesets

Tiles are 64 x 64 pixels size. The default tileset has the following 16 tiles format. It is often called "reduced" for being a reduced version of the 47 tiles format.

<img height="268" alt="handbook_tiles_reduced" src="https://github.com/user-attachments/assets/2ae3af24-5c7e-4b8b-9158-38f23569c8f5" />

Elevations have 2 more rows, leading to 24 tiles:

<img height="398" alt="handbook_tiles_elevation" src="https://github.com/user-attachments/assets/feae6a22-a203-413e-8570-c6698edd5dba" />

Please note that they are squares, even if the drawing inside is in a top-down perspective, just like characters and props.

### Size of Characters and Props

Open [res://scenes/dev/basics/sprites_museum/components/elements_scale_museum.tscn](https://play.threadbare.game/branches/endlessm/main/#dev/basics/sprites_museum/components/elements_scale_museum) in the project for the interactive version.

When drawing an asset, consider its size and proportions in relation with the other elements and entities in the world. Here is the height in pixels of some of them:

<img  alt="asset-size-references" src="https://github.com/user-attachments/assets/7af922c3-c08f-4af6-ad33-11329e21edf9" />

Image size: there is no restriction for the image size, however we tend to use powers of two like 64x64 or 128x128. You can leave transparent pixels around your assets.

### Anatomy of a Character

Draw things like looking at them from above! The main character can be simplified to 2 circles, one above the other. The one for the head is bigger than the body because it's cartoony, and it emphasizes the top-down perspective. The hands are also two little circles.

<img height="422" alt="handbook_character" src="https://github.com/user-attachments/assets/12419341-5ad9-45ee-ac07-570dd7354dff" />

* Characters are usually drawn in a 192x192 pixels canvas to have enough space.
* Characters and props have 2 pixels wide outline.

### Colour Palette and Cel Shading

Colours are not taken from a limited palette like in retro games, so feel free to pick any colour. But the rendering of objects is usually done with 3 colours: the main fill colour, a light variant and a dark variant. This is called cel shading.

<img height="656" alt="handbook_celshading" src="https://github.com/user-attachments/assets/d6cef9ae-b6bc-405f-ab8d-838b44cfc68e" />

No soft shading! Use only 3 colours

<img height="222" alt="no-soft-shading" src="https://github.com/user-attachments/assets/bfbdb542-3d78-47cb-a8d4-42b2450e7828" />


No dithering! Dithering is a method for pixel artwork with a limited palette to create blending shades with few colours. Threadbare doesn't use dithering.

<img height="222" alt="no-dithering-shading" src="https://github.com/user-attachments/assets/2598e411-1f8a-490f-8c60-e612e27e8476" />

Top lighting: When you do the 3-colours cel shading, imagine the sun is lighting the objects from above.

#### Reference Colours

The following are taken from the StoryWeaver source file. Except for the line light colour which was sent to us by PixelFrog for the townies randomizer and is part of the `CelShadingRecolor` script. Use the light variant of lines when the fill colour is close to black.

- Line colour: `#161c2eff` - `RGBA(22, 28, 46, 255)`
- Line colour light: `#364356ff` - `RGBA(54, 67, 86, 255)`
- Shadow colour: `#161c2e45` - `RGBA(22, 28, 46, 69)`


### Animations

Characters that move usually face towards the camera. This is unlike other RPGs where characters turn back the camera when going up. The left and right poses are usually reused by flipping the asset. The main character from the Lore quests, the StoryWeaver, has a needle in one hand and a button in the other: when flipped, it looks like it changed hands with their tools, and this is fine! It is part of the player's suspension of disbelief.

Characters and props have frame by frame animations, also called traditional animation. It is expensive to create, so is good to have the simplifications above (always facing camera, draw only one side and flip asset for the other side)

* Animations are usually played at 10 frames per second (100 milliseconds).
* If the animation is intended to be reused for left and right (example: a walk cycle), draw the animation with the character facing at the right of the display.

Quick and subtle deformations are allowed (again not a pixel-perfect game):
* Subtle: trees being moved by the wind using a shader
* Quick: bouncy squash-and-stretch effect when a thread is collected

Existing character animations need a specific amount of frames. For example, the player character walk cycle requires 6 frames. This is because they are played along with other things being animated, like sound effects. This doesn’t mean you need to provide 6 different drawings! For instance, the player template has 3 drawings, and they are reused like this: 123123.

#### Enemy animation names

Enemies use the same animation names in their SpriteFrames, so they are interchangeable:

- `idle`: looping. The enemy stays in place.
- `walk`: looping. The enemy moves around.
- `attack anticipation`: not looping. The enemy gets ready to attack. Play it before `attack once`.
- `attack once`: not looping. It starts at the frame where the attack actually happens, for example when an InkDrinker throws an ink blob or a Storyvore bites.
- `attack`: looping. The frames of `attack anticipation` followed by the ones of `attack once`.
- `defeated`: not looping. The enemy is defeated. Storyvores don't have it.

### Threadbare Aspect Ratio

Threadbare's base resolution is [720p](https://en.wikipedia.org/wiki/720p) which has an aspect ratio of 16:9. And it's configured to expand to cover the available space. This means that in wider monitors there won't be [letterboxing](https://en.wikipedia.org/wiki/Letterboxing_(filming)) (black bars at the left and right sides) in fullscreen. Same in web, the available space can be wider depending on how much of the browser space is taken by the user interface (address bar, tabs row, etc). Also when windowed, the user could resize the window to their liking.

So *Threadbare* supports a range of aspect ratios between:
- Minimum: 1.25 or 5:4 . The ratio of 1280×1024, 1024×768, and other pre-widescreen monitors.
- Maximum: 2.2 An arbitrary wide ratio, lower than 21:9 ("ultrawide").

At the time of this writing. Check [settings.gd](https://github.com/endlessm/threadbare/blob/main/scenes/globals/settings/settings.gd) for the actual values. And see [[Debugging Threadbare aspect ratio]].
