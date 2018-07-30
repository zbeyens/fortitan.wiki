For iogine to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy.

However, the game developer gains much more in terms of flexibility (the game project can be developed in the developer's personal style) and optimization (the finished game can remove any unused features or data it doesn't need). Therefore, the iogine project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

## Minimal Project Hierarchy
The most basic iogine project should look like this:
- client
	- css
	- js
	- animations
	- config
	- controller
	- entity
		- building
		- ground
		- item
		- player
		- resource
	- interface
		- gui
		- hud
		- dom
	- scene
- server
	- Game.js
	- Server.js
	- config
	- database
	- model
		- engine
		- entity
	- routes
	- socket
		- sender: form packets
		- receiver: handle packets
- shared
	- utils

### TODO
- ui
- level
- state 

### Others (not for this game)
- difficulty

