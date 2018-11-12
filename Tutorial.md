

## Client

### start
```js
gameEngine = new MyGameEngineView()
clientEngine = new MyClientEngine(gameEngine)
	serverEngine = new FakeServerEngine()
	    gameEngine = new MyGameEngine()
	renderer = new PhaserGame(this)

clientEngine.start()
	serverEngine.start()
		gameEngine.start()
			initWorld()
				world = new GameWorld()
	gameEngine.start()
		initWorld()
			world = new GameWorld()
	connect()
		socket.on('playerJoined')
			gameEngine.playerId = playerData.playerId
		socket.on('worldUpdate')
			inboundMessages.push(worldData)
	serverEngine.onPlayerConnected(socket)
```

### onPlayerConnected
```js
serverEngine.onPlayerConnected(socket)
	// store in connectedPlayers[socket.id]
	
	socket.emit('playerJoined', playerEvent)
	socket.on('move', onReceivedInput(data, socket))

	gameEngine.addPlayer(socket.playerId)
		player = new Player(playerId,...)
		addObjectToWorld('players', player)
			world.addObject(type, object)
```

### onReceivedInput
```js
serverEngine.onReceivedInput(data, socket)
	queueInputForPlayer(data, socket.playerId)
		// store in playerInputQueues[playerId]
```

### Phaser update
```js
state.update(game)
	inputManager.handleGame()
		clientEngine.sendInput(this)
			outboundMessages.push(message)

	clientEngine.step(t, dt)
```

### clientEngine step
```js
clientEngine.step(t, dt)
	serverEngine.step()

	// for each in inboundMessages, then reset
	handleInboundMessage(inboundMessage)
		// for each player, if not in the world
		gameEngine.addPlayer(inboundMessage.players[id])
		
	handleOutboundInput()
		// for each in outboundMessages, then reset
		socket.emit(outboundMessages[i].command, outboundMessages[i].data)
		

	gameEngine.step()
```

### serverEngine step
```
serverEngine.step()
	// process each input from playerInputQueues, then reset it
	gameEngine.processInput(inputData, playerId)
		player.state.handleInput(inputData.input)

	gameEngine.step()
		physicsEngine.step(dt)
			Matter.Engine.update(this, dt)

	payload = serializeUpdate()
	// for each connected player
	connectedPlayers[socketId].socket.emit('worldUpdate', payload)
```

### Architecture
The architecture of the project is split into 3 parts: 
If it is only on the **server**, we call it **server-side**.
If it is only on the **client**, we call it **client-side**.
If it is on both the server and the client (**shared**), we call it **both-side**.

They are represented by these folders:
- `game-server`
- `client`
- `shared`

When a class is server-side, its name can be ended by a 'S' or nothing if not shared (e.g. `MyGameEngineS`). 
When a class is client-side, its name can be ended by a 'V' or nothing if not shared (e.g. `MyGameEngineV`).
When a class is common-side, its name is ended by nothing. The correspondent class server-side or client-side can inherit from this class (e.g. `MyGameEngineS` and `MyGameEngineV` inherit from `MyGameEngine`)

The following  shows the side(s) of the main classes:
|  | server | client | shared | notes
|--|--|--|--|--|
| MyServerEngine | :heavy_check_mark: | | | | 
| MyPhysicsEngine | :heavy_check_mark: | | | | 
| MyClientEngine | | :heavy_check_mark: | | |
| MyGameEngine | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | extends shared |
| GameWorld | | | :heavy_check_mark: | |
| config | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | deep merged to shared |
| EntityFactory | :heavy_check_mark: | :heavy_check_mark: | | |
| EntityPhysics | :heavy_check_mark: | | | |
| State | :heavy_check_mark: | :heavy_check_mark: | | |
| Entity | :heavy_check_mark: | :heavy_check_mark: | | add below the entity classes that are different |

### World Update
The server needs to send a world update message to the client only if the entity state is updated server-side. If it is not updated at all or if it is updated common-side, the update message is useless. 

### Display Objects

We can split the display objects into several groups:
- Dynamic Entity. It is init and updated by the server `MyGameEngineS`, sent to client (init + update) and displayed by the client. Example: `Player`.
- Predictable Entity. It is sent to client (init), updated by the client `MyGameEngine`. As the state is predictable by the client, world updates are not sent. Example: `Bullet` (its trajectory is predictable).
- Static Entity. It is init by the server and the client `MyGameEngine`.  It is the same entity for all clients, it has physics but it is stateless. Example: `Ground`.
- Asset. It is init and updated by the client renderer. It is the same entity for all clients and it has no world interaction. Example: `BackgroundAnimation`.


|  | init state | update state | physics | msg init | msg update
|--|--|--|--|--|--|
| Dynamic Entity | server | server | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Predictable Entity | server | shared |  :heavy_check_mark: | :heavy_check_mark: | |
| Static Entity | shared | |:heavy_check_mark: | | |
| Asset | | | | | | 

### Add a new type of Entity (shared)
For a visible entity that has physics, the server creates it, sends it with the world update. Then, the client receives its data and creates its view.
#### shared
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
#### game-server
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

- In `GameEngineS`, add a method to create the entity. By default, use config state and props:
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
import Entity from './Entity'
import GroundPhysics from './physics/GroundPhysics'
import cfg from '../../config'


export default class Ground extends Entity {

    constructor({ id, state, props, engine }) {
        super(id);
        this.props = props;
        this.state = state;

        this.physics = new GroundPhysics(this, engine);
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

- In `EntityFactory.createEntity`, import the entity and add an if statement for the new entity:
```js
import Ground from './Ground'
// ...
if (type === 'grounds')
	newEntity = new Ground(entity);
```

- Create the entity somewhere.

#### client
- In client config, add the type as an object and put any public constant that is needed only by the client.
```js
grounds: {
	alpha: 1
},
```

- Create the entity view class in `world/entity`:
```js
import EntityV from './EntityV';

export default class GroundV extends EntityV {

    constructor(entity) {
        super(entity);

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
	newEntity = new GroundV(entity);
```

### Add a new Texture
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
- You can use the new texture like this:
```js
this.add.sprite(0, 0, cfg.images.mainMenuBg[0]);
```
