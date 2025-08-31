___This reference document is a work in progress!___<br>
___This reference document is a work in progress!___<br>
___This reference document is a work in progress!___

<br>
<br>
<br>

# __ReactiveMusicAPI__

**Package:** `circuitlord.reactivemusic.api`

A static, utility-style API for Reactive Music. It exposes global state (current song/entry, selection history), a freeze switch for core logic, and access to the audio subsystem manager.

> This class is `final` with a private constructor — it’s not intended to be instantiated or extended.

---

# __Key accessible type views__

* ## `SongpackZip`
* ## `SongpackEvent`

* ## `RuntimeEntry`
  * `List<String> getSongs()` - returns the list of the entry's songs.
  * `boolean fallbackAllowed()` - returns the value of `fallbackAllowed` for the entry.
  * `boolean shouldOverlay()` - returns the value of `useOverlay` for the entry.
* ## `ReactivePlayer`
  * ### Playback Controls:
    * `play()`
    * `stop()`
  * ### Source Controls:
    * #### `setSong(String songId)` - will resolve to a file in the `music` directory of the songpack. Accepts strings with or without `"music/"` and appends it to the start if not already included.
    * #### `setFile(String fileId)` - source setter that does not auto-append `"music/"` to the start. Useful for plugin developers who want to accept separate assets that are not music still within the songpack files.
    * #### `setStream(java.util.function.Supplier<java.io.InputStream> streamSupplier)` - advanced custom source - only use if you know what you are doing.
* ## `ReactivePlayerManager`
* ## `ReactivePlayerOptions`

<br>
<br>
<br>
<br>
<br>
<br>

# __Interfaces__
Accessible through dot chaining.
* `ReactiveMusicAPI.ModConfig`
* `ReactiveMusicAPI.EventSys`
* `ReactiveMusicAPI.Songpack`

<br>
<br>
<br>

## `.ModConfig`
Access configuration settings for the mod, which are set by the player via the UI provided by YetAnotherConfigLib.
### Methods
* #### `static boolean debugModeEnabled()`

## `.EventSys`
Access values set by the core logic of the __Event System__.
## Methods
* #### `static RuntimeEntry currentEntry()`
* #### `static String currentSong()`
* #### `static List<String> recentSongs()`
* #### `static List<RuntimeEntry> validEntries()`
* #### `static List<RuntimeEntry> loadedEntries()`
* #### `static List<RuntimeEntry> previousValidEntries()`

## `.Songpack`
Access data of imported songpacks.
### Methods
* #### `static SongpackZip getCurrent()`
* #### `static List<SongpackZip> getAvailable()`


<br>
<br>
<br>
<br>
<br>
<br>

# __Standalone Methods__

### `static ReactivePlayerManager audioManager()`

Returns the audio subsystem manager (backed by a singleton `RMPlayerManager`). Use this to create players, group them, control ducking, and enumerate active players via `audio().getAll()`.

<br>
<br>
<br>
<br>
<br>
<br>


<!-- # __Usage Examples__ -->