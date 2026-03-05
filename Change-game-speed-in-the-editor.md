When developing or debugging, is helpful to change the game speed. In Godot this can be done directly from the Game tab.

- You can slow-down the game to watch carefully what's going on
- You can speed-up the game to do repetitive tests more quickly

This affects timers, `Node._process()`, `Node._physics_process()` among other things, but not audio playback. Read the [engine time scale property](https://docs.godotengine.org/en/stable/classes/class_engine.html#class-engine-property-time-scale) for more details of what's affected.

https://github.com/user-attachments/assets/1366d0e2-ca3b-4769-9f64-46507753ca11

