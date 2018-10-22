
For iogine to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy.

However, the game developer gains much more in terms of flexibility (the game project can be developed in the developer's personal style) and optimization (the finished game can remove any unused features or data it doesn't need). Therefore, the iogine project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

# Project Directory Structure
The most basic iogine project should look like this:

- game-server
	- Game.js
	- ServerEngine.js
	- GameEngine.js
	- app
	- config
	- database
	- model
		- engine
		- entity
	- routes
	- network
		- sender
		- handler
- shared
	- config
	- utils
- web-server
	- app.js
	- config
 - client
	 - index.html
	- css
	- js
		- app.js
		- Game.js
		- animation
		- camera
		- config
		- control
		- lib
		- network
			- ClientEngine.js
		- scene
		- ui
			- gui
			- hud
			- dom
		- util
		- world
			- World.js
			- entity
			- building
			- ground
			- item
			- player
			- resource
		

## game-server

Game-server contains the game logic code, using the file app.js as the entrance point to run all the game logic and functionality, and all the game logic, functionalities, configurations, and so on are placed into this directory.

## client

Client contains the view of the application by connecting to the server, receiving world updates from it and sending inputs to it.

### config



## shared

Shared directory contains some shared code between server-side and client-side. Some javascript code implementing utils or algorithms can be used both client and server side, which improves the code reusability.

## web-server

Web server is built based on  [express](http://expressjs.com/)  framework, and it provides the static resource service for web client if your client platform is web. If the client platform is not web, such as Android, iOS, then this directory will do nothing.

# TODO

### Others (not for now)
- difficulty
- ai
- event
- auth
- example
- test
