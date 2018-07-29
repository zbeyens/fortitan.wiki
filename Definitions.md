

## This Game

## Engine

### [Phaser CE](https://photonstorm.github.io/phaser-ce/)
[Phaser CE](https://github.com/photonstorm/phaser-ce) is the **Community Edition** of [Phaser](https://github.com/photonstorm/phaser). We use it over Phaser 3 till the full release of this latter.

### [Phaser.Animation](https://photonstorm.github.io/phaser-ce/Phaser.Animation.html)
An Animation instance contains a single animation and the controls to play it. It is created by the AnimationManager, consists of Animation.Frame objects and belongs to a single Game Object such as a Sprite.

### [Phaser.AnimationManager](https://photonstorm.github.io/phaser-ce/Phaser.AnimationManager.html) (animations)
The Animation Manager is used to add, play and update Phaser Animations. Any Game Object such as Phaser.Sprite that supports animation contains a single AnimationManager instance.

### [Phaser.BitmapData](https://photonstorm.github.io/phaser-ce/Phaser.BitmapData.html)
A BitmapData object contains a Canvas element to which you can draw anything you like via normal Canvas context operations. A single BitmapData can be used as a texture.

Important note: Every BitmapData creates its own Canvas element. Because BitmapData's are now Game Objects themselves, and don't live on the display list, they are NOT automatically cleared when you change State. Therefore you _must_ call BitmapData.destroy in your State's shutdown method if you wish to free-up the resources the BitmapData used, it will not happen for you.

### [Phaser.Cache](https://photonstorm.github.io/phaser-ce/Phaser.Cache.html) (cache)
The Cache is where all loaded assets are stored and retrieved from.

### [Phaser.Camera](https://photonstorm.github.io/phaser-ce/Phaser.Camera.html) (camera)
The Camera is your view into the Game World. It has a position and size and renders only those objects within its field of view. The game automatically creates a single Stage sized camera on boot. Move the camera around the world with Phaser.Camera.x/y.

Camera renders the portion of the _World_ currently visible, it doesn't render the Stage (all Stage contents are always rendered)

### [Phaser.Debug](https://photonstorm.github.io/phaser-ce/Phaser.Utils.Debug.html) (debug)
A collection of methods for displaying debug information about game objects.

### [Phaser.Frame](https://photonstorm.github.io/phaser-ce/Phaser.Frame.html)
A single Frame of an Animation. Stored inside of a FrameData object (= a collection of Frame objects).

### [Phaser.Game](https://photonstorm.github.io/phaser-ce/Phaser.Game.html) (game)
Manages booting, creating subsystems and running the logic and render loop.

The Phaser.Game object is the main controller for the entire Phaser game. It is responsible for handling the boot process, parsing the configuration values, creating the renderer, and setting-up all of the Phaser systems, such as physics, sound and input. Once that is complete it will start the default State, and then begin the main game loop.

Anywhere you can access the `game` property, you can access all of these core systems. For example a Sprite has a `game` property, allowing you to talk to the various parts of Phaser directly, without having to look after your own references.

### [Phaser.GameObjectFactory](https://photonstorm.github.io/phaser-ce/Phaser.GameObjectFactory.html) (add)
A helper class that can create any of the Phaser Game Objects and adds them to the Game World.

### [Phaser.GameObjectCreator](https://photonstorm.github.io/phaser-ce/Phaser.GameObjectCreator.html) (make)
The GameObjectCreator is a quick way to create common game objects _without_ adding them to the game world.

### [Phaser.Graphics](https://photonstorm.github.io/phaser-ce/Phaser.Graphics.html)
Allows you to draw primitive shapes (lines, rects, circles), setting color, stroke and fills. Under WebGL the graphics data is decomposed into polygons. It is an expensive process, especially with complex shapes. If your Graphics object doesn't change much (or at all) once you've drawn your shape to it, then you will help performance by calling `Graphics.generateTexture`. If your Graphics object updates frequently then you should avoid doing this, as it will constantly generate new textures, which will consume memory.

### [Phaser.Group](https://photonstorm.github.io/phaser-ce/Phaser.Group.html) (add.group)
Groups can contain multiple Game Objects and have the ability to search, sort, call, update and filter them.

Groups form the logical tree structure of the display/scene graph where local transformations are applied to children. For instance, all children are also moved/rotated/scaled when the group is moved/rotated/scaled.

### [Phaser.Input](https://photonstorm.github.io/phaser-ce/Phaser.Input.html) (input)
Input Manager for all types of Input across Phaser, including mouse, keyboard, touch and MSPointer. The Input manager is updated automatically by the core game loop.

### [Phaser.Loader](https://photonstorm.github.io/phaser-ce/Phaser.Loader.html) (load)
Loads all external asset types (images, audio, json, xml, txt) and adds them to the Cache. Automatically invoked by a States `preload` method.

### [Phaser.Math](https://photonstorm.github.io/phaser-ce/Phaser.Math.html) (math)
A collection of useful mathematical functions.

### [Phaser.PluginManager](https://photonstorm.github.io/phaser-ce/Phaser.PluginManager.html) (plugins)
Installs, updates and destroys Plugins.

### [Phaser.ScaleManager](https://photonstorm.github.io/phaser-ce/Phaser.ScaleManager.html)
Manages the sizing and scaling of your game across devices.

### [Phaser.Sprite](https://photonstorm.github.io/phaser-ce/Phaser.Sprite.html)
Sprites are the lifeblood of your game, used for nearly everything visual.

At its most basic a Sprite consists of a set of coordinates and a texture that is rendered to the canvas.

### [Phaser.Stage](https://photonstorm.github.io/phaser-ce/Phaser.Stage.html) (stage)
The Stage controls root level display objects upon which everything is displayed . It also handles browser visibility handling and the pausing due to loss of focus.

In the beginning there is a void, then Phaser makes a Stage, then on the Stage Phaser makes a World. Anything you add to the Stage (.visible property) will get rendered.

### [Phaser.State](https://photonstorm.github.io/phaser-ce/Phaser.State.html) (Phaser 2) / Scene (Phaser 3)
This is a base State class which can be extended if you are creating your own game. It provides quick access to common functions such as the camera, cache, input, match, sound and more. Each state is given an empty world the user can populate. Examples of states might include `Intro`, `MainMenu`, `InGame`, `Paused`, `Credits`, `GameOver`, etc.

### [Phaser.StateManager](https://photonstorm.github.io/phaser-ce/Phaser.StateManager.html) (state)
The State Manager is responsible for loading, setting up and switching game states.

### [Phaser.Text](https://photonstorm.github.io/phaser-ce/Phaser.Text.html)
Displays text using system fonts or Web Fonts, with optional fills, shadows and strokes.

### [Phaser.TileSprite](https://photonstorm.github.io/phaser-ce/Phaser.TileSprite.html)
A TileSprite is a Sprite that has a repeating texture. The texture can be scrolled and scaled independently of the TileSprite itself

### [Phaser.Time](https://photonstorm.github.io/phaser-ce/Phaser.Time.html) (time)
This is the core internal game clock. It manages the elapsed time and calculation of elapsed values, used for game object motion and tweens, and also handles the standard Timer pool.
There are different  _types_  of time in Phaser:

-   **_Game time_**  always runs at the speed of time in real life. Unlike wall-clock time,  _game time stops when Phaser is paused_. Game time is used for  [timer events](https://photonstorm.github.io/phaser-ce/Phaser.Timer.html).

-   **_Physics time_**  represents the amount of time given to physics calculations. Like game time, physics time stops when Phaser is paused. Physics time is used for [tweens](https://photonstorm.github.io/phaser-ce/Phaser.Tween.html).
    
-   [**_Wall-clock time_**](https://en.wikipedia.org/wiki/Wall-clock_time)  represents the duration between two events in real life time. This time is independent of Phaser and always progresses, regardless of if Phaser is paused.

### [Phaser.World](https://photonstorm.github.io/phaser-ce/Phaser.World.html) (world)
The Game World in which all Game Objects live. A game has only one world. The world is an abstract place in which all game objects live. It is not bound by stage limits and can be any size. You look into the world via cameras. All game objects live within the world at world-based coordinates. By default a world is created the same size as your Stage. You can place elements above it (on the Stage, above the World group), for example UI. But otherwise that's it, World is just a Group (first child of the Stage, game.stage.children[0]) in which everything lives.

### System

Chunks of logic that operate on entities in the world, regardless of the current game state. The most commonly used systems are already included with the engine (Phaser), but you are free to implement your own if you wish. 
You can access lots of the Phaser systems via the properties on the  `game`  object. For example  `game.renderer`  is the Renderer,  `game.sound`  is the Sound Manager, and so on.

### Resource

Refers to on-disk assets and entities that are used in-game. Examples of game data might include textures, sound effects, etc.

### Event

Allows logic in the current state to react to special occurrences in the world. Example events might include user input, window resizing, game closing, etc.