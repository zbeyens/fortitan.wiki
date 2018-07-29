
## This Game

## Engine

### [Phaser CE](https://photonstorm.github.io/phaser-ce/)
[Phaser CE](https://github.com/photonstorm/phaser-ce) is the **Community Edition** of [Phaser](https://github.com/photonstorm/phaser). We use it over Phaser 3 till the full release of this latter.

### [Phaser.Cache](https://photonstorm.github.io/phaser-ce/Phaser.Cache.html) (cache)

Phaser has one single cache in which it stores all assets.

The cache is split up into sections, such as images, sounds, video, json, etc. All assets are stored using a unique string-based key as their identifier. Assets stored in different areas of the cache can have the same key, for example 'playerWalking' could be used as the key for both a sprite sheet and an audio file, because they are unique data types.

The cache is automatically populated by the Phaser.Loader. When you use the loader to pull in external assets such as images they are automatically placed into their respective cache. Most common Game Objects, such as Sprites and Videos automatically query the cache to extract the assets they need on instantiation.

You can access the cache from within a State via  `this.cache`. From here you can call any public method it has, including adding new entries to it, deleting them or querying them.

Understand that almost without exception when you get an item from the cache it will return a reference to the item stored in the cache, not a copy of it. Therefore if you retrieve an item and then modify it, the original object in the cache will also be updated, even if you don't put it back into the cache again.

By default when you change State the cache is  _not_  cleared, although there is an option to clear it should your game require it. In a typical game set-up the cache is populated once after the main game has loaded and then used as an asset store.

### [Phaser.Camera](https://photonstorm.github.io/phaser-ce/Phaser.Camera.html) (camera)
The Camera is your view into the Game World. It has a position and size and renders only those objects within its field of view. The game automatically creates a single Stage sized camera on boot. Move the camera around the world with Phaser.Camera.x/y.

Camera renders the portion of the _World_ currently visible, it doesn't render the Stage (all Stage contents are always rendered)



### [Phaser.Game](https://photonstorm.github.io/phaser-ce/Phaser.Game.html) (game)
Manages booting, creating subsystems and running the logic and render loop.

The Phaser.Game object is the main controller for the entire Phaser game. It is responsible for handling the boot process, parsing the configuration values, creating the renderer, and setting-up all of the Phaser systems, such as physics, sound and input. Once that is complete it will start the default State, and then begin the main game loop.

Anywhere you can access the `game` property, you can access all of these core systems. For example a Sprite has a `game` property, allowing you to talk to the various parts of Phaser directly, without having to look after your own references.

### [Phaser.Loader](https://photonstorm.github.io/phaser-ce/Phaser.Loader.html) (load)
The Loader handles loading all external content such as Images, Sounds, Texture Atlases and data files.

The loader uses a combination of tag loading (eg. Image elements) and XHR and provides progress and completion callbacks.

Parallel loading (see  [enableParallel](https://photonstorm.github.io/phaser-ce/Phaser.Loader.html#enableParallel)) is supported and enabled by default. Load-before behavior of parallel resources is controlled by synchronization points as discussed in  [withSyncPoint](https://photonstorm.github.io/phaser-ce/Phaser.Loader.html#withSyncPoint).

### [PluginManager](https://photonstorm.github.io/phaser-ce/Phaser.PluginManager.html) (plugins)
The Plugin Manager is responsible for the loading, running and unloading of Phaser Plugins.

### [Phaser.ScaleManager](https://photonstorm.github.io/phaser-ce/Phaser.ScaleManager.html)
The ScaleManager object handles the the scaling, resizing, and alignment of the Game size and the game Display canvas.

The Game size is the logical size of the game; the Display canvas has size as an HTML element.

### [Phaser.Signal](https://photonstorm.github.io/phaser-ce/Phaser.Signal.html)
Signals are what Phaser uses to handle events and event dispatching. You can listen for a Signal by binding a callback / function to it. This is done by using either  `Signal.add`  or  `Signal.addOnce`.

### [Phaser.Stage](https://photonstorm.github.io/phaser-ce/Phaser.Stage.html) (stage)
The Stage controls root level display objects upon which everything is displayed . It also handles browser visibility handling and the pausing due to loss of focus.

In the beginning there is a void, then Phaser makes a Stage, then on the Stage Phaser makes a World. Anything you add to the Stage (.visible property) will get rendered.

### [Phaser.State](https://photonstorm.github.io/phaser-ce/Phaser.State.html) (Phaser 2) / Scene (Phaser 3)
This is a base State class which can be extended if you are creating your own game. It provides quick access to common functions such as the camera, cache, input, match, sound and more. Each state is given an empty world the user can populate. Examples of states might include `Intro`, `MainMenu`, `InGame`, `Paused`, `Credits`, `GameOver`, etc.

### [Phaser.StateManager](https://photonstorm.github.io/phaser-ce/Phaser.StateManager.html) (state)
The State Manager is responsible for loading, setting up and switching game states.

### [Phaser.World](https://photonstorm.github.io/phaser-ce/Phaser.World.html) (world)
The Game World in which all Game Objects live. A game has only one world. The world is an abstract place in which all game objects live. It is not bound by stage limits and can be any size. You look into the world via cameras. All game objects live within the world at world-based coordinates. By default a world is created the same size as your Stage. You can place elements above it (on the Stage, above the World group), for example UI. But otherwise that's it, World is just a Group (first child of the Stage, game.stage.children[0]) in which everything lives.

### System

Chunks of logic that operate on entities in the world, regardless of the current game state. The most commonly used systems are already included with the engine (Phaser), but you are free to implement your own if you wish. 
You can access lots of the Phaser systems via the properties on the  `game`  object. For example  `game.renderer`  is the Renderer,  `game.sound`  is the Sound Manager, and so on.

### Resource

Refers to on-disk assets and entities that are used in-game. Examples of game data might include textures, sound effects, etc.

### Event

Allows logic in the current state to react to special occurrences in the world. Example events might include user input, window resizing, game closing, etc.