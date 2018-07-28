
## This Game

## Engine

### [Phaser CE](https://photonstorm.github.io/phaser-ce/)
[Phaser CE](https://github.com/photonstorm/phaser-ce) is the **Community Edition** of [Phaser](https://github.com/photonstorm/phaser). We use it over Phaser 3 till the full release of this latter.

### [Phaser.Camera](https://photonstorm.github.io/phaser-ce/Phaser.Camera.html)
The Camera is your view into the Game World.



### [Phaser.Game](https://photonstorm.github.io/phaser-ce/Phaser.Game.html)
Manages booting, creating subsystems and running the logic and render loop.

The Phaser.Game object is the main controller for the entire Phaser game. It is responsible for handling the boot process, parsing the configuration values, creating the renderer, and setting-up all of the Phaser systems, such as physics, sound and input. Once that is complete it will start the default State, and then begin the main game loop.

Anywhere you can access the `game` property, you can access all of these core systems. For example a Sprite has a `game` property, allowing you to talk to the various parts of Phaser directly, without having to look after your own references.

### Phaser.Scene (Phaser 3) / State (Phaser 2)
This indicates what mode of gameplay we are in. Each state is given an empty world the user can populate. Examples of states might include `Intro`, `MainMenu`, `InGame`, `Paused`, `Credits`, `GameOver`, etc.

### [Phaser.World](https://photonstorm.github.io/phaser-ce/Phaser.World.html)
The Game World in which all Game Objects live.

A game has only one world. The world is an abstract place in which all game objects live. It is not bound by stage limits and can be any size. You look into the world via cameras. All game objects live within the world at world-based coordinates. By default a world is created the same size as your Stage.

### Systems

Chunks of logic that operate on entities in the world, regardless of the current game state. The most commonly used systems are already included with the engine (Phaser), but you are free to implement your own if you wish. 
You can access lots of the Phaser systems via the properties on the  `game`  object. For example  `game.renderer`  is the Renderer,  `game.sound`  is the Sound Manager, and so on.

### Resources

Refers to on-disk assets and entities that are used in-game. Examples of game data might include textures, sound effects, etc.

### Events

Allows logic in the current state to react to special occurrences in the world. Example events might include user input, window resizing, game closing, etc.