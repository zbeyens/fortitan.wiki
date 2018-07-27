For iogine to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy.

However, the game developer gains much more in terms of flexibility (the game project can be developed in the developer's personal style) and optimization (the finished game can remove any unused features or data it doesn't need). Therefore, the iogine project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

## Minimal Project Hierarchy
The most basic iogine project should look like this:
-   **your_game**
    -   **client**
        -   Game: generic game application
        -   Client: interface between the server and the game itself
    -   **server**
        -   **entity**: in-game entities

### TODO
- ui
- level
- state 

### Others (not for this game)
- difficulty

## Rules
Folders: 
- folder names in camelCase (e.g. "entity", not "Entity")
- folder names in singular (e.g. "entity", not "entities")

Files:
- one file per class, module
- file names in PascalCase (e.g. "Player.js")