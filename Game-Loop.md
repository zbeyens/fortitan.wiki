
> http://gameprogrammingpatterns.com/game-loop.html
> Decouple the progression of game time from user input and processor speed.

A **game loop** runs continuously during gameplay. Each turn of the loop, it **processes user input** without blocking, **updates the game state**, and **renders the game**. It tracks the passage of time to **control the rate of gameplay** (i.e. 60FPS).
![A simple game loop flowchart. Process Input â†’ Update Game â†’ Render â†’ Wait, then loop back to the beginning.](http://gameprogrammingpatterns.com/images/game-loop-simple.png)

Basic game loop:
```js
lastTime = new Date();
while (true) {
	now = new Date();
	delta = now - lastTime;
	
	processInput();
	update(delta);
	render();
	
	lastTime = now;
}
```
`processInput()`handles any user input that has happened since the last call. Then, `update()` advances the game simulation one step. It runs AI and physics (usually in that order). Finally, `render()` draws the game so the player can see what happened.

## Phaser Game Loop
In Phaser, the game loop is handled automatically via **game states**.

### start

 1. `init` - The very first function called when your State starts up, if you need to prepare a set of variables or objects before the preloading starts.
### preload

 1. `preload` - Load assets.
 2. `loadUpdate`* - This is a special-case function that is only called while assets are preloading (as the standard update function is not). You could use it to do something like update a progress bar.
 3. `loadRender`* - Not needed.

### loaded

 1. `create` - In here you can safely create sprites, particles and anything else you need that may use assets the preload will now have loaded for you. Typically this function would contain the bulk of your set-up code, creating game objects and the like.
 2. `update`* - In update this is where you'd do things like handling input to move a player, etc. It's the heart of your game. Called during the core game loop AFTER debug, physics, plugins and the Stage have had their preUpdate methods called. It is called BEFORE Stage, Tweens, Sounds, Input, Physics, Particles and Plugins have had their postUpdate methods called.
 3. `postUpdate`* - called during the core game loop AFTER the Stage has had its postUpdate method called (including updateTransform). It is called BEFORE Plugins have had their postUpdate methods called.
 4. `preRender`* - called after all Game Objects have been updated, but before any rendering takes place.
 5. `render`* - called AFTER the game renderer and plugins have rendered, so consider it the place to apply post-render effects or extra debug overlays

### paused
 1. `paused` - if the core game loop is paused.
 2. `pauseUpdate`*
 3. `render`*
 4. `resumed`

### stop

 1. `shutdown` - This method is called when the State is shutdown (i.e. you switch to another state from this one).

Update and render calls (*) are repeated.