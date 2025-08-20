Importing the API package gives you access to important classes and interfaces you'll need to start developing a Reactive Music plugin, or to hook into some of Reactive Music's core features as a mod developer.

```java
import circuitlord.reactivemusic.api;
```

# [[ReactiveMusicAPI]]
This class is the main entrypoint for Reactive Music developers. You'll find many useful methods and object references that you can implement to unlock the full potential of your mod or plugin!

# [[ReactiveMusicCore]]
The core functionality of Reactive Music's song-selection-by-event system was extracted into this class. This was mainly done to improve clarity of the primary flow to improve developer experience when working on Reactive Music directly.

The plan is to refactor this further into smaller methods, so that plugin developers can mimic or implement some of the song switching logic from the primary flow in their own code, so that the feel of how asset selection is executed feels seamless and meshes well with the base mod's functionality, especially for songpack creators.

# [[ReactiveMusicUtils]]
This class contains various methods, mostly convenience methods that improve developer experience. It is currently very monolithic, with plans to refactor into separate modules later on - or potentially an optional library that plugins can require as a dependency to keep Reactive Music's codebase more lightweight.

# [[SongpackEventPlugin]]
This is the interface surface for the final class of a plugin, which should be configured to be imported by the service loader. It includes various `default` method calls meant to be overriden that are called at various points throughout Reactive Music's main flow.

