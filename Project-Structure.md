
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

Game-server contains the game logic code, using the file app.js as the entrance point to run all the game logics and functionality, and all the game logic , functionalities , configurations, and so on are placed into this directory.

### app

All the game logic and functionality related code will be placed here, where users can implement different types of servers, by adding Handlers, Remotes, Components etc. to server.

### config

The config subdirectory inside game-server contains all the configuration informations for the game server. Configuration files includes logs, master, servers and other server-specific configurations. This directory can contain configuration for the database connection information, map information, numerical tables, etc. as well. In other word, you can place any configurations relevant to the game server here.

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
