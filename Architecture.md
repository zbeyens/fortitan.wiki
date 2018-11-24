For iogine to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy.

However, the game developer gains much more in terms of flexibility and optimization. Therefore, the iogine project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

## Architecture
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

### Main classes
The following  shows the side(s) of the main classes:

|  | server | client | shared | notes
|--|--|--|--|--|
| config | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | deep merged to shared |
| MyGameEngine | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | extends shared |
| GameWorld | | | :heavy_check_mark: | |
| EntityFactory | :heavy_check_mark: | :heavy_check_mark: | | |
| MyServerEngine | :heavy_check_mark: | | | | 
| MyPhysicsEngine | :heavy_check_mark: | | | | 
| MyClientEngine | | :heavy_check_mark: | | |
| PhaserGame | | :heavy_check_mark: | | renderer |
| Background| | :heavy_check_mark: | | generic asset |
| Player | :heavy_check_mark: | :heavy_check_mark: | | generic Entity |
| PlayerMoveState | :heavy_check_mark: | :heavy_check_mark: | | generic State |
| PlayerPhysics | :heavy_check_mark: | | | generic EntityPhysics |


### World Update
The server needs to send a world update message to the client only if the entity state is updated server-side. If it is not updated at all or if it is updated common-side, the update message is useless. 

### Display Objects

We can split the display objects into 4 main groups:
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
