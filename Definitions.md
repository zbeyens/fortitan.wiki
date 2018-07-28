## This Game

## Engine

### Scene (Phaser 3) / State (Phaser 2)

This indicates what mode of gameplay we are in. Each state is given an empty world the user can populate. Examples of states might include `Intro`, `MainMenu`, `InGame`, `Paused`, `Credits`, `GameOver`, etc.

### Systems/Processors

Chunks of logic that operate on entities in the world, regardless of the current game state. The most commonly used systems are already included with the engine, but you are free to implement your own if you wish. Examples of systems might include rendering, physics, animation, audio, etc.

### Resources

Refers to on-disk assets and entities that are used in-game. Examples of game data might include textures, sound effects, etc.

### Events

Allows logic in the current state to react to special occurrences in the world. Example events might include user input, window resizing, game closing, etc.