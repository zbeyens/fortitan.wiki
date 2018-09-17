
## Client

### start
```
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
		socket.on('worldUpdate')
	serverEngine.onPlayerConnected(socket)
```

### onPlayerConnected
```
serverEngine.onPlayerConnected(socket)
	store in connectedPlayers[socket.id]
	
	socket.emit('playerJoined', playerEvent)
	socket.on('move', onReceivedInput(data, socket))

	gameEngine.addPlayer(socket.playerId)
```

### onReceivedInput
```
serverEngine.onReceivedInput(data, socket)
	queueInputForPlayer(data, socket.playerId)
		store in playerInputQueues[playerId]
```