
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
```js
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