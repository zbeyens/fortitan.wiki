# Manual

## Add a new type of Entity
For a visible entity that has physics, the server creates it, sends it with the world update. Then, the client receives its data and creates its view.
### shared
- In shared config, add the new type to `entityTypes` array: 
```js
	entityTypes: [
        'players',
        'grounds',
    ]
```
- In shared config, add the type as an object and put any shared constant so the server does not need to send them to the client.
```js
grounds: {
	props: {
        width: 100,
        height: 100,
    }
},
```
### game-server
- In server config, add the type as an object and put any private constant that is needed only by the server.
```js
grounds: {
	state: {
        position: {
            x: 0,
            y: 0,
        },
    },
    props: {
    
    }
}
```

- Add a method to create the entity:

If it is a DynamicEntity, create the entity in MyGameEngineS.
If it is a StaticEntity, create the entity in MyGameEngine:
```js
createGround() {
	const type = 'grounds';

	const state = cfg[type].state;
	const props = cfg[type].props;

	const entity = { 
	    state,
	    props
    };

	const newEntity = this.addEntity(type, entity);
	return newEntity;
}
```

- Create the entity class in `world/entity`:
```js
import StaticEntity from 'iogine/world/StaticEntity';
import GroundPhysics from './physics/GroundPhysics';


export default class Ground extends StaticEntity {

    constructor(id, initState, initProps, physicsEngine) {
        super(id, initState, initProps);
        
        this.physics = new GroundPhysics(this, physicsEngine);
    }
  
}
```

- Create the entity physics class in `world/entity/physics`. Note that position and dimensions are mandatory to create bodies:
```js
import Matter from 'matter-js';
import BodyFactory from '../../../physics/BodyFactory';
import EntityPhysics from './EntityPhysics'
import cfg from '../../../config';


export default class GroundPhysics extends EntityPhysics {

    constructor(entity, engine) {
        super(entity, engine);

        const propsBody = entity.props.body;
        this.body = BodyFactory.rectangle(entity, propsBody.width, propsBody.height, propsBody.options);
        Matter.World.add(this.engine.world, this.body);
    }

}
```

- In `EntityFactoryS.createEntity`, import the entity and add an if statement for the new entity:
```js
import Ground from './Ground'
// ...
if (type === 'grounds')
	newEntity = new Ground(id, initState, initProps, physicsEngine);
```

### client
- In client config, add the type as an object and put any public constant that is needed only by the client.
```js
grounds: {
	alpha: 1
},
```

- Create the entity view class in `world/entity`:
```js
import PhaserView from 'iogine/render/phaser/PhaserView';
import cfg from '../config';


export default class GroundV extends PhaserView {

    constructor(id, initState, initProps) {
        super(id, initState, initProps);

        this.spriteBody = window.game.add.tileSprite(this.state.position.x, this.state.position.y, this.props.body.width, this.props.body.height, 'ground');
        this.spriteBody.anchor.setTo(0.5);
        window.game.platformGroup.add(this.spriteBody);
    }

}
```

- In `EntityFactoryV.createEntity`, import the entity and add an if statement for the new entity:
```js
import GroundV from './GroundV'
// ...
if (type === 'grounds')
	newEntity = new GroundV(id, initState, initProps);
```

## Add a new Asset
### client
- In client `config`, every url stored in `cfg.images`, `cfg.atlases`, etc. will be loaded in `PreloaderScene` (with `key = url`).
- Add the url of the new texture in an array like this:
```js
images: {
	mainMenuBg: [
	    'img/icons/bg-2.png'
	],
	// ...
}
```
- Then, you can use the new texture, e.g. in `GroundV`, `GameAssets`:
```js
this.add.sprite(0, 0, cfg.images.mainMenuBg[0]);
```

## Add a new input
### client
- In `InputController`, add the input event in the constructor, e.g.
```js
this.keys = {
	//...
	up: game.input.keyboard.addKey(Phaser.KeyCode.UP),
};
```

- In `GameController.handleInput`, create the input  from the input events.
```js
handleInput() {
	//...
	this.hit = this.mouse.leftClick.isDown || this.keys.space.isDown;
}
```
Then, the input is automatically sent to the server.
### game-server
The input is received on the server.
- Process the input in all the states `State` dependent on this input:

```js
export default class PlayerMoveState extends State {

	handleInput(input) {
		//...
		
        if (input.left) {
            this.state.direction.x = -1;
        }
	}
//...
```

## Add a new State
### game-server
Using the [State pattern](https://github.com/zbeyens/fortitan/wiki/State-Pattern), there can be several set of states, concurrent finite statestate machines (FSM) in dynamic entities.

- Create the new state as a new class:
```js
import State from 'iogine/world/State';


export default class PlayerActionIdleState extends State {

	enter() {}

	handleInput(input) {
		if (input.hit) {
            this.entity.enterActionHittingState();
        }
	}

}
```
> Hierarchical State Machines: if there is similiar behavior between 2 states, they should inherit a superstate.

- Create the entering method.
```js
// Player.js
enterActionIdleState() {
	this.actionState = new PlayerActionIdleState(this);
}
```

- For each new FSM, enter in one state at the initialization of the entity.
```js
// Player.js
initState() {
	// ...
	this.enterActionIdleState();
}
```


