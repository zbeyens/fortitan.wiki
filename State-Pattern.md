

> http://gameprogrammingpatterns.com/state.html

Games are soft _real-time temporal simulations_. Unlike many conventional programs, the state of the game world continually mutates and changes with the passage of time. Enemy NPCs will continue to pursue the player, timers will still tick, and the virtual trees will continue to sway in the wind regardless if the human player is giving inputs on the controller or not. 

## Naive method
```js
handleInput(input) {
	if (input == PRESS_B)
	{
		// Jump if not jumping...
	}
	else if (input == PRESS_DOWN)
	{
		if (!isJumping_)
		{
			setGraphics(IMAGE_DUCK);
		}
	}
	else if (input == RELEASE_DOWN)
	{
		setGraphics(IMAGE_STAND);
	}
}
```
There is **too much** if statements, leading to unreadable code and easy bugs.

## Finite State Machine

![](http://gameprogrammingpatterns.com/images/state-flowchart.png)

- You have a fixed set of states that the machine can be in.
- The machine can only be in one state at a time.
- A sequence of inputs or events is sent to the machine.
- Each state has a set of transitions, each associated with an input or event and pointing to a state.

### A state interface
```js
class State {
	 constructor(state) {
		 this.state = state;
	 }

	 handleInput(input) {
	 }

	 update(delta) {
	 }
}
```

### Classes for each state
For each state, we define a class that implements the interface. Its methods define the player’s behavior when in that state. In other words, take each casefrom the earlier switch statements and move them into their state’s class
```js
class PlayerMoveState extends State {
	constructor(state) {
		super(state);
		this.moving = true;
	}

	handleInput(input) {
		// ...
	}

	update(delta) {
	    // ...
	}
}
```

### Delegate to the state
We give the Player a pointer to his current state, lose each big switch, and delegate to the state instead:
```js
class Player {  
	constructor() {
		// instantiated states: 
		// each FSM has its own instance of the state
		// use only one instance if it has no fields:
		// this.moveState = new PlayerMoveState(this);
		this.moveState = getMoveStandingState();
	}

	handleInput(input) {
		this.moveState.handleInput(input);
	}

	update(delta) {
		this.moveState.update(delta);
	}

	getMoveStandingState() {
		return new PlayerMoveState(this);
	}
	// Other methods...
}
```
## Concurrent State Machines
```js
class Player {
	constructor() {
		this.moveState = getMoveStandingState();
		this.itemState = getItemState();
	}

	handleInput(input) {
		this.moveState.handleInput(input);
		this.itemState.handleInput(input);
	}
	// ...
}
```
In practice, you’ll find a few cases where the states do interact. For example, maybe she can’t fire while jumping, or maybe she can’t do a dive attack if she’s armed. To handle that, in the code for one state, you’ll probably just do some crude `if` tests on the _other_ machine’s state to coordinate them. It’s not the most elegant solution, but it gets the job done.

## Hierarchical State Machines
She’ll likely have a bunch of **similar states**. For example, she may have standing, walking, running, and sliding states. In any of those, pressing B jumps and pressing down ducks.

Solution: **inheritance**, a state can have a superstate (stack of states).

## Pushdown Automata
Problem of FSM: there is no history of previous states. What we’d really like is a way to _store_ the state she was in before firing and then _recall_ it later.

Where a finite state machine has a _single_ pointer to a state, a pushdown automaton has a _stack_ of them. In an FSM, transitioning to a new state _replaces_ the previous one. A pushdown automaton lets you do that:
![The stack for a pushdown automaton. First it just contains a Standing state. A Firing state is pushed on top, then popped back off when done.](http://gameprogrammingpatterns.com/images/state-pushdown.png)

## Conclusion
For more, see _[behavior trees](http://web.archive.org/web/20140402204854/http://www.altdevblogaday.com/2011/02/24/introduction-to-behavior-trees/)_ and _[planning systems](http://web.media.mit.edu/~jorkin/goap.html)_.

FSM are useful when:
-  You have an entity whose behavior changes based on some internal state.
-  That state can be rigidly divided into one of a relatively small number of distinct options.
-  The entity responds to a series of inputs or events over time.
-  For AI, navigating menu screens, network protocols, and other asynchronous behavior.