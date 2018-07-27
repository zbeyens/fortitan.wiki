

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
We use Phaser for the game loop.

