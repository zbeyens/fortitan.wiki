Games usually contain some kind of main loop which is constantly spinning, performing useful work with or without user input (see [Game Loop](https://github.com/zbeyens/fortitan/wiki/Game-Loop)).

This doesn't mean that events have no place in game development. On the contrary, they are a really user-friendly way for game logic to react to in-game occurrences. Engines like Unreal and Unity make heavy use of events for notifying relevant code when something notable has occurred in the game world.

We use [Matter.js](http://brm.io/matter-js/) on the server for collision event handling.