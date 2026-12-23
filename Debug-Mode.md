The game is in Debug Mode when it starts from a particular scene, instead of starting from the beginning. It works the same in the Godot editor and in web builds.

Debug Mode means:

- The last save is loaded.
- Progress is not saved.

So you can test any scene with your own progress, and try things freely. Your saved game stays as it was.

To know if you are in Debug Mode, pause the game. A "Debug Mode!" warning appears next to the version, in the bottom right corner.

<img width="50%" alt="Debug Mode warning shown next to the version, in the bottom right corner" src="https://github.com/user-attachments/assets/e6579a41-d996-4c08-9ea5-b6abdd7c56b0" />

## Entering Debug Mode

- In the Godot editor, use Run Current Scene or Run Specific Scene.
- In a web build, open a URL with a scene in the hash. See [[Grabbing URLs for specific Threadbare scenes]].

Note: in a web build, if the scene in the URL is the one where you left the game, the game continues normally and progress is saved. This way you can reload the page while playing.

## Leaving Debug Mode

The game stays in Debug Mode until you close it, even if you go to other scenes or exit to the title screen. To play normally again:

- In the Godot editor, use Run Project.
- In a web build, open the URL without a scene in the hash.

## What Else Changes in Debug Mode

Some things are adjusted for the scene that you are testing, on top of the last save:

- The current quest is the one that the scene belongs to. It is guessed by looking for the closest `quest.tres`, in the folder of the scene and its parents. If there is none, there is no current quest, even if the last save was in the middle of one.
- The player has the Repel and Grapple abilities granted, which most levels need.

Everything else comes from the last save. For example, if a Threadling was helping you, it is also there.

To change the state while testing, pause the game and go to Options > Debug Settings. These changes are not saved either.

## How to Clear the State in Debug Mode

To test the current scene from a blank state, pause the game and go to Options > Debug Settings > Clear State. The scene is reloaded without anything from the last save. The changes in the previous section still apply: the current quest is guessed, and the player has the Repel and Grapple abilities granted.

This is still Debug Mode, so your last saved game is not lost. It will be loaded again the next time you run a scene, or if you reload the page in a web build.

Note: Clear State is only available in Debug Mode. To start over in a normal game, use Restart in the title screen, which does replace your saved game.
